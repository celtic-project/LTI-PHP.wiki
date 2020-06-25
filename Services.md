The class library provides support for the following services:

* [[Outcomes|Outcomes service]] (Basic Outcomes service in LTI 1.1 and the unofficial Outcomes extension service and the Result and Score services included in the Assignment and Grade services specification)
* [[Tool Settings|Tool Settings service]] (including the unofficial Setting extension service)
* [[Memberships|Memberships service]]/Names and Role Provisioning services (including the unofficial Memberships extension service)
* [[Line Item|Line Item service]] from the Assignment and Grade services specification

In order to submit a service request, the related object is required.  For example, the Outcomes service requires the related resource link instance.  If the service requests are to be made during a user's session, then retaining the primary key of the resource link in a session variable is recommended.  This would then allow the resource link instance to be opened as follows:

```
$resource_link = LTI\ResourceLink::fromRecordId($_SESSION['resource_link_pk'], $db_connector);
```

Otherwise using the consumer key and resource link ID is likely to be the most convenient mechansim:

```
$consumer = new LTI\ToolConsumer($consumer_key, $db_connector);
$resource_link = LTI\ResourceLink::fromConsumer($consumer, $resource_link_id);
```
