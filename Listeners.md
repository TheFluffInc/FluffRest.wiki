# Purpose ?

The purpose of the listeners is to allow you to extend the features of the client, or to inforce guidelines and or settings.

# How it works

First of all you need to create a class that use the `IFluffListener` interface.

In it there is 3 methods that are called during the request pipeline:

* `OnRequestSentAsync` : Is called before the request is sent, here you can manipulate the request before it is sent.
* `OnRequestReceivedAsync` : Is called when a request is received.
* `OnRequestHttpFailedAsync` : Is called when a request fail due to an HttpException.

# OnRequestSentAsync

This method allow you to override the message being sent, you must return a `HttpRequestMessage` otherwise it will clear the request, and an empty request will be sent.

```csharp
public async Task<HttpRequestMessage> OnRequestSentAsync(HttpRequestMessage request, CancellationToken cancellationToken)
{
    // Do something
    return request;
}
```

# OnRequestReceivedAsync

This method allow you to add your own validation or logic after the request is sent, please note that if you have configured `ensureSuccessCode` to true in the settings and the response is not 2XX this method will nbot be called.

```csharp
public async Task OnRequestReceivedAsync(HttpResponseMessage response, CancellationToken cancellationToken)
{
    // Do something
}
```

# OnRequestHttpFailedAsync

This method allow you to remap exceptions or add you own logic on how to handle exceptions when request fails.

```csharp
public async Task OnRequestHttpFailedAsync(HttpResponseMessage response, CancellationToken cancellationToken)
{
    // Do something
}
```

# Performance

Please not that the listeners are called one by one, any processing time in the listener will impact every request made by the client, so please be careful to this.

# Short circuit

If you throw any exceptions inside the listener it will short circuit the whole request pipeline