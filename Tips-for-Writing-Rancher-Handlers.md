# Contents

- [Overview](#overview)
- [Goal of this Document](#goal-of-this-document)
- [Basic Overhead Information](#basic-overhead-information)
  - [The Different Rancher Contexts](#the-different-rancher-contexts)
  - [Why Was That Handler Called?](#why-was-that-handler-called)
  - [How Handlers Are Executed on Enqueued Objects](#how-handlers-are-executed-on-enqueued-objects)
- [Tips](#tips)
  - [Modifying Passed in Objects](#modifying-passed-in-objects)
  - [Returns](#returns)
  - [Errors](#errors)
  - [Structure](#structure)

# Overview
A bulk of the logic in rancher runs as "controller handlers". These handlers are simple functions that _usually_ accept a string and a pointer to a struct that corresponds to a Kubernetes resource. Handlers are added to controllers. Each controller has a Kubernetes resource type that it manages. When an object of that type is created, updated, or deleted the controller assigned to the corresponding type will run all of its handlers on that object. The handlers are executed consecutively in a deterministic order. 

# Goal of this Document
The goal of this doc is to provide the knowledge need to avoid common pitfalls when writing handlers for Rancher. This doc aims to be as un-opinionated as possible. The tips in this doc are only mentioned to prevent bugs. Any tip in this doc should correspond to at least one bug it is aiming to prevent. It will avoid making arbitrary choices and will favor telling the developer what NOT to do instead of any singular way of doing something.

# Basic Overhead Information
This information is geared towards educating the developer just enough on how rancher handlers work "under the hood". These facts should help developers understand how some of the following tips were arrived to and help inform decisions they will make while creating or contributing towards handlers.


## The Different Rancher Contexts
Rancher's controller handlers are executed in one of three possible contexts: `ManagementContext`, `UserContext`, and `ScaledContext`. Context determines, among other things, where those handlers run or which cluster's object events they react to.

`ManagementContext`: handler watches objects in the "local" cluster and will only run in one instance on one Rancher pod, the leader. Management handlers are the most commonly written in rancher; this is because most handlers do not benefit from running on each node.

`UserContext`: handler watches objects in a given downstream cluster and one instance of it will run. A subset of these handlers are executed in the `cattle-cluster-agent` pod in the downstream cluster. The remainder are executed in the "local" cluster (`rancher` pod). The handlers that run in a downstream cluster's agent can be found in the `pkg/controllers/managementagent/` path. This may be confusing since the path contains `management`. That is because it is the user context relative to Rancher, but to the cluster that it is running in it would be the management context. Most of the remaining user handlers that do NOT run in the agent can be found in the `pkg/controllers/managementuser` path.

`ScaledContext`: handler watches objects in the "local" cluster and an instance of the handler will run on each Rancher pod. Scaled handlers are the most infrequently written in Rancher. These are usually for logic related to a node's infrastructure or memory since they relate to each node individually.


## Why Was That Handler Called?

### Enqueuing
The most common reason why a handler method registered to a controller is called is because one object of the controller's managed type has been enqueued.

The word `Enqueue` references when an object is added to its respective controller's work queue. This means the object will be in line to have all of the controller's handlers executed with the object passed in along with its key.

Objects are enqueued:
* **when the application starts**: all objects are enqueued when Rancher, fleet-controller, fleet-agent or any other Wrangler/Lasso based application starts
* **when a handler returns an error**: in logs error lines appear ending with the word "requeuing" ([apart from `409 - Conflict`](https://github.com/rancher/lasso/blob/a86ba6c749aa2c40ebd962b99478f268421e4a61/pkg/controller/controller.go#L191), those are retried silently). If the same handler continuously returns errors on the same object/key, retries are rate-limited. By default, the following delays before the next attempt apply:


![from failure 1 to 12: exponential growth in delays (5 ms * 2 ^ failures), from failure 13 to 30: 30s delay, from failure 31 on: 120s delay (2 minutes)](https://github.com/rancher/rancher/assets/250541/aa915604-cd13-412a-9b53-0e2223df27fc)


X axis: number of failures

Y axis: minimum time waited, in milliseconds, before the next attempt ([details](https://github.com/rancher/lasso/blob/a86ba6c749aa2c40ebd962b99478f268421e4a61/pkg/controller/controller.go#L105-L107))

These delays can be overridden programmatically, per kind, via the `SharedCacheFactoryOptions.KindRateLimiter` option passed to `NewSharedCachedFactory` ([example](https://github.com/rancher/fleet/blob/3130f49a543bd837056066f68f14d561e960c9c1/internal/cmd/controller/controllers/controllers.go#L254-L255)).

* **when an object is created**: `kubectl get -A --output-watch-events --watch-only $TYPE_NAME` will output ADDED lines when this happens
* **when an object is updated**: `kubectl get -A --output-watch-events --watch-only $TYPE_NAME` will output MODIFIED lines when this happens
* **when an object is removed**: `kubectl get -A --output-watch-events --watch-only $TYPE_NAME` will output DELETED lines when this happens

* **when the internal Informer caches re-sync**. For all objects, this happens:
  * [every 10 hours by default](https://github.com/rancher/lasso/blob/a86ba6c749aa2c40ebd962b99478f268421e4a61/pkg/cache/cache.go#L20)
  * [with a different cadence if the CATTLE_RESYNC_DEFAULT environment variable is set](https://github.com/rancher/lasso/blob/a86ba6c749aa2c40ebd962b99478f268421e4a61/pkg/cache/cache.go#L72-L83)
  * it can be overridden programmatically per type via the `SharedCacheFactoryOptions.KindResync` option passed to `NewSharedCachedFactory`
  * it can be overridden programmatically for all types via the `SharedCacheFactoryOptions.SyncOnlyChangedObjects` option passed to `NewSharedCachedFactory` ([example](https://github.com/rancher/fleet/blob/3130f49a543bd837056066f68f14d561e960c9c1/internal/cmd/controller/controllers/controllers.go#L253))
  * for Rancher only, it can be overridden per context via the `CATTLE_SYNC_ONLY_CHANGED_OBJECTS` variable (eg. `CATTLE_SYNC_ONLY_CHANGED_OBJECTS=mgmt,user,scaled`)

* **when the controller's `Enqueue` or `EnqueueAfter` methods are called**. To track down these, assuming a type called `MyType`, check callers of the generated `MyTypeController.Enqueue` and `MyTypeController.EnqueueAfter` methods
* **when a resource targeted by Wrangler's `relatedresource.Watch` or `relatedresource.WatchClusterScoped` is enqueued**. Those functions enqueue objects when "related" objects change. Specifically: every time a "related" object is created/updated/removed some other objects (mapped by a `Resolver`) are fed into an `Enqueuer` which is their controller. To track down these cases, assuming a type called `MyType`, check uses of the generated `MyTypeController` interface, especially instances returned the generated `MyTypeController.Controller` method. If any of those controller instances are used as `Enqueuers` (4th parameter) of `relatedresource.Watch`/`relatedresource.WatchClusterScoped` calls, then the corresponding objects will be enqueued when related objects (5th and following parameters) change
* **when a new handler is registered (eg. `sharedController.RegisterHandler` in lasso's `sharedcontroller.go` is called)**. The moment a handler is registered, it will immediately fire once per object it's intended to handle. To track down these cases, one can use a conditional debugger breakpoint on lasso's `EnqueueKey` method.

### Multiple handler registrations

Nothing prevents a handler from being registered to a controller multiple times, and it will thus be called multiple times every time an object is enqueued (for whatever reasons). Similarly, a handler can be registered to multiple different controllers, and get called every time any object observed by any of those controllers is enqueued. Those controllers might even have different contexts!

An example of such an arrangement can be seen in the `nodesyncer` package. Controllers defined there run in the `ManagementContext` or `UserContext`, all in the `rancher` process, in the upstream cluster. 

The `Register` method is called once per downstream cluster (at registration time). Among parameters it receives there are:

 * a Controller observing core Kubernetes Node objects located in the downstream cluster that is being registered
 * a Controller observing Rancher's v3.Node custom objects, which are all always located in the upstream cluster

Among other thing it registers one handler each:

 * nodeSyncer.sync to the first Controller
 * nodesSyncer.sync to the second

The first is called once every time any Node on any downstream cluster changes (that is not very surprising). Inside of the function body, it `Enqueue`s a v3.Node, which will in turn trigger the second handler (that is also not particularly surprising).

What might be surprising is that, every time the first handler fires, the second handler will fire N times (once per registered cluster)! That happens because nodesSyncer.sync has been registered N times (once per registered cluster).

https://github.com/rancher/rancher/blob/b27a701ed71cbb0ab2223e0805e3e56876a9a83f/pkg/controllers/managementuser/nodesyncer/nodessyncer.go#L75

## How Handlers Are Executed on Enqueued Objects
Its important to understand that the passed in object is a pointer that is reused in subsequent handlers. When an object is enqueued, it will run through its controller's handlers. This pointer gets passed from one handler to the next unless a handler returns a non-nil value. If the handler returned a non-nil value then that pointer will be passed to subsequent handlers instead.

# Tips

## Modifying Passed in Objects
* You should not modify a passed in object pointer until you have reassigned it. This can be done with a DeepCopy of the original.

## Returns
* If you made an update to the Kubernetes object associated with the passed in object you should not return nil.
* If you updated the object in Kubernetes the returned object should contain those updates.
* The returned object should NOT contain any updates that were not successfully committed to Kubernetes.

## Errors
If a handler returns an error then the object will be re-enqueued. The subsequent handlers will still be executed on the object in addition to being re-enqueued. The re-enqueue may not happen immediately; there is a rate limiter which will extend the amount of time that must elapse before the object is re-enqueued. The more errors encountered in a row, the longer it will take for the object to re-enqueue. The one exception to this is if the error is of type `ErrIgnore`. Errors that are of type `ErrIgnore` will not be re-enqueued. If the error is a wrapped error then only one error needs to be of type `ErrIgnore` for the parent error to be treated as being of type `ErrIgnore`. The error will be printed in error level logs unless its message indicates that it is a conflict error. Conflict errors are very common, they indicate that the resourceVersion has been incremented and the one attached to the object you're passing to a client is out of date. These errors will cause the object to be re-enqueued, but they will not be logged.

* Return an error if something went wrong and the handler needs to run again.
* Do not use the `ErrIgnore` type unless you want your error to not cause a re-enqueue.

## Structure

* When writing a handler ask yourself "Can my handler exit at any return, be re-enqueued, and produce the same result as it would if it successfully executed the first time?"

An example of logic that would answer "no" to the question above:

```
syncHandler(key, obj) {
    if obj has the annotation "createdcluster"{
        return nil, nil // exit 1
    }

    err := third-party-service.createClusterInCloud(obj.name)
    if err != nil {
        return nil, err // exit 2
    }

    obj = obj.DeepCopy()
    write "true" to "createdcluster" key in obj annotations
    obj, err := objectClient.Update(obj)
    if err != nil {
        return nil, err // exit 3
    }

    return obj, nil //exit 4
}
```
Summary of pseudocode above:
This handler wants to take the object and create a corresponding cluster for the object in a third party cloud provider. It is using an annotation to track whether this has occurred.

Problem with logic in pseudocode:
If this handler encountered an error when updating the object with the client it would return on exit 3. Once the handler was executed again it would see that the annotation was not written and would consequently execute the third-party-service's `createClusterInCloud` function. This would either lead to the handler repeatedly erroring due to naming conflicts, or if the name had a unique identifier it would create a second cluster.

Alternative:
To fix this issue the handler could contain logic for first checking with the third party service if the cluster already exists. The annotation still serves a purpose- if it has been written an API request is saved.

```
syncHandler(key, obj) {
    if obj has the annotation "createdcluster"{
        return nil, nil // exit 1
    }

    err := third-party-service.getClusterInCloud(obj.name)
    if err != nil {
        if !isNotFoundError(err) {
            return nil, err // exit 2
        }

        err := third-party-service.createClusterInCloud(obj.name)
        if err != nil {
            return nil, err // exit 3
        }
    }

    obj = obj.DeepCopy()
    write "true" to "createdcluster" key in obj annotations
    obj, err := objectClient.Update(obj)
    if err != nil {
        return nil, err // exit 4
    }

    return obj, nil //exit 5
}
```
