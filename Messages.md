## [WIKI Home](Home) -> Message API docs


You will need instance of `NKNClient`

``` java
NKNClient client = new NKNClient(new Identity("Name", Wallet.createNew()));
```

As you can see, client requires `Identity` which is built from a friendly name, whatever you like (it may be null), and instance of `Wallet` which you plan to use for this particular instance. Lets just generate new one.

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

Time to send some messages.

``` java
CompletableFuture<NKNClient.ReceivedMessage> promise = client.sendTextMessageAsync(identity.getFullIdentifier(), "Hello!");

promise.whenComplete((response, error) -> {
    if (error == null) {
        System.out.println("Response ==> " + response.textData);
        // We are expecting text message, no need to check if it actually is one. For the sake of this example
    } else {
        error.printStackTrace();
    }
});
```

The full identifier is identifier of receiving side. It is in format `name.publickey`. In this case, we are sending a message to ourselves. Promise gets called when ACK (or response) is received or on timeout (or other error). When the field noAutomaticACKs is set, it gets called when message was sent (or error). In that case, value of `response` will be null

We are talking about replies, but how to send one? Well, instead of registering `onNewMessage` listener we register `onNewMessageWithReply` listener and whatever we return will be used as reply message


``` java
client.onNewMessageWithReply(receivedMessage -> {
    if (receivedMessage.isText) {
        System.out.println("New text message from " + receivedMessage.from);
        System.out.println(receivedMessage.textData);
    } else if (receivedMessage.isBinary) {
        System.out.println("New binary message from " + receivedMessage.from);
        System.out.println(Hex.toHexString(receivedMessage.binaryData.toByteArray()).toUpperCase());
    }
    return "This is text message reply";
});
```

Whatever this listener returns will be used as reply. If it returns `String`, the TextMessage will be sent, if it returns `byte[]` or `ByteString` BinarayMessage will be sent. If it returns null, simple ACK message without any content will be sent.

What if we want to send same message to multiple recipients at the same time? We have multicast messages for that.

``` java
List<CompletableFuture<NKNClient.ReceivedMessage>> promises = clientSender.sendTextMessageMulticastAsync(new String[] {
        identityA.getFullIdentifier(),
        identityB.getFullIdentifier(),
        identityC.getFullIdentifier()
}, "Hello!");


promises.forEach(p -> p.whenComplete((response, error) -> {
    if (error == null) {
        System.out.println("Response from " + response.from);
        System.out.println("  ==> " + (response.isAck ? "[ACK]" : response.isText ? response.textData : ("0x" + Hex.toHexString(response.binaryData.toByteArray()).toUpperCase())));
    } else {
        System.out.println("Error: " + error.toString());
    }
}));

```

We provide list of target addresses and get a list of promises, one for each address. And they get called when client receives replies from those specific targets. Exactly the same way as unicast messages.

After we are done, its time to call

``` java
client.close();
```



*NOTE 1:* This example uses only text messages. Binary messages work the exact same way, but use methods `sendBinaryMessageAsync` and `sendBinaryMessageMulticastAsync`

*NOTE 2:* Method `send<Text/Binary>Message[Multicast]Async` is overloaded with field `ByteString replyTo`. If you pass `msgId` of received message to this field, message will be sent out as reply to that message. If you pass `null` to this field (or use overloaded method without this field) it will be sent out as new message.



