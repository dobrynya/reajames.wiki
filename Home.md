ReaJames
========
ReaJaMeS adapts Java Messaging Service a.k.a. JMS to [Reactive Streams](http://www.reactive-streams.org/) interfaces.

Reactive Streams describe three main components which form data stream:

* **Publisher** is a source of events or messages
* **Subscriber** is a consumer of event or messages
* **Processor** is a mediator component being Publisher and Subscriber at the same time 
* **Subscription** is a component for controlling lifecycle and backpreassure

ReaJames supplies the following components:
* **ConnectionHolder** to open connection by provided JMS ConnectionFactory and reuse open connection by all component
* **JmsReceiver** to listen a JMS destination and passing arrived messages to downstream for further processing if requested
* **JmsSubscription** to control the receiver
* **JmsSender** to send messages received from upstream to a JMS destination

ReaJames does not block calling thread as it operates on provided thread pool (scala.concurrent.ExecutionContext). 
When requested JmsReceiver listens a JMS destination blocking one of threads in the thread pool. Message processing happens on the same thread. When there is no request to receive or send messages ReaJames releases blocked thread, it aims to minimizing resource consumption.

Benefits 
* unified interfaces and interoperability with other RS implementations and frameworks such as Akka Streams etc, clearly specified behaviour
* great simplification of client code when using JMS as a transport
