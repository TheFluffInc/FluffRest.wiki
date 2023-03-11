# Making requests

## Creating the client

Here is how you can create the basic client. Here is the parameters :
* The first one is the root url of the api you target, all request will start with this string.
* Then you have to provide a .NET `HttpClient`, you can simply create it or get it from a factory depending on the architecture of you project.

```csharp
var client = new FluffRestClient("https://api.example.com/v1", new HttpClient());
```

## HTTP Verbs

All common verbs are supported in Fluent, but you can also make some with custom verbs using a `HttpMethod` from .NET:

Every request initiator ask for a "route" parameter, it's the endpoint you want to call. For the example url above the request will be sent in this example to https://api.example.com/v1/endpoint.

```csharp
var client = new FluffRestClient(...);

var getReq = client.Get("endpoint");
var postReq = client.Post("endpoint");
var patchReq = client.Patch("endpoint");
var putReq = client.Put("endpoint");
var deletetReq = client.Delete("endpoint");

var headReq = client.Request(HttpMethod.Head, "endpoint");
```

## Query Parameters

You can add query parameters to your requests. It support string serialization of int short and longs.

The parameters will be automatically converted in the url format.

```csharp
getReq = getReq.AddQueryParameter("id", 1);
```

Duplicate parameter handling is setup in the client, see configuration page.

## Headers

You can setup headers on the client to be set globally for each request made with the client.

```csharp
client = client.AddDefaultHeader("x-demo", "value");
```

Or it can be set for one request

```csharp
var request = client.Get("endpoint").AddHeader("x-demo", "value")
```

It will add a header in the final request, duplicate header handling is configured on the client, see configuration page.

## Body

You can add a body to your requests, it will be automatically converted to JSON using `System.Text.Json`

```csharp
var request = client.Post("endpoint").AddBody(object)
```

## Executing

Finally once your request is ready you can execute it

```csharp
await request.ExecAsync();
```

You can forward a cancellation token, also see automatic cancellation tokens if you don't want to manualy deal with it

```csharp
await request.ExecAsync(cancellationToken);
```

You can have the result deserialized from JSON into a DTO

```csharp
var dtoResult = await request.ExecAsync<MyDto>();
```