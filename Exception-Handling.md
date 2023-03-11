# Exception on request

When a request fails the `FluffRequestException` is thrown. It contains data about the request and it's status:
* `StatusCode` contains HTTP Status code received from the API.
* `Content` contains string content received from the API.

# Remap exceptions

You can remap exceptions using the Listner and the method on request fail, see in the wiki.

# Deserialize content

You can deserialize received content directly on the exception using the Exception directly.

```csharp
var dto = await exception.DeserializeAsync<MyDto>();
```

It will use the serializer provided to the client or the default JSON one.