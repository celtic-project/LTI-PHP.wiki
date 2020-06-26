The Memberships service allows a tool provider to obtain a list of users enrolled in a context.  The response is returned as an array of `UserResult` objects.  The context may be obtained by using its primary key, its context ID or via a resource link ID which is known to belong to that context:

```
$context = LTI\Context::fromRecordId($contextPk);
```

```
$platform = LTI\Platform::fromConsumerKey($consumerKey, $dataConnector);
$context = LTI\Context::fromConsumer($platform, $contextId);
```

```
$platform = LTI\Platform::fromConsumerKey($consumerKey, $dataConnector);
$resourceLink = LTI\ResourceLink::fromPlatform($platform, $resourceLinkId);
$context = $resourceLink->getContext();
```

The memberships for the context can then be obtained by a simple call to the `getMemberships` method.

```
$users = $context->getMemberships();
```

Similarly, use the resource link instance to get a list of users with acces to the resource link:

```
$users = $resourceLink->getMemberships();
```

Note that the `role` and `limit` options of this service are not yet supported.

## Memberships extension service

The above methods will use the Memberships extension service if the official Memberships service was not
offered by the platform.  This service also supports the option of returning group information.
For example, this request:

```
$users = $resourceLink->getMemberships(true);
```

will populate the `groupSets` and `groups` properties of the `ResourceLink` object (as well as any `Context` object associated with the resource link).  A group set is a collection of groups into which users have been assigned.  Usually each user is restricted to being a member of only a single group in the collection, but this is a platform specific issue.  The [][Api Hooks]] functionality included in this library also natively supports the obtaining of group information from Moodle and Canvas platforms via their APIs.  API hooks can be added for other platforms as needed.
