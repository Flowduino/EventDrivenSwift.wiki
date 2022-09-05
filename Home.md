# Welcome to the `EventDrivenSwift` wiki!
The purpose of this Wiki is to provide you with a central location to learn about every aspect of `EventDrivenSwift`, particularly in respect of integrating this library into your Swift projects.

# What is Event Driven Development?
Event-Driven Development is a modern expansion of the traditional Observer Pattern.

Where Event-Driven Development differs is that, instead of the Observer having to directly register itself with the Observable; in an Event-Driven System, the Observer does not need to be contextually aware of the Observable at all.

Instead, individual Components of your system can - whenever they need to - Listen for and Dispatch Events, which are nothing more than a Payload of Information with a Defined Type.

In this way, what would have been considered an Observer is now entirely Decoupled from what would have been considered the Observable.

Even better, the Observer does not need to care about where an Event is coming from. In this way, multiple Components within your system can produce and Dispatch Events, and the Observer can treat them all equally.

## Traditional Observer Pattern
_Traditional Observer Pattern_ necessitates direct awareness of an _Observable_ from an _Observer_, which looks like this:
![Diagram of Traditional Observer Pattern](https://github.com/Flowduino/EventDrivenSwift/blob/main/Diagrams/Non-Event-Driven%20SwiftUI%20View.png)
In the above diagram, you can see that each _View Model_ is tightly-coupled to the _Data Model Repository_.

While we can use _Interfaces_ to provide some degree of _decoupling_ by abstracting our references via the _Interface_, meaning that any _Concrete Implementation_ of that _Interface_ will work interchangeably for each of the _View Models_, there are still a number of significant disadvantages to the _Traditional Observer Pattern_:
* Each _Observer_ (the _View Models_ in the above example) presumes that all _Data Models_ will originate from a singular location. In many scenarios, this would not be the case.
* Every time the _Observable_ changes _in any way_, or _for any reason_, all _Observers_ (_View Models_ in the above example) would be _invalidated_ (a state which necessitates an update), thus the associated _Views_ would be _invalidated_ also. This represents a considerable inefficiency, as it is more often not necessary to update an entire View in response to _any_ change. Traditional Observer Pattern doesn't particularly cater to optimised performance.

## Interface-Backed (Protocol-Backed) Observer Pattern
An enhancement over _Traditional Observer Pattern_ is a concept known as _Interfaced-Backed Observer Pattern_. In the _Swift_ programming language, we would call this _Protocol-Backed Observer Pattern_.

This is where an _Observer_ conforms to one (or more) _Interfaces_ (_Protocols_ in Swift) that the _Observable_ has been programmed to invoke in response to specific operations.
![Diagram of Protocol-Backed Observer Pattern](https://github.com/Flowduino/EventDrivenSwift/blob/main/Diagrams/Protocol-Backed%20Observable%20SwiftUI%20View.png)
While the above Diagram may look a little bit complicated at first glance, if you follow each line carefully, you will see that it simply illustrates how each of the three key _Operations_ in the _Observable_ (_Data Model Repository_) will iterate through all _Subscribed Observers_ and invoke the appropriate method for all _Observers_ conforming to the _Protocol_ applicable to that _Operation_.
* `MyModelListViewModel` implements both `DataModelRepositoryAdded` and `DataModelRepositoryDeleted`, so will be notified every time a _Data Model_ is _Added_ or _Removed_, thus invalidating `MyModelListView` and displaying immediately the results of these changes. However, it will _not_ be notified when a _Data Model_ is _Updated_ (i.e. _Modified_).
* `MyModelDetailViewModel` implements only `DataModelRepositoryUpdated`, and so will _only_ be notified every time a _Data Model_ is _Updated_ (i.e. _Modified_), but _not_ when _Models_ are _Added_ or _Removed_.

As you can see, this approach - which is provided by our own [`Observable` Library for Swift](https://github.com/Flowduino/Observable) - affords a number of advantages over the _Traditional Observer Pattern_, in that _Observers_ can be _infinitely-selective_ of which _Observable_ operations are relevant to the _Observer_.

However, the following _disadvantage_ still applies:
* Each _Observer_ (the _View Models_ in the above example) presumes that all _Data Models_ will originate from a singular location. In many scenarios, this would not be the case.

While it is possible for a single _Observer_ to subscribe to multiple _Observables_, this would simply increase the number of _Tight Couplings_ you need to maintain in your codebase.

So, how do we eliminate these couplings completely?

## Event-Driven Observer Pattern
_Event-Driven Observer Pattern_ is the next evolution, expanding upon _Protocol-Backed Observer Pattern_, only dispensing with the need for the _Observer_ to know anything at all about one or more _Observables_.

In _Event-Driven Observer Pattern_, the _Events_ themselves constitute the _Observable_, meaning that it doesn't matter where an _Event_ originates from, literally any Object anywhere in your code can _Listen_ for any number of _Event Types_, and operate upon the _Event Payload_ in the Context applicable to that _Observer_ (_Listener_, when we're talking about _Event-Driven_ systems)
![Diagram of Event-Driven Observer Pattern](https://github.com/Flowduino/EventDrivenSwift/blob/main/Diagrams/Event-Driven%20SwiftUI%20View.png)

As you can see in the above Diagram, there is no longer _any_ coupling between the _View Models_ and the _Data Model Repository_. Indeed, the _View Models_ do not even need to be aware of the existence of the _Data Model Repository_. They will simply receive the applicable _Events_ whenever an operation takes place, and act upon it.

## There are no Silver Bullets!
Always remember that software design and development are about determining and applying the _best pattern, practice, and approach_ for _each individual problem_. There is no such thing as a _one-size fits all_ solution in software, so it is essential that you determine - as part of your planning stage - which pattern/practice/approach (or combination thereof) best resolves each given requirement within your system.

_Event-Driven Observer Pattern_ is an extremely powerful way of abstracting discrete _Components_ of your system, while retaining total _Interoperability_.

## Performance-Centric
`EventDrivenSwift` is designed specifically to provide the best possible performance balance both at the point of *Dispatching* an *Event*, as well as at the point of *Processing* an *Event*.

With this in mind, `EventDrivenSwift` provides a *Central Event Dispatch Handler* by default. Whenever you *Dispatch* an *Event* through either a *Queue* or *Stack*, it will be immediately enqueued within the *Central Event Dispatch Handler*, where it will subsequently be *Dispatched* to all registered `EventThread`s through its own *Thread*.

This means that there is a near-zero wait time between instructing an *Event* to *Dispatch*, and continuing on in the invoking Thread's execution.

Despite using an intermediary Handler in this manner, the time between *Dispatch* of an *Event* and the *Processing* of that *Event* by each `EventThread` is **impressively short!** This makes `EventDrivenSwift` more than useful for performance-critical applications, including videogames!

## Built on `Observable`
`EventDrivenSwift` is built on top of our [`Observable` library](https://github.com/flowduino/observable), and `EventThread` descends from `ObservableThread`, meaning that it supports full *Observer Pattern* behaviour as well as *Event-Driven* behaviour.

Put simply: you can Observe `EventThread`s anywhere in your code that it is necessary, including from SwiftUI Views.

This means that your application can dynamically update your Views in response to *Events* being received and processed, making your application truly and fully multi-threaded, without you having to produce code to handle the intra-Thread communication yourself.

## Built on `ThreadSafeSwift`
`EventDrivenSwift` is also built on top of our [`ThreadSafeSwift` library](https://github.com/flowduino/threadsafeswift), and every public method and member of every type in `EventDrivenSwift` is designed specifically to be *Thread-Safe*.

It is strongly recommended that your own implementations using `EventDrivenSwift` adhere strictly to the best Thread-Safe standards. With that said, unless you are defining a `var` or `func` that is accessible publicly specifically for the purpose of displaying information on the UI, most back-end implemenations built with a pure Event-Driven methodology will not need to concern themselves too much with Thread-Safety.