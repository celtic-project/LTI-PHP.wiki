## API hooks for Moodle

The following API hooks are supported for Moodle instances:

* Course Groups service
* Membership service (including group information)
  * Resource link level
  * Context level

The implementation of the Membership service is more equivalent to the unofficial Memberships service extension which includes support for
passing group membership data as well as enrolments.

The hooks should be registered as follows:

```
use ceLTIc\LTI\ApiHook\ApiHook;
use ceLTIc\LTI\Context;
use ceLTIc\LTI\ResourceLink;

Context::registerApiHook(ApiHook::$GROUPS_SERVICE_HOOK, 'moodle', 'ceLTIc\LTI\ApiHook\moodle\MoodleApiContext');
Context::registerApiHook(ApiHook::$MEMBERSHIPS_SERVICE_HOOK, 'moodle', 'ceLTIc\LTI\ApiHook\moodle\MoodleApiContext');
ResourceLink::registerApiHook(ApiHook::$MEMBERSHIPS_SERVICE_HOOK, 'moodle', 'ceLTIc\LTI\ApiHook\moodle\MoodleApiResourceLink');
```

###  Configuration options

The following configuration options are supported:

| Name  | Required?  | Description  | Example  |
| ---   | ---        | ---          | ---      |
| moodle.url | Yes   | The base URL for the Moodle server  | https://myinst.edu/moodle  |
| moodle.token | Yes   | The web service access token authorising API requests  | 53963338ec4b160c1e774060a723c0f3  |
| moodle.grouping_prefix  | No  | A prefix which a grouping name must match before it is considered to be included in the results  | Group  |
| moodle.per_page  | No  | Maximum number of records to be requested per message.  The default is 50; use a value of 0 to remove the limit. | 100  |

These configuration options should be saved in the settings area of the platform record; for example:

```
$platform->setSetting('moodle.per_page', '75');
```

The options must be specified for each Moodle instance defined within the tool at least the base URL
and access token will be different for each.

### Prerequisites

The API hook uses the [Moodle web services](https://docs.moodle.org/en/Using_web_services) which are documented on the Moodle site and within Moodle on the page at `Site administration / Plugins / Web services`.  The Moodle instance must be configured to authorise the access from the tool.  This involves the following steps:

1. Enable web services (see ` Site administration / Advanced features`)
1. Enable the REST protocol (see ` Site administration / Plugins / Web services / Manage protocols`)
1. Create a user (e.g. named `My LTI Tool Service`) (see ` Site administration | Users | Accounts`)
1. Create a role (e.g. named `My LTI Tool` and assign it to the user (see below) (see ` Site administration | Users | Permissions | Define roles`)
1. Add an external service (e.g. named `My LTI Tool web service` with a short name of `myltitool`) (see ` Site administration | Plugins | Web services`)
   * add functions to the service (see below)
   * add the `My LTI Tool` user as an authorised user of the service
1. Create an access token for the `My LTI Tool` user (an IP restriction can also be added here if desired) (see `Site administration | Plugins | Web services | Manage tokens`)

The role assigned to the `My LTI Tool` user must have the following capabilities:

* `moodle/course:enrolreview`
* `moodle/course:managegroups`
* `moodle/course:useremail`
* `moodle/course:view`
* `moodle/role:review`
* `moodle/user:viewalldetails`
* `moodle/user:viewdetails`
* `moodle/user:viewhiddendetails`
* `webservice/rest:use`
* `moodle/site:accessallgroups`
* `moodle/site:viewfullnames`

This will mean that the access token generated can access all courses in the Moodle instance.  If it is preferred to limit this, then do **not** assign the `moodle/course:view` capability to the `My LTI Tool` user, but enrol them in each course for which you wish to give tool access.

The `My LTI Tool` external service must have the `Enabled` and `Authorised users only` boxes checked and have the
following functions added:

* core_enrol_get_enrolled_users
* core_group_get_course_groupings
* core_group_get_course_groups
* core_group_get_groupings

### Limitations

The current implementation has the following limitations:

1. The roles returned for each user do not include any administrator roles which may apply to the user and would be included in an LTI message.
1. The value of the `lis_result_sourcedid` parameter is not included.
1. Only groupings in which users only belong to one of its constituent groups are recognised.
