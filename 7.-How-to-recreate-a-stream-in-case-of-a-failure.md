Recreate a stream in case of a failure
======================================

Sometimes a JMS broker can be faulty or down due to maintenance. A stream connected to this broker will be completed as failed. Application should recreate the stream to function properly. It can be achieved several ways. So here is one of them.

```scala
import akka._
import pattern.{after => afterDelay}
import akka.stream.scaladsl._
import concurrent._

def source: Source[String]

def createSender(source: Source[String, NotUsed], destination: DestinationFactory, connectionScheduler: => Future[Boolean])
                (implicit val ec: ExecutionContext) = {
  val sender = new JmsSender(connectionHolder, destination, text2textMessage)
  source
    .via(Flow.fromProcessor(() => sender))
    .runWith(Sink.ignore)
    .recoverWith {
      case th =>
        connectionRescheduler.flatMap(_ => createSendingStream(source, connectionRescheduler))
      }
}

// instantiate a sender that will reschedule connection within 1 minute after a failure
// rescheduling logic can be more sofisticated
createSender(source, Topic("app-events"), afterDelay(1 minute, system.scheduler)(Future.successful(true)))
```

The same rescheduling mechanism can be implemented for JmsReceiver as well. 