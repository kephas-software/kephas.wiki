Application components and services are just pieces in a big puzzle, requiring in most cases to interact and communicate. The simplest interaction is when inside a component the counterpart is identified, either directly or by the means of [[dependency injection|Composition and Dependency Injection]], and the required API method is called. This implies first of all to know which component handles the message needing to be sent and, secondly, that component to be in the same process.

The messaging infrastructure Kephas provides addresses these key issues:
* The communication may be performed among loosely coupled components. The components communicate through the means of a _message_, not knowing about each other, not being necessarily in the same process.
* Two kinds of patterns are supported by default:
  * _Request/Response_: The requester send a message to be processed and awaits for the response.
  * _Publisher/Subscriber_: The publisher emits an event for which subscribers are notified when it occurs.
* The infrastructure may be extended to support other types of patterns, as needed.

To anticipate a little bit, using the messaging infrastructure is as simple as that:

```C#
    var message = new PingMessage();
    var pingBack = await requestProcessor.ProcessAsync(message).PreserveThreadContext();
    var serverTime = pingBack.ServerTime;
```

So, there is no information whatsoever about who processes the message, only the message processor taking the responsibility of carrying this to a good end.

# Messages

The message is the content of communication. A message:
* implements `IMessage`. This is only a marker interface so that messages may be identified as such and no other kind of objects are communicated.
* is serializable. This is somehow natural, as the communication may happen inter-processes and even across machines.

Message types play an important role, as they are used to filter message handlers (more about this in the [[message handlers|Architecture-of-messaging#Message handlers]] section. Additionally, a message may provide a name, also used in the same purpose, retrieved:
* as the _MessageName_ property of the message class -or-
* as the dynamic _MessageName_ property in the case of a dynamic message object.

## Events

Events are a special case of messages targeting the _Publisher/Subscriber_ pattern. An event:
* implements `IEvent`. This is also a marker interface inheriting from `IMessage`.

# Message handlers

A message handler is an [[Application Services|application service]] processing a message of a given type.
* implements the `IMessageHandler<TMessage>` application service contract.
* provides the `ProcessAsync` method where the message handling takes place.

Typically, a message handler specializes the `MessageHandlerBase<TMessage, TResponseMessage>` base class, which takes care of basic message type checks and provides an overridable typed `ProcessAsync` method.

> Note: message handlers are **NOT** shared application services. This is by design, so that any resources hold during the message processing can be disposed freely at the end. Therefore they can be safely implemented as _statefull_.