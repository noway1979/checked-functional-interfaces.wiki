Welcome to the checked-functional-interfaces wiki!

TODO: 
* use ConcurrentList to collect exceptions
* Thrown exception and suppressed exceptions are of arbitrary order -> race condition. It's ok, but callers must not rely on a special exception subtype to be thrown.