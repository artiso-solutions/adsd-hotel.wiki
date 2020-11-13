# November 13th, 2020


# November 3rd, 2020

## Request conventions
Use the `Request` suffix, e.g. `GetFooRequest`.

## Response nullability ([discussion](https://github.com/artiso-solutions/adsd-hotel/discussions/30))
Return `null` when appropriate (no "empty" default values).

## Validation
To be executed on both the API and the client.

## Returning errors
Use a wrapper response with `Result` and `Error` properties.

_Proposal_: provide (NServiceBus) extensions so that both the result and an error can be sent/received:
```csharp
var (result, error) = await client.Request(new FooRequest());
// Request is an extension method that subscribes to two temp queues: one for the result, one for the error

// API
context.ReplyWithError(new Error());
// ReplyWithError is an extension that sends the message to the error-queue specified in the message headers
```

## Branding service boundaries ([discussion](https://github.com/artiso-solutions/adsd-hotel/discussions/14))

Branding will own the values, and variants, of: names, descriptions, additional info...<br/>
The services may use an `InternalName` property, in order to be more readable.<br/>
The `Id` property will be the link between the service's data and the branding's description.

## Storage abstraction
Think about using storage abstractions in order to improve the testability of the APIs.<br/>
Something like the proposal in [PR#13](https://github.com/artiso-solutions/adsd-hotel/pull/13):
```csharp
interface IDataStoreClient
{
    Task AddOrUpdate<T>(T entity);
    Task<T> Get<T>(Expression<Func<T, bool>> filter);
}
```

## Shared endpoint setup
Provide a shared infrastructure project for setting up the defaults on the NServiceBus endpoints (conventions, outbox...).
```csharp
static void Configure(this EndpointConfiguration config)
{
    config.EnableCallbacks();
    config.EnableInstallers();

    config.UseSerialization<NewtonsoftSerializer>();
    config.UsePersistence<InMemoryPersistence>();

    config.Conventions()
        .DefiningCommandsAs(t =>
            t.Namespace != null &&
            t.Namespace.EndsWith(".Commands") &&
            !t.Name.EndsWith("Response"))
        .DefiningMessagesAs(t =>
            t.Namespace != null &&
            t.Namespace.EndsWith(".Commands") &&
            t.Name.EndsWith("Response"))
        .DefiningEventsAs(t =>
            t.Namespace != null &&
            t.Namespace.EndsWith(".Events"));
}
```

Usage on ambassador and API:
```csharp
var config = new EndpointConfiguration("foo");
config.ApplyDefaults();
```