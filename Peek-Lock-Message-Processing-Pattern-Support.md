Azure Service Bus supports two different patterns of message processing:

1. Receive and Delete
2. Peek Lock

In order to leverage the Peek Lock pattern, the Azure Service Bus Transport for Obvs provides a base class provides some additional messaging functionality beyond the base Obvs Framework.

PeekLockMessage 