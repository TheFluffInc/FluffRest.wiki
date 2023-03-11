# What is configurable ?

You can configure the bahviour of the client on some aspects with configuration :

* Ensuring success response code
* Duplicate Headers
* Duplicate Default Headers
* Duplicate Query Parameters key
* Auto Cancellation

# Actually configuring the client

Configuration is setup at the creation of the client. For the moment you can't edit the settings after creation.

```csharp
var settings = new FluffClientSettings();
var client = new FluffRestClient(url, new HttpClient(), settings);
```

# Ensure success code 2XX

Set the boolean like this :
* `true` (default) : Will throw if the response is not 2XX.
* `false` : Will never throw if response is not 2XX.

Give the desired bool to the setting like this.
```csharp
var settings = new FluffClientSettings(ensureSuccessCode: false);
```

# Duplicate headers

Using the enum `FluffDuplicateHeaderHandling` you can specify the behaviour as :
* `Throw` (default) : If two header are added with the same name, and exception will be thrown.
* `Ignore` : New value will not replace old value.
* `Replace` : New value will replace existing value.

Give the desired enum to the setting like this.
```csharp
var settings = new FluffClientSettings(duplicateHeaderHandling: FluffDuplicateHeaderHandling.Ignore);
```

# Duplicate conflict between default headers and request headers

Using the enum `FluffDuplicateWithDefaultHeaderHandling` you can set how to handle duplicates header betwwen request specific ones and default client ones :
* `Throw` (default) : Will throw in case of a conflict.
* `Ignore` : Will ignore request header.
* `Replace` : Will override default header.

Give the desired enum to the setting like this.
```csharp
var settings = new FluffClientSettings(duplicateDefaultHeaderHandling: FluffDuplicateWithDefaultHeaderHandling.Ignore);
```

# Duplicate query parameters

Using the enum `FluffDuplicateParameterKeyHandling` you can specify the behaviour as :
* `Throw` (default) : Will throw an exception if you add a parameter with the same key.
* `Ignore` : Existing value for this key will be preserved.
* `Replace` : New value will replace existing value.

Give the desired enum to the setting like this.
```csharp
var settings = new FluffClientSettings(duplicateHandling: FluffDuplicateParameterKeyHandling.Ignore);
```

# Auto cancellation

Using the enum `FluffAutoCancelHandling` you can specify the behaviour as :

* `PerEndpoint` (default) : Each endpoint will be assigned a cancellation source, meaning that if you call the same endpoint the new request will cancel the old one but only for this endpoint.
* `PerClient` : Every request made will trigger the cancelation of the previous one, regardless of the endpoint.

```csharp
var settings = new FluffClientSettings(autoCancelHandling: FluffAutoCancelHandling.PerClient);
```