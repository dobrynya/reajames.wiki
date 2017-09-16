Request reply integration pattern from a client's perspective
===========================================================
Frequently an application should be integrated with another one using JMS as a transport layer. So it is very simple to use ReaJames in addition to a Reactive Streams implementation. For example we can use Akka Streams. 

The task is to accomplish the following
* request a server with some client request 
* each client should use its own destination for server's response
* receive server's response and print it

Let's move on
```scala
import akka.stream.scaladsl._ 
import akka.actor.ActorSystem 
import akka.stream.ActorMaterializer 
import javax.jms.{TextMessage, ConnectionFactory, Session} 

object ClientRequestReply extends App {

  def connectionFactory: ConnectionFactory
  def clientRequests: Source[ClientRequest, NotUsed]

  implicit val system = ActorSystem("test") 
  implicit val ec = system.dispatchers.lookup("akka.stream.default-blocking-io-dispatcher") 
  implicit val mat = ActorMaterializer() 
  val connectionHolder = new ConnectionHolder(connectionFactory) 

  val serverInput = Queue("server-input")
  val serverResponse = TemporaryQueue()

  val requestFactory = 
     (session: Session, req: ClientRequest) => session.createTextMessage(req.asText)

  clientRequests.runWith(Sink.fromSubscriber(new JmsSender(connectionHolder, 
    serverInput, enrichReplyTo(serverResponse)(requestFactory))))  

  Source.fromPublisher(new JmsReceiver(connectionHolder, serverResponse).collect {
    case msg: TextMessage => msg.getText
  }.runForeach(serverResponse => println(serverResponse)
}
```
As you can see it is so simple as it should be. Several lines of bootstraping infrastructure and describing details of the request reply channel.