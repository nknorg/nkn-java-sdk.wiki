## [WIKI Home](Home) -> Message API docs


You will need instance of `NKNClient`

``` java
NKNClient client = new NKNClient(new Identity("Name", Wallet.createNew()));
```

As you can see, client requires `Identity` which is built from a friendly name, whatever you like, and instance of `Wallet` which you plan to use for this particular instance. Lets just generate new one.

Let's set it up for receiving messages first. Simply register callback which will get called when it receives message

``` java
client.onNewMessage(receivedMessage -> {
    if (receivedMessage.isText) {
        System.out.println("New text message from " + receivedMessage.from);
        System.out.println(receivedMessage.textData);
    } else if (receivedMessage.isBinary) {
        System.out.println("New binary message from " + receivedMessage.from);
        System.out.println(Hex.toHexString(receivedMessage.binaryData.toByteArray()).toUpperCase());
    }
});
```

There is also another type of message - `ACK` with corresponding `isAck` property. This message does not have any data, only information about sender and is used to inform a sender of message that receiving party received the message successfully

Since we are talking about automatic ACKs, there might be situation when this behavior is not desirable. You can disable it (and re-enable it later, if you want to) at any time of client runtime using this call

``` java
client.setNoAutomaticACKs(true);
```

We are ready to receive messages, let's start the client!

``` java
client.start();
```




