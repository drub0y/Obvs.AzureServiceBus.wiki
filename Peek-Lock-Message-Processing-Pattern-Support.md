# Introduction
Azure Service Bus supports two different patterns of message processing:

1. Receive and Delete - _todo: explain this pattern briefly_
2. Peek Lock - _todo: explain this pattern briefly_

In order to leverage the Peek Lock pattern, the Azure Service Bus Transport for Obvs provides a base class provides some additional messaging functionality beyond the base Obvs Framework.

# Opt-in to the Peek Lock Messaging Pattern
The first thing you must do to opt-in to the Peek Lock messaging pattern is to derive your base most message class from `PeekLockMessage`. This abstract class itself derives from the standard `IMessage` interface that all messaging classes must derive from when working with the core Obvs Framework. The class itself exposes no extra state or functionality. It is, for all intents and purposes, a marker class that let's the Obvs Azure Service Bus Transport know that you require Peek Lock control over your messages.

*NOTE*: A future version of the library will likely remove this requirement in favor of proxy classes. See #13 for more information.

# Specify MessageReceiveMode.PeekLock when configuring a particular messaging entity
When configuring a messaging entity using the configuration methods such as `UsingQueueFor` or `UsingSubscriptionFor` use an overload that takes a `MessageReceiveMode` parameter and specify the `PeekLock` option. 

# Peek Lock Message Control
As mentioned, the `PeekLockMessage` class itself does not provide any addition functionality. Instead, the framework offers an extension method of the `IMessage` class called `GetPeekLockControl` that returns an `IMessagePeekLockControl` instance that provides the Peek Lock control methods.

