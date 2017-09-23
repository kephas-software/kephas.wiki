Application components and services are just pieces in a big puzzle, requiring in most cases to interact and communicate. The simplest interaction is when inside a component the counterpart is identified, either directly or by the means of [[dependency injection|Composition and Dependency Injection]], and the required API method is called. This implies first of all to know which component handles the message needing to be sent and, secondly, that component to be in the same process.

The messaging infrastructure Kephas provides addresses these key issues:
* The communication may be performed among loosely coupled components. The components communicate through the means of a _message_, not knowing about each other, not being necessarily in the same process.
* Two kinds of patterns are supported by default:
  * _Request/Response_: The requester send a message to be processed and awaits for the response.
  * _Publisher/Subscriber_: The publisher emits an event for which subscribers are notified when it occurs.
* The infrastructure may be extended to support other types of patterns, as needed.

# Messages

The message is the content of communication. A message:
* implements _IMessage_. This is only a marker interface so that messages may be identified as such and no other kind of objects are communicated.
* is serializable. This is somehow natural, as the communication may happen inter-processes and even across machines.

## Events

Events are a special case of messages targeting the _Publisher/Subscriber_ pattern. An event:
* implements _IEvent_. This is also a marker interface inheriting from _IMessage_.