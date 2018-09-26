# 以太坊账户管理源码分析

这部分比较简单，主要分”获取钱包列表“和“订阅钱包事件”两个部分，下面分别介绍。

# 获取钱包列表

![account](https://github.com/wuguanggui/checkout/blob/master/20180524085611518.png)

从图中可以看出wallet、account、address这三者的区别和联系i：wallet中可能包含多个account，而每个account中包含一个address和账户所在路径（URL）(1.带三角箭头的虚线，箭头指向接口.表示类是接口所有特征和行为的实现. 2.带空心菱形的实心线，菱形指向整体,是整体与部分的关系.如车和轮胎是整体和部分的关系)
  \
这里有两个重要接口：Backend和Wallet。
  * Backend指的是钱包后端，目前实现了两种：KeyStore钱包和USB硬件钱包。可以看到，Backend接口有两个函数Wallets()和Subscribe()，分别对应于获取钱包列表和订阅钱包事件这两个功能
  * Wallet指的是单个钱包，可以看到包含了一些打开、关闭、签名相关的接口函数。还有一些函数如Derive()是给分层确定性(HD)钱包使用的，目前KeyStore钱包后端没有实现，USB钱包需要driver支持

这里主要分析KeyStore钱包。KeyStore实现了Backend接口，看一下相关字段：
  * storage：实现了keyStore接口，用于访问账户关联的私钥
  * wallets：所有钱包的集合，每个钱包是一个keystoreWallet实例
  * accountCache：缓存所有账户信息，初始化时会扫描datadir/keystore目录获取所有账号

下面开始分析具体代码。以太坊启动创建Node时调用了makeAccountManager()创建账号管理器：
```
func New(conf *Config) (*Node, error) {
    ……

    am, ephemeralKeystore, err := makeAccountManager(conf)
    ……
}
```

看一下makeAccountManager()的实现，代码位于node/config.go：
```
func makeAccountManager(conf *Config) (*accounts.Manager, string, error) {
    scryptN, scryptP, keydir, err := conf.AccountConfig()
   ....

    if err := os.MkdirAll(keydir, 0700); err != nil {
        return nil, "", err
    }
    // Assemble the account manager and supported backends
    backends := []accounts.Backend{
        keystore.NewKeyStore(keydir, scryptN, scryptP),
    }

   ....

    return accounts.NewManager(backends...), ephemeral, nil
}
```

首先以700权限创建keystore目录，默认位置是datadir/keystore。
然后初始化backend列表，创建KeyStore实例。看一下NewKeyStore()函数，代码位于accounts/keystore/keystore.go：
```
func NewKeyStore(keydir string, scryptN, scryptP int) *KeyStore {
    keydir, _ = filepath.Abs(keydir)
    ks := &KeyStore{storage: &keyStorePassphrase{keydir, scryptN, scryptP}}
    ks.init(keydir)
    return ks
}
```

首先初始化KeyStore实例，然后调用init()函数：

```
func (ks *KeyStore) init(keydir string) {
    ……

    ks.cache, ks.changes = newAccountCache(keydir)
    ……

    accs := ks.cache.accounts()
    ks.wallets = make([]accounts.Wallet, len(accs))
    for i := 0; i < len(accs); i++ {
        ks.wallets[i] = &keystoreWallet{account: accs[i], keystore: ks}
    }
}
```

这里首先创建了一个accountCache实例，然后调用它的accounts()函数获取当前账号列表，最后填充KeyStore的钱包列表。看一下accountCache的accounts()函数，代码位于accounts/account_cache.go：
```
func (ac *accountCache) accounts() []accounts.Account {
    ac.maybeReload()
    ac.mu.Lock()
    defer ac.mu.Unlock()
    cpy := make([]accounts.Account, len(ac.all))
    copy(cpy, ac.all)
    return cpy
}
```

先调用maybeReload()函数加载账号列表，然后拷贝到一个数组中返回。看一下maybeReload()函数：
```
func (ac *accountCache) maybeReload() {
    ……

    if ac.watcher.running {
        ac.mu.Unlock()
        return // A watcher is running and will keep the cache up-to-date.
    }

    ……

    ac.watcher.start()
    ac.scanAccounts()
}
```

这里先判断有没有watcher正在运行，其实就是检查有没有初始化过。这个watch类似于Linux中的inotify，用于监控datadir/keystore目录中有没有文件发生变化，如果有的话会及时刷新cache。如果没有watcher正在运行，就会调用scanAccount()函数手动扫描一遍获取当前账户列表。账户列表初始化完成以后，就调用NewManager()函数创建账号管理器了。

# 订阅钱包事件

![events](https://github.com/wuguanggui/checkout/blob/master/20180524085932350.png)
