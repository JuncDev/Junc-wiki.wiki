
> Before reading this page it is recommended to take a tour with [[Terminology]] and [[Beginning]].

Additionally to simple communication via `JuncSocket` with data, _Junc_ offers two advanced techniques: messages and eventing.

### Messages

Messages provide a way to organize dialogs: once message is received it may be replied with another message or rejected with an error. Message has to satisfy `Message` interface declared in `herd.junc.api` module and may be created using `JuncTrack.createMessage()` method.  

In order to use messages service has to be registered with `Message` data types.  

Looking on an example is possibly better than a long discussion. Let's implement echo service similar to one exampled in [[beginning|Beginning#example]] tour.

```Ceylon

// Message which contains String body and can be replied with String
alias StringMessage => Message<String, String>;

// echo station implementation
shared class EchoStation() satisfies Station {

   // address echo service has to listen to
   ServiceAddress echoAddress = ServiceAddress("message echo service");

   // echo service connected handler
   void onEchoService(JuncTrack track)(JuncSocket<StringMessage, Nothing> socket) {
       // listen income messages and reply on with received data
       socket.onData((StringMessage data)
           => data.reply(track.createMessage(data.body)));
   }

   // echo client handler
   void onEchoClient(JuncTrack track)(JuncSocket<Nothing, StringMessage> socket) {
       String hello = "Hello!";
       // send data to service
       socket.publish (
         // sent data is Message!
         track.createMessage (
           hello, // message body or data
           // message reply handler - reseived message has to be equal to sent one
           (StringMessage data)
              => print("'``hello``' message is replied with '``data.body``'"),
           // message rejection handler
           (Throwable reason)
              => print("message is rejected with reason ``reason``")
           )
       );
   }

   // station start method
   shared actual Promise<Object> start(JuncTrack track, Junc junc) {
     // register echo service which receives messages
     return track.registerService<Nothing, StringMessage, ServiceAddress>(address)
         .compose (
             // service registration handler
             (JuncService<String, String> service) {
                // service has been successfuly registered!
                // setup onConnected handler
                service.onConnected(onEchoService(track));
                // connect to echo service
                return track.connect<Nothing, StringMessage, ServiceAddress>
                  (address).onComplete(onEchoClient(track));
             }
         );
     }
}

```

> See in [[Beginning tour|Beginning#deploying-stations]] how to start this.

Both ways - exchanging data via pure socket or using message are similar but have some difference:  
* Pure socket may have any number of handlers while message has only one handler.  
* When socket received data the reason it comes is not so obvious while message is replied on well-known request.  
* Socket may use type narrowing and [eventing](#eventing) while message operates only with some kind _final_ type.  
* Messages are not applicable with some services (for example, TCP clients and servers), while sockets are rather general and may be used in many cases.


### Eventing