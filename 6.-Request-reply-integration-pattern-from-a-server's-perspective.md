Request reply integration pattern from a server's perspective
=============================================================

Let's implement counterparty of the previous example, the server side of the request reply integration pattern.

The task is to accomplish the following
* receive clients' requests
* process it with String.toUpperCase function
* send a response to a destination specified in JMSReplyTo message header

```scala
import akka.stream.scaladsl._ 
import akka.actor.ActorSystem 
import akka.stream.ActorMaterializer 
import javax.jms.{Message, TextMessage} 

object ServerSide extends App {

  def connectionFactory: ConnectionFactory

  implicit val system = ActorSystem("test") 
  implicit val ec = system.dispatchers.lookup("akka.stream.default-blocking-io-dispatcher") 
  implicit val mat = ActorMaterializer() 

  val connectionHolder = new ConnectionHolder(connectionFactory) 
  val serverInput = Queue("server-input")
  
  Source.fromPublisher(new JmsReceiver(connectionHolder, serverIn)).collect { 
    case msg: TextMessage => (msg.getText, msg.getJMSReplyTo) 
  }.runWith(Sink.fromSubscriber(new JmsSender(connectionHolder, replyTo(string2textMessage)))) 
}
```