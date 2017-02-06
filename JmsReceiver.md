JmsReceiver
===========
JmsReceiver is desined as described in its name for listening a JMS destination and passing arrived messages for processing by downstream. As a destination ReaJames supports Queue, Topic, TemporaryQueue, TemporaryTopic.

Create JmsReceiver as follows
```scala
import ru.reajames._
import org.reactivestreams.Publisher
import javax.jms.{ConnectionFactory, Message}
import scala.concurrent.ExecutionContext

def connectionFactory: ConnectionFactory

// this thread pool will be used to blockingly receive messages
implicit val executionContext: ExecutionContext 

val connectionHolder = new ConnectionHolder(connectionFactory)

val inputQueue: DestinationFactory = Queue("input-queue")

val receiver: Publisher[Message] = new JmsReceiver(connectionHolder, inputQueue)

receiver.subscribe(new OnNextSubscriber(message => println(message))

```

As JmsReceiver blocks a thread in a thread pool it is required to use intended thread pool for IO operations with large enough number of threads. In other case it is possible to encounter thread pool starvation and application will not be too responsive.
Receiving and cancellation of subscription happen on a separate thread so caller's thread is not affected.