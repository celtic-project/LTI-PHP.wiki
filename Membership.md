## Membership service

The Membership service allows a tool provider to obtain a list of users enrolled in a context.  The response is returned as an array of `User` objects.  The context may be obtained by using its primary key, its context ID or via a resource link ID which is known to belong to that context:

```
$context = ToolProvider\Context::fromRecordId($context_pk);
```

```
$consumer = new ToolProvider\ToolConsumer($consumer_key, $db_connector);
$context = ToolProvider\Context::fromConsumer($consumer, $context_id);
```

```
$consumer = new ToolProvider\ToolConsumer($consumer_key, $db_connector);
$resource_link = ToolProvider\ResourceLink::fromConsumer($consumer, $resource_link_id);
$context = $resource_link->getContext();
```

The memberships for the context can then be obtained by a simple call to the `getMembership` method.

```
$users = $context->getMemberships();
```

Similarly, use the resource link instance to get a list of users with acces to the resource link:

```
$users = $resource_link->getMemberships();
```

Note that the `role` and `limit` options of this service are not yet supported.

## Memberships extension service

The above methods will use the Memberships extension service if the official Membership service was not
offered by the tool consumer.  This service also supports the option of returning group information.
For example, this request:

```
$users = $resource_link->getMemberships(true);
```

will populate the `groupSets` and `groups` properties of the `resource_link` object (as well as any `context` object associated with the resource link).  A group set is a collection of groups into which users have been assigned.  Usually each user is restricted to being a member of only a single group in the collection, but this is a tool consumer specific issue.
