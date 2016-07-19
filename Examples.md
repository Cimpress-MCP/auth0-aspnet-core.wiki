# Examples

## When accessing a service that is protected by Auth0

The easiest is to integrate with `AuthHandler`, a `MessageHandler` for an `HttpClient`.

```cs
Auth0ClientSettings clientSettings = new Auth0ClientSettings { Auth0ServerUrl = "https://example.auth0.com/", Auth0RefreshToken = "..." };
IAuth0TokenProvider tokenProvider = new Auth0TokenProvider(myLoggerFactory, clientSettings);
string clientId = "...";
var handler = new AuthHandler(myLogger, tokenProvider, clientId);
var client = new HttpClient(handler);
client.GetAsync(myUrl);
```

## When offering a service that leverages Auth0 for authentication

To offer authorization endpoints for Bearer tokens (usually used for APIs):

```cs
services.UseAuth0("https://example.auth0.com", clientId, clientSecret, claims => { /* callback when user information got available, to assign specific values or do additional logging, etc. */ })
```

To offer authorization endpoints for Cookie authentication (usually used for UI applications):

```cs
Auth0Settings settings = new Auth0Settings { ... };
services.SetJwtBearer(settings, claims => { /* callback when user information got available, to assign specific values or do additional logging, etc. */ })
```