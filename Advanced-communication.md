
> Before reading this page it is recommended to take a tour with [[Terminology]] and [[Beginning]].

Additionally to simple communication via `JuncSocket` with data, _Junc_ offers two advanced techniques: messages and eventing.

### Messages

Messages provide a way to organize dialogs: once message is received it may be replied with another message or rejected with an error. Message has to satisfy `Message` interface declared in `herd.junc.api` module and may be created using `JuncTrack.createMessage()` method.  

In order to use messages service has to be registered with `Message` data types.  

Echo service has been exampled in [[beginning|Beginning#example]] tour. Let's implement similar echo service using messages.

```Ceylon

// Message which contains String body and can be replied with String
alias StringMessage => Message<String, String>;

shared class EchoStation() {

    ServiceAddress echoAddress = ServiceAddress("message echo service");

    void onEchoService(JuncTrack track)(JuncSocket<StringMessage, Nothing> socket) {
        socket.onData((StringMessage data)
            => data.reply(track.createMessage(data.body)));
    }

    void onEchoClient(JuncTrack track)(JuncSocket<Nothing, StringMessage> socket) {
        String hello = "Hello!";
        socket.publish (
          track.createMessage (
            hello,
            (StringMessage data)
               => print("'``hello``' message is replyied with '``data.body``'"),
            (Throwable reason)
               => print("message is rejected with reason ``reason``")
            )
        );
    }

    shared actual Promise<Object> start(JuncTrack track, Junc junc) {
       return track.registerService<Nothing, StringMessage, ServiceAddress>(address)
          .compose (
              (JuncService<String, String> service) {
                 service.onConnected(onEchoService(track));
                 return track.connect<Nothing, StringMessage, ServiceAddress>(address)
                    .onComplete(onEchoClient(track));
              }
          );
      }
}

```


### Eventing