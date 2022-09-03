Event-Driven Development is a modern expansion of the traditional **Observer Pattern**.

Where _Event-Driven Development_ differs is that, instead of the _Observer_ having to directly register itself with the _Observable_; in an _Event-Driven System_, the _Observer_ does not need to be contextually aware of the _Observable_ at all.

Instead, individual _Components_ of your system can - whenever they need to - _Listen_ for and _Dispatch_ **Events**, which are nothing more than a _Payload of Information_ with a _Defined Type_.

In this way, what would have been considered an _Observer_ is now entirely _Decoupled_ from what would have been considered the _Observable_.

Even better, the _Observer_ does not need to _care_ about where an **Event** is coming from. In this way, multiple _Components_ within your system can produce and _Dispatch_ Events, and the _Observer_ can treat them all equally.