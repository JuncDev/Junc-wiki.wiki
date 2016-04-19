
> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].

Additionally to simple communication via `JuncSocket` with data, _Junc_ offers two advanced techniques: messages and eventing.

### Messages

Messages provide a way to organize dialogs: once message is received it may be replied with another message or rejected with an error. Message has to satisfy `Message` interface declared in `herd.junc.api` module and may be created using `JuncTrack.createMessage()` method.  

In order to use messages service has to be registered with `Message` data types.  

Looking on an example is possibly better than a long discussion. Let's implement echo service similar to one exampled in [[beginning|Beginning#example]] tour.

> The example is available on [examples folder](https://github.com/JuncDev/Junc-wiki/tree/master/examples/source/herd/junc/examples/echomsg).  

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
           => data.reply(track.createMessage<String, String>(data.body)));
   }

   // echo client handler
   void onEchoClient(JuncTrack track)
       (JuncSocket<Nothing, StringMessage> socket)
   {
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
	
   // listenes service added event and establish connection to
   void onEchoServiceRegistered(JuncTrack track)
      (ServiceAddedEvent<Nothing, StringMessage, ServiceAddress> event)
   {
      track.connect<Nothing, StringMessage, ServiceAddress>(event.service.address)
         .onComplete(onEchoClient(track));            
   }

   // station start method
   shared actual Promise<Object> start(JuncTrack track, Junc junc) {
      track.juncEvents.onData(onEchoServiceRegistered(track));      
      // register echo service which receives messages
      return track.registerService<Nothing, StringMessage, ServiceAddress>
         (echoAddress).onComplete (
            // service registration handler
            (JuncService<Nothing, StringMessage> service) {
               // service has been registered - listen connection
               service.onConnected(onEchoService(track));
            }
         );
   }
}

```

> See [[deploying stations|Junc-application#deploying-stations]] to learn how to start this.

Both ways - exchanging data via pure socket or using message are similar but have some difference:  
* Pure socket may have any number of handlers while message has only one handler.  
* When socket received data the reason it comes is not so obvious while message is replied on well-known request.  
* Socket may use type narrowing and [eventing](#eventing) while message operates only with some kind _final_ type.  
* Messages are not applicable with some services (for example, TCP clients and servers), while sockets are rather general and may be used in many cases.


### Eventing

It may be recommended to read also Gavin King [[post|http://ceylon-lang.org/blog/2015/04/19/observable/]] this approach is impressed from.

The main _eventing_ idea is to use cute way to subsribe on particular event we are interested in.  

We have already seen events in above example with `onEchoServiceRegistered` function which listens one of _Junc event. Let's have more detailed look on them. _Junc_ sends these events to every created track. So, anybody may subscribe to. The events include [[service|Beginning#services]], [[connector|Extensions#connectors]] and [[workshop|Extensions#workshops]] adding and closing.

The _JuncEvent_ is declared as follow:

```Ceylon
shared abstract class JuncEvent()
  of ServiceAddedEvent<Nothing, Nothing, JuncAddress>
  |ServiceClosedEvent<Nothing, Nothing, JuncAddress>
  |ConnectorAddedEvent<Nothing, Nothing, Nothing>
  |ConnectorRemovedEvent<Nothing, Nothing, Nothing>
  |WorkshopAddedEvent<Nothing, Nothing, JuncAddress>
  |WorkshopRemovedEvent<Nothing, Nothing, JuncAddress>
{}
```

We may receive any of the above events listening `JuncTrack.juncEvents`. Consider now we are interested in service added event of specific type. Say, we interested in `ServiceAddedEvent<String, String, ServiceAddress>` to be notified when `JuncService<String, String>` with address of `ServiceAddress` type is registered. That's possible by adding listener of corresponding type:  
```Ceylon
track.juncEvents.onData((ServiceAddedEvent<String, String, ServiceAddress> event) => ...);
```  
Powerful, isn't it!

Now we can rewrite example from [[beginning tour|Beginning#example]] to listen service added event and then connect to:

> The example is available on [examples folder](https://github.com/JuncDev/Junc-wiki/tree/master/examples/source/herd/junc/examples/echo).  

```Ceylon

shared class EchoStation() satisfies Station {

    // address implementing echo service has to listen to
    ServiceAddress echoAddress = ServiceAddress("echo service");

    // handler - echo service connected
    void onEchoService(JuncSocket<String, String> socket) {
        // listen data emission and resend it back
        socket.onData((String data) => socket.publish(data));
    }

    // handler - echo client connection established
    void onEchoClient(JuncSocket<String, String> socket) {
        String hello = "Hello!";
        // listen data emission - it must be the same as sent 'hello'
        socket.onData (
            (String data) => print("sent '``hello``' and received '``data``'")
        );
        // send data to service
        socket.publish(hello);
    }
   
    // listener of service added event
    void onEchoServiceRegistered(JuncTrack track)
           (ServiceAddedEvent<String, String, ServiceAddress> event)
    {
        track.connect<String, String, ServiceAddress>(address)
           .onComplete(onEchoClient);            
    }

    // station start method
    shared actual Promise<Object> start(JuncTrack track, Junc junc) {
       // register echo service
       track.juncEvents.onData(onEchoServiceRegistered(track));
       return track.registerService<String, String, ServiceAddress>
         (echoAddress).onComplete (
             // service registration handler
             (JuncService<String, String> service) {
                // service has been registered - listen connection
                service.onConnected(onEchoService);
              }
         );
    }
}

```

With this approach particular event system may be developed and used in type-safe, powerful and cute way.

***

That's all about advanced communications but you migth continue with [[tracks and threads|Tracks and threads]], [[scalability|Scalability]] and [[extensions|Extensions]] which describe other interesting features of the _Junc_.

