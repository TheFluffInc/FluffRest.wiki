# Purpose ?

Some api servers can send compressed replies using HTTP headers :
* `Accept-Encoding` : The client inform the server of it's capabilities on decompression.
* `Content-Encoding` : The server inform the client on the compression used.

This library can handle all of that under the hood so you don't have to write boilerplate code for it.

# Usage

By default no decompression will be made by the library, you need to explicitly add implementations.

**Currently only `Brotli` is already implemented in the library**

```csharp
// Create client
var client = new FluffRestClient("url", httpClient)

// Register Brotli
client.RegisterCompression(new BrotliFluffCompressor());
```

With the code above the library will write the `Accept-Encoding` header to tell servers it can handle brotli compression.

And it will decompress it for you, you can use the requests as usual.

# Adding implementations

You can add any custom compression by inheriting `IFluffCompressor`

Here is more details on how you can do it :

### AcceptHeaderName

This is the value passed in the http headers for the protocol you are using, for instance for `brotli` it's `br`.

### DecompressAsync

This is the actual method that decompress, please transform the input strem into a byte array with your decompressed data.