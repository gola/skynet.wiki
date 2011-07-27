## Installation Problems
1. I have errors installing doozer, protobuf, and other packages that I need. Why?
   * You might be using the latest, cutting edge version of golang. It is best to use the [most recent release](http://golang.org/doc/install.html#fetch).

## Basics
1. What is Skynet?
   * It's a protocol for communication of availability among inter-related processes. **skylib** is a library to facilitate that protocol.
1. Is Skynet [SOA](http://en.wikipedia.org/wiki/Service-oriented_architecture)?
   * Kind of, but more informal. There are no generic messages in Skynet right now like there woud be in real SOA,
and you can't subscribe to a message or message pattern.
   * Similar to SOA is the fact that you can chain together several service calls and have each one modify the response before sending it back to the client, and you can modify that chain on the fly. The services are in some sense *composable*.
1. What does that chaining let me do?
   * You can introduce authorization without changing any APIs.
   * You can log every request without changing the actual service.
   * We switched from file logs to **Mongo** centralized logging just by changing a route.

## Comparing Skynet to other architectures
1. How would you compare skynet to HAProxy?
   * HAProxy is not as configurable as skynet is - nor as monitorable - but you could do some of the same things.
   * Skynet isn't intended to be a load balancer on its own.  Skynet has load balancing built into all of its service tiers.
1. Why is HAProxy faster?
   * HAProxy loads configuration and runs. Skynet listens for configuration changes and adjusts to them as they come, so there are cycles burned on listening and adapting.
   * Skynet uses RPC to talk among layers. HAProxy is just an HTTP proxy that is smart enough to use some load balancing patterns.
   * Other optimizations.
