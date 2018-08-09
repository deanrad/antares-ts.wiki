Antares architecture can be described in 3 words:

> _Observables, driving Renderers_

## Observables
On the one hand, you have Observables. This is a datatype in JavaScript, like Promise, which can yield results over time. But it's a richer abstraction, in that it:

* Can control the process that produces the value, not just work with the value 
* Can produce multiple values
* Has a rich pure-functional API for composing

Put another way, these points say that an Observable:

* Is cancelable
* Is like a stream
* Has no need to nest callbacks to do alot of stream-fu


## Renderers

TODO