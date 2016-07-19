# Client

The easiest way to call a service that is protected by Auth0, is to use the `AuthHandler`. The `AuthHandler` is a `MessageHandler` for an `HttpClient`.

```cs
Auth0ClientSettings clientSettings = new Auth0ClientSettings { Auth0ServerUrl = "https://example.auth0.com/", Auth0RefreshToken = "..." };
IAuth0TokenProvider tokenProvider = new Auth0TokenProvider(myLoggerFactory, clientSettings);
string clientId = "...";
var handler = new AuthHandler(myLogger, tokenProvider, clientId);
var client = new HttpClient(handler);
client.GetAsync(myUrl);
```

# Server

When offering a service that leverages Auth0 for authentication, the main difference is whether to offer protection through Cookie Authentication (usually UI based applications) or Bearer token (usually web APIs).

## Bearer token authentication

```cs
services.UseAuth0("https://example.auth0.com", clientId, clientSecret, claims => { /* callback when user information got available, to assign specific values or do additional logging, etc. */ })
```

## Cookie authentication

```cs
Auth0Settings settings = new Auth0Settings { ... };
services.SetJwtBearer(settings, claims => { /* callback when user information got available, to assign specific values or do additional logging, etc. */ })
```