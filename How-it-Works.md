## Basics

By Microsoft's design, Asp.Net applications are designed to run in their own App Domain. Microsoft has an article that explains what App Domains are [here](https://msdn.microsoft.com/en-us/library/2bh4z9hs(v=vs.110).aspx). As such, ANTS creates an App Domain for each instance of an Asp.Net application. The HttpClient you get back from the `AspNetTestServer.GetHttpClient` method allows any App Domain to send http requests to any instance of an Asp.Net application that ANTS is running. Each instance of an Asp.Net application is assigned a unique domain (i.e. something.com). This domain is used by the custom HttpClient to route http requests to the correct Asp.Net application instance. ANTS will serialize the http request and put it in a queue to be processed by the Asp.Net application. After the Asp.Net application finishes the request, the response is serialized and passed back to the HttpClient.

### Integrated vs Classic Pipeline

Prior to IIS 7, Classic Pipeline mode was the only option for processing http requests with IIS. In this mode IIS reads the entire http request into memory before passing it to the Asp.Net application to be processed. IIS then reads the entire response from the Asp.Net application into memory before sending that response to the client.

Integrated mode allows incoming request data to be passed directly to the Asp.Net application instead of being cached in memory until the entire request was received. In addition, the Asp.Net application could send response data directly to the client without the response being cached in memory until the response was completed.

Integrated mode added support for things like [Comet Programming](https://en.wikipedia.org/wiki/Comet_(programming)) and [Web Sockets](https://en.wikipedia.org/wiki/WebSocket). However, this feature solely exists in IIS only and is not supported by ANTS, Cassini, ASP.NET Mono, or any other server tech.

