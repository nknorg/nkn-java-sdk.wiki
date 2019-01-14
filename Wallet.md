## [WIKI Home](Home) -> Wallet API

Wallet is collection of private and public key, which are required to do any operation on your behalf. 

### Wallet manipulation

Lets generate new wallet:

``` java
Wallet w = Wallet.createNew();
```

And save it, so we can access it in the future

``` java
w.save(new File("wallet.dat"), "pwd");
```

Great, we have a wallet now. Lets get its address so other people can send us assets or messages:

``` java
String address = w.getAddressAsString(); // Used for sending assets
String pubKey = w.getPublicKeyAsHexString(); // Used for sending messages
```

There are two more different ways to get instance of `Wallet`

From private key:
``` java
Wallet w1 = Wallet.createFromPrivateKey(privKeyBytes);
Wallet w2 = Wallet.createFromPrivateKey(privKeyHexString);
```

Load from file:
``` java
Wallet w = Wallet.load(new File("wallet.dat"), "pwd");
```

Both methods `save` and `load` are overloaded with saving/loading to/from Input/Output Stream, so you can load your wallet from network or whatever, instead of file. Or have your save file with other stuff contain wallet as part of it.


### Transactions

We can use wallet to query current balance of given asset (default is `tNKN`)
``` java
BigDecimal balance = w.queryBalance();
BigDecimal balance = w.queryBalance(Assets.T_NKN);
```

And if we have enough of balance, we can transfer some (or all) of it to different wallet address:

``` java
String txID = w.transferTo(toWallet.getAddressAsString(), new BigDecimal(5)); // We probably wont have control of toWallet in real life
```

You can only send one transaction per network block. If you wish to send multiple transactions, use multi-transfer:

``` java
String txID = w.transferTo(
    new AssetTransfer(addressOne, new BigDecimal(1)),
    new AssetTransfer(addressTwo, new BigDecimal(2)),
    new AssetTransfer(addressThree, new BigDecimal(3))
); // Multi transaction
```

If you wish to transfer different asset than `tNKN` pass different asset explicitly
``` java
String txID = w.transferTo(Asset.T_NKN, new AssetTransfer(addressThree, new BigDecimal(3)));
```

You can prepend any of these methods with String containing description of your transaction, like so:
``` java
String txID = w.transferTo("Testing", new AssetTransfer(addressOne, new BigDecimal(1)));
```
