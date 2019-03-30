# Using AzureKit library
The `PopForums.AzureKit` library makes it possible to wire up the following scenarios:
* Using Redis for caching (not dependent on Azure specifically)
* Using Azure Storage queues and Functions to queue work for search indexing, emailing and scoring game award calculation
* Using Azure Search

## Using Redis for caching
Redis is a great tool for caching data for a stand-alone instance of the app or between many nodes. The default caching provided by the `PopForms.Sql` implementation uses in-memory cache in the app instance itself, which doesn't work when you have many nodes (that is, several web heads running behind a load balancer, like a scaled-out Azure App Service). Redis helps by caching data in a "neutral" location between these nodes.

To use Redis (which is available all over the place, and _not_ just in Azure), use the following configuration lines in your ASP.NET Core startup:

```
public void ConfigureServices(IServiceCollection services)
{
	services.AddPopForumsRedisCache();
	services.AddSignalR().AddRedisBackplaneForPopForums();
...
```

The first line configures the app to use the Redis caching mechanism. Under the hood, this replaces the `PopForums.Sql` implementation of `ICacheHelper` with the one found in `PopForums.AzureKit`. The second line adds `AddRedisBackplaneForPopForums()` to the configuration of SignalR, so that websocket messages back to the browser are funneled to clients regardless of which web node they're connected to. For example, a user can make a post connected to one node, and the message to update the recent topics page will be signaled to update for users on every node.

You'll also need to setup some values in the `PopForums.json` configuration file:

```
{
  "PopForums": {
    "Cache": {
      "Seconds": 180,
      "ConnectionString": "127.0.0.1:6379,abortConnect=false",
      "ForceLocalOnly": false
    },
...
```

* `Seconds`: The number of seconds to persist data in the cache.
* `ConnectionString`: The connection string to the Redis instance.
* `ForceLocalOnly`: When set to true, the app will not use Redis, just local memory. This might be useful if you scale down to one node and no longer need Redis, but don't want to redeploy, for example.

This version of `ICacheHelper` is actually a two-level cache. The data is stored locally in the instance memory of the web app, as well as Redis, because it's still faster if it can avoid calling over the wire. Invalidation of data is handled over Redis' built-in communication channels. So if you update something with a particular cache key, Redis will notify all nodes to invalidate any local value they have.

If you want to prefix cache keys with a specific string, you can do that by using the dependency injection to replace the default `ITenantService` and implementing its `GetTenant()` method. The default implementation simply returns an empty string.

To run Redis locally, consider using Docker. It only takes a few minutes to setup. Use the Google to figure that out.

## Using Azure Storage queues and Functions
Azure Storage queues can be used instead of using SQL tables. Using SQL for this is not inherently bad, and honestly the volume of queued things in POP Forums probably never gets huge even on a busy forum, with queues you get some of the magic of triggering Azure Functions, for example. These are most logically used when you have functions.

To enable queue usage, use this in your start up config:

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddPopForumsAzureFunctionsAndQueues();
...
```

It's important to _not_ have `services.AddPopForumsBackgroundServices();` in your startup, because this would run the background services in the context of the web app. You don't want that, because you're going to run them in Azure Functions.

You'll also need to add a connection string to your Azure Storage account:

```
{
  "PopForums": {
    "Queue": {
      "ConnectionString": "DefaultEndpointsProtocol=https;AccountName=youraccountname;AccountKey=xxxYourAccountKeyxxx=="
...
```
