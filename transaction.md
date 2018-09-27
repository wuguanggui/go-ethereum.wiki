# 以太坊交易源码分析

 ![transaction](https://github.com/wuguanggui/checkout/blob/master/2018092701.png)

可以看到，完整流程分为以下几个步骤：

  * [发起交易](#1-发起交易)：指定目标地址和交易金额，以及需要的gas/gaslimit
  * [交易签名](#2-交易签名)：使用账户私钥对交易进行签名
  * [提交交易](#3-提交交易)：把交易加入到交易缓冲池txpool中（会先对交易签名进行验证）
  * [广播交易](#4-广播交易)：通知EVM执行，同时把交易信息广播给其他结点


# 1. 发起交易
用户通过JSON RPC发起eth_sendTransaction请求，最终会调用PublicTransactionPoolAPI
的实现，代码位于internal/ethapi/api.go：
```
func (s *PublicTransactionPoolAPI) SendTransaction(ctx context.Context, args SendTxArgs) (common.Hash, error) {

    // Look up the wallet containing the requested signer
    account := accounts.Account{Address: args.From}

    wallet, err := s.b.AccountManager().Find(account)
    if err != nil {
        return common.Hash{}, err
    }

    if args.Nonce == nil {
        // Hold the addresse's mutex around signing to prevent concurrent assignment of
        // the same nonce to multiple accounts.
        s.nonceLock.LockAddr(args.From)
        defer s.nonceLock.UnlockAddr(args.From)
    }

    // Set some sanity defaults and terminate on failure
    if err := args.setDefaults(ctx, s.b); err != nil {
        return common.Hash{}, err
    }
    // Assemble the transaction and sign with the wallet
    tx := args.toTransaction()

    var chainID *big.Int
    if config := s.b.ChainConfig(); config.IsEIP155(s.b.CurrentBlock().Number()) {
        chainID = config.ChainId
    }
    signed, err := wallet.SignTx(account, tx, chainID)
    if err != nil {
        return common.Hash{}, err
    }
    return submitTransaction(ctx, s.b, signed)
}
```

首先根据from地址查找到对应的wallet，检查一下参数值，然后做了以下3件事：

  * 通过SendTxArgs.toTransaction()创建交易
  * 通过Wallet.SignTx()对交易进行签名
  * 通过submitTransaction()提交交易

这里先分析创建交易部分。先看一下SendTxArgs类型的定义（internal/ethapi/api.go）：

```
type SendTxArgs struct {
    From     common.Address  `json:"from"`
    To       *common.Address `json:"to"`
    Gas      *hexutil.Uint64 `json:"gas"`
    GasPrice *hexutil.Big    `json:"gasPrice"`
    Value    *hexutil.Big    `json:"value"`
    Nonce    *hexutil.Uint64 `json:"nonce"`
    // We accept "data" and "input" for backwards-compatibility reasons. "input" is the
    // newer name and should be preferred by clients.
    Data  *hexutil.Bytes `json:"data"`
    Input *hexutil.Bytes `json:"input"`
}
```
可以看到是和JSON字段相应的，包括了地址、gas、金额这些交易信息，nonce是一个随账户交易次数自增的数字，一般会自动填充。交易还可以携带一些额外数据，存放在data或者input字段中，推荐用input，data是为了向后兼容。
接着看一下它的toTransaction()函数：
```
func (args *SendTxArgs) toTransaction() *types.Transaction {
    var input []byte
    if args.Data != nil {
        input = *args.Data
    } else if args.Input != nil {
        input = *args.Input
    }
    if args.To == nil {
        return types.NewContractCreation(uint64(*args.Nonce), (*big.Int)(args.Value), uint64(*args.Gas), (*big.Int)(args.GasPrice), input)
    }
    return types.NewTransaction(uint64(*args.Nonce), *args.To, (*big.Int)(args.Value), uint64(*args.Gas), (*big.Int)(args.GasPrice), input)
}
```
可以看到，如果目标地址为空的话，表示这是一个创建智能合约的交易，调用NewContractCreation()。否则说明这是一个普通交易，调用NewTransaction()。不管调用哪个，最终都会生成一个Transaction实例，我们看一下Transaction类型的定义，代码位于core/types/transaction.go：
```
type Transaction struct {
    data txdata
    // caches
    hash atomic.Value
    size atomic.Value
    from atomic.Value
}
```
主要就是包含了一个txdata类型的字段，其他3个都是缓存。看一下txdata类型的定义：
```
type txdata struct {
    AccountNonce uint64          `json:"nonce"    gencodec:"required"`
    Price        *big.Int        `json:"gasPrice" gencodec:"required"`
    GasLimit     uint64          `json:"gas"      gencodec:"required"`
    Recipient    *common.Address `json:"to"       rlp:"nil"` // nil means contract creation
    Amount       *big.Int        `json:"value"    gencodec:"required"`
    Payload      []byte          `json:"input"    gencodec:"required"`

    // Signature values
    V *big.Int `json:"v" gencodec:"required"`
    R *big.Int `json:"r" gencodec:"required"`
    S *big.Int `json:"s" gencodec:"required"`

    // This is only used when marshaling to JSON.
    Hash *common.Hash `json:"hash" rlp:"-"`
}
```
可以看到，除了刚刚那些参数值，还有3个签名字段和1个hash字段。需要注意的是，from地址并不包含在该结构中。

# 2. 交易签名
创建完Transaction实例以后，会调用Wallet.SignTx()进行签名。具体流程参见下图：

 ![singed](https://github.com/wuguanggui/checkout/blob/master/2018092702.png)







