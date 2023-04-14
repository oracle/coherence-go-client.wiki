## What is the Coherence Go Client?

The Coherence Go Client allows Go applications to act as cache clients to a Coherence Cluster using Google's gRPC framework for the network transport.

## What versions of Golang are supported?

The Coherence Go Client supports Go version 1.19 and above.

> Note: Version 1.18 of Golang is not supported due to various generics bugs in Golang itself.

## What Coherence versions can I Connect to?

The following Coherence versions are supported with a configured [gRPCProxy](https://docs.oracle.com/en/middleware/standalone/coherence/14.1.1.2206/develop-remote-clients/using-coherence-grpc-server.html).

* Coherence CE versions 22.06.4+ and 23.03+
* Coherence Commercial versions 14.1.1.2206.4+

## Does the Go Client Support Generics?

Yes, the Coherence Go Client fully supports Golang Generics when accessing Coherence API's.

## What Coherence API Features are Supported?

* Familiar Map-like interface for manipulating cache entries including but not limited to:
  * `Put`, `PutIfAbsent`, `PutAll`, `Get`, `GetAll`, `Remove`, `Clear`, `GetOrDefault`, `Replace`, `ReplaceMapping`, `Size`, `IsEmpty`
* Cluster-side querying, aggregation and filtering of map entries
* Cluster-side manipulation of map entries using EntryProcessors
* Registration of listeners to be notified of:
  * mutations such as insert, update and delete on Maps
  * map lifecycle events such as truncated, released or destroyed
  * session lifecycle events such as connected, disconnected, reconnected and closed
* Support for storing Go structs as JSON as well as the ability to serialize to Java objects on the server for access from other Coherence language API's

## How Is Data Stored in Coherence?

By default, the Coherence Go Client serializes any keys and values to JSON and then stores them as JsonObjects in Coherence.
This is usually sufficient for most applications where you are only accessing your data via the Go Client.

If you wish to access your data via other clients such as Java, JavaScript, C++, .NET or Python, you can use Java classes, known to Coherence server,
representing the data model. 

See the [Documentation](https://pkg.go.dev/github.com/oracle/coherence-go-client) for more information.

## Where Can I Find Code Examples?

See the list of examples [here](https://github.com/oracle/coherence-go-client/tree/main/examples)](https://github.com/oracle/coherence-go-client/tree/main/examples).

## Where Can I Find More on Coherence?

* [Coherence Community](https://coherence.community/)
* [Coherence on GitHub](https://github.com/oracle/coherence)
* [Blog](https://medium.com/oracle-coherence)
* [Oracle Coherence YouTube Channel](https://www.youtube.com/OracleCoherence) 

## What Other Clients Does Coherence Provide

* [Java](https://docs.oracle.com/en/middleware/standalone/coherence/14.1.1.2206/develop-remote-clients/using-coherence-java-grpc-client.html)
* [JavaScript](https://github.com/oracle/coherence-js-client)
* [Python - BETA](https://github.com/oracle/coherence-py-client)
* [C++](https://github.com/oracle/coherence-cpp-extend-client)
* [.NET](https://github.com/oracle/coherence-dotnet-extend-client)
* [REST](https://docs.oracle.com/en/middleware/standalone/coherence/14.1.1.2206/develop-remote-clients/introduction-coherence-rest.html)