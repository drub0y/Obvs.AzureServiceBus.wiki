# Overview

The point of using the Obvs library in the first place is to abstract you from working with any specific transport's APIs
directly and let you work with your domain specific message types instead of having to treat that as "body" data over a transport. The downside is that you lose direct access to the underlying transport message which has many properties on it that allow you to either control how/when that message is delivered or allow you to understand details about the delivery of that message. 

In Azure Service Bus's case, the `BrokeredMessage` class is the type that represents the transport of the message through the bus. While it is the goal of the `Obvs.AzureServiceBus` integration library to abstract you from that as much as possible so you can stay as transport agnostic as possible in your code, there are still use cases where it is desirable to be able to read/write various transport message properties.

# Message Properties Provider API
The `Obvs.AzureServiceBus` integration library achieves this via the `MessagePropertiesProvider` API which abstracts away how the message properties are provided. You access can access the various properties via two extension methods:

  * The `GetIncomingMessageProperties<TMessage>` extension method returns an `IIncomingMessageProperties` that contains read-only message properties related to incoming messages (e.g. `DeliveryCount`).
  * The `GetOutgoingMessageProperties<TMessage>` extension method returns an `IOutgoingMessageProperties` that contains read/write message properties related to outgoing messages (e.g. `ScheduledDeliveryTimeUtc`).

## Default implementation
The default implementation works directly with the messages Azure Service Bus `BrokeredMessage` class under the covers. No special code is needed in your application for this to happen.

## Unit testing
The default implementation will not work in unit tests because there is no easy way to mock the `BrokeredMessage` class. For testing purposes, you can configure a "fake" `IMessagePropertiesProvider` which is provided out of the box by calling the `MessagePropertiesProvider::UseFake()` API in your tests.

For more control over properties for the purpose of a particular test you can supply your own mock/fake `IMessagePropertiesProvider` via the `MessagePropertiesProvider::Use` API.