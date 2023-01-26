# Contents

- [Overview](#overview)
- [Goal of this Document](#goal-of-this-document)
- [Basic Overhead Information](#basic-overhead-information)
  - [The Different Rancher Contexts](#the-different-rancher-contexts)
  - [How/When Objects are Enqueued](#howwhen-objects-are-enqueued)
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
There are three contexts often referred to: user, management, and scaled. These contexts, when talking about a controller's handlers, refer to either where they run or which cluster's object's they react to.

Management means the handler watches objects in the "local" cluster and will only run on one rancher pod, the leader. Management handlers are the most commonly written in rancher; this is because most handlers do not benefit from running on each node.

Scaled means the handler watches objects in the "local" cluster and an instance of the handler will run on each rancher pod. Scaled handlers are the most infrequently written in rancher. These are usually for logic related to a node's infrastructure or memory since they relate to each node individually.

User means the handler watches objects in a given downstream cluster and one instance of this will run. A subset of these handlers are executed in the downstream cluster in the agent. The remainder of the handlers are executed in the "local" cluster. The handlers that run in a downstream cluster's agent can be found in the `pkg/controllers/managementagent/` path. This may be confusing since the path contains `management`. That is because it is the `user` context relative to rancher, but to the cluster it is running in it would be the management context. Most of the remaining user handlers that do NOT run in the agent can be found in the `pkg/controllers/managementuser` path.

## How/When Objects are Enqueued
The word `Enqueue` will reference when an object is added to its respective controllers queue. This means the object will be in line to have all of the controller's handlers executed with the object passed in along with its key.

Objects are enqueued when:
* Rancher starts- all objects are enqueued when rancher starts
* When a handler returns an error while acting on the object
* The object is created
* The object is updated
* the object is removed
* When the caches re-sync. This happens every 10 hours by default. This period can be changed or disabled by admins
* When a handler manually calls the controller's Enqueue function on the object

Returning errors is the most common way that a developer's logic will cause objects to enqueue.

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
