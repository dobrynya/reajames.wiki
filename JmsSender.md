JmsSender
=========
JmsSender is intended for sending messages to a JMS destination. As destinations ReaJames supports Queue, Topic, TemporaryQueue, TemporaryTopic.

When subscribed JmsSender requests one message by one to minimize possibility of lost messages so I advise to buffer messages in previous stages to improve throughput.

Sender required a message factory (aka message serializer) to be provided by clients as it needs to convert data element to a JMS Message.
```scala
import ru.reajames._
import org.reactivestreams.Publisher
import javax.jms.{ConnectionFactory, Session, Message}
import scala.concurrent.ExecutionContext

def connectionFactory: ConnectionFactory

val publisher: Publisher[String]

// this thread pool will be used to blockingly receive messages
implicit val executionContext: ExecutionContext 

val connectionHolder = new ConnectionHolder(connectionFactory)

val output: DestinationFactory = Topic("application-events")

val serializer = (session: Session, data: String) => session.createTextMessage(data)

val sender: Subscriber[String] = new JmsSender(connectionHolder, output, serializer)

publisher.subscribe(sender)

```

Sometimes clients want more sofisticated control over messages to be sent so you can do required enrichments in supplied message factory as follows
```scala

def asXml(data: Data): String

val messageFactory = (session: Session, data: Data) => {
  val message = session.createTextMessage(asXml(data)
  message.setCorrelatioID(data.id)
  message
}  

val sender = new JmsSender[Data](connectionHolder, Topic("notifications"), messageFactory)
```

There is also an ability to customize destination depending on payload
```scala
def asXml(data: Data): String

val routingMessageFactory: DestinationAwareMessageFactory[Data] = (session: Session, data: Data) => {
  val queues = Map(1 -> Queue("high-priority"), 2 -> Queue("low-priority"))
  session.createTextMessage(asXml(data)) -> queues(data.priorityValue) // any behavior is possible
}

val sender = new JmsSender[Data](connectionHolder, routingMessageFactory)
```

It is possible to subscribe to JmsSender's events such as stream completed or failed. For example we can process a failure when sending messages to a broker as follows

```scala
val sender: Subscriber[String] = new JmsSender(connectionHolder, output, serializer)
sender.subscribe(new Subscriber[Nothing] {
  def onSubscribe(s: Subscription): Unit = ()
  def onError(t: Throwable) = (/* do something on failed stream */)
  def onComplete() = (/* do something on completed stream */)
  def onNext(t: Nothing) = ??? // never being called
})
```