---

title: 'Authorization Service'
description: "Control which users and groups may access process instances, tasks, deployments and other engine data, and how permissions are checked."
weight: 240

menu:
  main:
    identifier: "user-guide-process-engine-authorization-service"
    parent: "user-guide-process-engine"

---

EximeeBPMS allows users to authorize access to the data it manages. This makes it possible to configure which user can access which process instances, tasks, etc...

Authorization has a performance cost and introduces some complexity. It should only be used if required.

# When is Authorization required?

Not every EximeeBPMS setup needs to enable authorization. In many scenarios, EximeeBPMS is embedded into an application and the application itself ensures that users can only access data they are authorized to access. Generally speaking, authorization is only required if untrusted parties interact with the process engine API directly. If you embed the process engine into a Java application, you usually do not need to enable authorization. The application can control how the API is accessed.

Situations in which authorization is required:

* EximeeBPMS Rest API is made accessible to users who should not have full access, even after authentication.
* EximeeBPMS Webapplication is made accessible to users who should not have full access, even after authentication.
* Other situations in which an untrusted user can directly construct the queries and commands executed on the process engine.

Situations in which authorization is *not* required

* An application completely controls the API methods invoked on the process engine.
* EximeeBPMS Webapplication is made accessible to users who can have full access after authentication.

**Example**

Assume that you have the following authorization requirement: *As a regular user, I can only see the tasks that are assigned to me.*

If the engine is embedded into a Java application, the application can easily ensure this by restricting the task query on the `assignee` property. The application can guarantee this since the EximeeBPMS API is not directly exposed to the user.

By contrast, if the EximeeBPMS Rest API is directly exposed over the network to a Javascript application, then a malicious user, once authenticated, can send a request to the server querying all tasks, even the ones that are not assigned to this user. In this case, authorization needs to be turned on to ensure the user only sees the tasks which he is authorized to see, regardless of the query parameters.

# Basic Principles

## Authorizations

An Authorization assigns a set of Permissions to an identity to interact with a given Resource.

**Examples**

* User 'jonny' is authorized to create new users
* Group 'marketing' is not authorized to delete the Group 'sales'
* Group 'marketing' is not allowed to use the tasklist application.

## Identities

EximeeBPMS distinguishes between two types of identities: users and groups. Authorizations can either range over all users (userId = ANY), an individual user or a group of users.


## Permissions

A Permission defines the way an identity is allowed to interact with a certain resource.

The basic permissions available in the engine are:

* None
* All
* Read
* Update
* Create
* Delete
* Access

Note that the permission **None** does not mean no permissions are granted. Instead, it represents "no action".
Additionally, the **All** permission will vanish from a user if a single permission is revoked.

For detailed list of available permissions please check [Permission by resource]({{< relref "#permissions-by-resource" >}}) section.

A single authorization object may assign multiple permissions to a single user and resource:

```java
authorization.addPermission(Permissions.READ);
authorization.addPermission(Permissions.UPDATE);
authorization.addPermission(Permissions.DELETE);
```

## Resources

Resources are the entities the user interacts with.

The following resources are available:

<table class="table matrix-table table-condensed table-hover table-bordered">
  <tr>
    <th>Resource Name</th>
    <th>Integer representation</th>
    <th>Resource Id</th>
  </tr>
  <tr>
    <td>Application (Cockpit, Tasklist, ...)</td>
    <td>0</td>
    <td>admin/cockpit/tasklist/*</td>
  </tr>
  <tr>
    <td>Authorization</td>
    <td>4</td>
    <td>Authorization Id</td>
  </tr>
  <tr>
    <td>Batch</td>
    <td>13</td>
    <td>Batch Id</td>
  </tr>
  <tr>
    <td>Decision Definition</td>
    <td>10</td>
    <td>Decision Definition Key</td>
  </tr>
  <tr>
    <td>Decision Requirements Definition</td>
    <td>14</td>
    <td>Decision Requirements Definition Key</td>
  </tr>
  <tr>
    <td>Deployment</td>
    <td>9</td>
    <td>Deployment Id</td>
  </tr>
  <tr>
    <td>Filter</td>
    <td>5</td>
    <td>Filter Id</td>
  </tr>
  <tr>
    <td>Group</td>
    <td>2</td>
    <td>Group Id</td>
  </tr>
  <tr>
    <td>Group Membership</td>
    <td>3</td>
    <td>Group Id</td>
  </tr>
  <tr>
    <td>Process Definition</td>
    <td>6</td>
    <td>Process Definition Key</td>
  </tr>
  <tr>
    <td>Process Instance</td>
    <td>8</td>
    <td>Process Instance Id</td>
  </tr>
  <tr>
    <td>Task</td>
    <td>7</td>
    <td>Task Id</td>
  </tr>
  <tr>
    <td>Historic Task</td>
    <td>19</td>
    <td>Historic Task Id</td>
  </tr>
  <tr>
    <td>Historic Process Instance</td>
    <td>20</td>
    <td>Historic Process Instance Id</td>
  </tr>
  <tr>
    <td>Tenant</td>
    <td>11</td>
    <td>Tenant Id</td>
  </tr>
  <tr>
    <td>Tenant Membership</td>
    <td>12</td>
    <td>Tenant Id</td>
  </tr>
  <tr>
    <td>User</td>
    <td>1</td>
    <td>User Id</td>
  </tr>
  <tr>
    <td>Report (deprecated, <a href="#unchecked-resources">not checked</a>)</td>
    <td>15</td>
    <td>Report Id</td>
  </tr>
  <tr>
    <td>Dashboard (deprecated, <a href="#unchecked-resources">not checked</a>)</td>
    <td>16</td>
    <td>Dashboard Id</td>
  </tr>
  <tr>
    <td>User Operation Log Category</td>
    <td>17</td>
    <td>User Operation Log Entry Category</td>
  </tr>
  <tr>
    <td>System</td>
    <td>21</td>
    <td>*<br>System resources do not support individual resource ids. You have to use them with a wildcard id (*).</td>
  </tr>
</table>

**Note:** The Resource Id should be '*' when you create new authorization with CREATE permissions only.

### Definitions: the key or `*`, never an id {#definition-key-only}

{{< note title="Enterprise Edition 1.4.5-ee and later" class="warning" >}}
The checks described in this section apply to Enterprise Edition 1.4.5-ee and later. Community Edition 1.4.0 still behaves as described under "Earlier versions" below.
{{< /note >}}

An authorization on a **process definition**, **decision definition** or **decision requirements definition** names the definition **key** or `*`. It applies to every version of the definition. A definition **id** (one version, for example `invoice:3:4711`) as the resource id grants nothing in every list and every command, with every [check mode](#check-revoke-authorizations); on a process definition, a **job definition** id grants nothing either. The engine does not tell a key from an id when an authorization is saved, so such an authorization is still accepted, but it never takes effect. `isUserAuthorized`, `/authorization/check` and `GET /authentication/me/permissions` answer from the stored authorizations, so an old authorization that names a definition id is still reported there although lists and commands no longer use it. Do not decide from these answers whether a user will see a definition.

Each resource type has its own resource id: a process instance authorization names a process instance, a task authorization a task, a process definition authorization a process definition key. The engine compares a resource id only with the id of its own resource type. For example, a process instance authorization whose resource id is a process definition key grants no process instance, and a process definition authorization whose resource id is the id of a process instance grants no process instance. To let a user read every instance of a definition, grant **Read Instance** on the process definition key; to restrict a user to some instances, grant **Read** on those process instances.

**Changed in 1.4.5-ee.** Earlier versions also matched a definition id, and a resource id with the column of another resource type, when listing definitions and instances with the default check mode (`authorizationCheckRevokes` `auto` without a revoke authorization, or `never`). The result differed from a single check of the same resource and from `authorizationCheckRevokes=always`. If you created authorizations through the REST API, the legacy Admin or a script with such ids, they stop granting access after the update; the authorizations stay in the database. With authorization enabled, the engine start logs one warning, `ENGINE-03180`, with the number of authorizations on a definition that name a definition id and up to 20 of them (authorization id, resource type, resource id). A resource id that is also the key of a definition of the same type is not reported, because it grants access by that key. This query lists them all (resource types 6, 10 and 14 are process, decision and decision requirements definitions). The two decision conditions need the decision tables, which exist only when DMN is enabled; without DMN, leave them out:

```sql
SELECT A.ID_, A.RESOURCE_TYPE_, A.RESOURCE_ID_, A.USER_ID_, A.GROUP_ID_
FROM ACT_RU_AUTHORIZATION A
WHERE (A.RESOURCE_TYPE_ = 6 AND (A.RESOURCE_ID_ IN (SELECT ID_ FROM ACT_RE_PROCDEF)
                                 OR A.RESOURCE_ID_ IN (SELECT ID_ FROM ACT_RU_JOBDEF))
                            AND A.RESOURCE_ID_ NOT IN (SELECT KEY_ FROM ACT_RE_PROCDEF))
   OR (A.RESOURCE_TYPE_ = 10 AND A.RESOURCE_ID_ IN (SELECT ID_ FROM ACT_RE_DECISION_DEF)
                             AND A.RESOURCE_ID_ NOT IN (SELECT KEY_ FROM ACT_RE_DECISION_DEF))
   OR (A.RESOURCE_TYPE_ = 14 AND A.RESOURCE_ID_ IN (SELECT ID_ FROM ACT_RE_DECISION_REQ_DEF)
                             AND A.RESOURCE_ID_ NOT IN (SELECT KEY_ FROM ACT_RE_DECISION_REQ_DEF))
ORDER BY A.ID_
```

Use the table prefix of your database if you configured one. For each row, either grant the definition **key** to the same user or group with the same permissions, which opens every version, or delete the authorization (in Admin, or with `DELETE /authorization/{id}`). The engine never rewrites such a row to the key, because that would open every version without your decision.

To find process instance authorizations whose resource id is a process definition key, which no longer grant anything either, replace the conditions with `A.RESOURCE_TYPE_ = 8 AND A.RESOURCE_ID_ IN (SELECT KEY_ FROM ACT_RE_PROCDEF)`.


#### Examples: before and after the update {#definition-key-only-examples}

The examples use the process `invoice` with the versions `invoice:1:100` and `invoice:2:200` (the process definition ids) and the running process instances `501` and `502`. The default check mode is the one used when `authorizationCheckRevokes` is `auto` without a revoke authorization, or `never`.

**A process definition authorization with a definition id.** User `john` holds the authorization Process Definition, permission **Read**, resource id `invoice:2:200`.

<table class="table matrix-table table-condensed table-hover table-bordered">
  <tr>
    <th>Operation</th>
    <th>Before the update</th>
    <th>After the update</th>
  </tr>
  <tr>
    <td>List of process definitions, default check mode</td>
    <td>Version 2 is listed.</td>
    <td>Nothing is listed.</td>
  </tr>
  <tr>
    <td>Reading that definition (single check)</td>
    <td>Denied.</td>
    <td>Denied.</td>
  </tr>
  <tr>
    <td>List of process definitions, <code>authorizationCheckRevokes=always</code></td>
    <td>Nothing is listed.</td>
    <td>Nothing is listed.</td>
  </tr>
</table>

To let `john` read the definition, grant **Read** on the key `invoice`, which opens every version.

**A process instance authorization with a definition key.** User `john` holds the authorization Process Instance, permission **Read**, resource id `invoice`.

<table class="table matrix-table table-condensed table-hover table-bordered">
  <tr>
    <th>Operation</th>
    <th>Before the update</th>
    <th>After the update</th>
  </tr>
  <tr>
    <td>List of process instances, default check mode</td>
    <td>Instances <code>501</code> and <code>502</code>, every instance of <code>invoice</code>.</td>
    <td>Nothing is listed.</td>
  </tr>
  <tr>
    <td>List of process instances, <code>authorizationCheckRevokes=always</code></td>
    <td>Nothing is listed.</td>
    <td>Nothing is listed.</td>
  </tr>
</table>

To let `john` read every instance of `invoice`, grant **Read Instance** on the process definition key `invoice`; to let him read only instance `501`, grant **Read** on the process instance `501`.

**A process definition authorization with an instance id.** User `mary` holds the authorization Process Definition, permission **Read Instance**, resource id `501`.

<table class="table matrix-table table-condensed table-hover table-bordered">
  <tr>
    <th>Operation</th>
    <th>Before the update</th>
    <th>After the update</th>
  </tr>
  <tr>
    <td>List of process instances, default check mode</td>
    <td>Instance <code>501</code> is listed.</td>
    <td>Nothing is listed.</td>
  </tr>
  <tr>
    <td>List of process instances, <code>authorizationCheckRevokes=always</code></td>
    <td>Nothing is listed.</td>
    <td>Nothing is listed.</td>
  </tr>
</table>

To let `mary` read instance `501`, grant **Read** on the process instance `501`.

Authorizations that name the right resource keep their effect: **Read Instance** on the key `invoice`, **Read** on the process instance `501`, and every authorization on `*`. The same pairing of resource id and resource type applies to tasks, variables and the history of process instances.

### Starting a process instance: Create Instance on the definition {#start-process-instance}

When the engine enforces the permission to create the instance at a process start, it checks only **Create Instance** on the process definition key or `*`. This is the check of every operation that starts one on a user's behalf: by key or id, at chosen activities, by submitting a start form, by a message, a signal or a conditional start event, and for each instance a synchronous restart creates.

The engine enforces it when authorization is enabled, a user is authenticated, authorization checks are on for the call (code in a delegate runs without them by default) and `CREATE_INSTANCE` is not in `disabledPermissions`.

A running process that starts an instance itself, for example by a call activity or a thrown signal, does so without this check. Only this check changed; the other checks of these operations are as before, for example which conditional start events an evaluation considers, or the further permissions of a restart of process instances. **Create** on the Process Instance resource is not checked when a user starts an instance: it is neither required nor able to stop that check.

To keep a user or group from starting a process, make sure the engine does not grant them **Create Instance** on its key: grants can come from the user, the user's groups or global authorizations, on the key or `*`, and a revoke only takes effect where no grant wins over it ([Authorization Precedence](#authorization-precedence), [revoke checks](#check-revoke-authorizations)). The procedure below shows how to verify it.

**Changed in the next 1.4 EE release.** Earlier versions also required **Create** on the Process Instance resource with the resource id `*`. A user who holds **Create Instance** on a process definition can now create its instances even without that permission, whether it was never granted or revoked; review who holds **Create Instance** before upgrading, since only the revoke case is logged. If you used a revoke of **Create** on Process Instance `*` to stop starts, its **Create** is no longer checked; with authorization enabled, the engine start logs one warning, `ENGINE-03191`, with the number of such revokes and up to 20 of them (authorization id, resource type, resource id). This query lists them all (resource type 8 is Process Instance, permission 8 is **Create**; a revoke stores the permissions it keeps, so a revoked permission is a cleared bit):

```sql
SELECT A.ID_, A.USER_ID_, A.GROUP_ID_, A.PERMS_
FROM ACT_RU_AUTHORIZATION A
WHERE A.TYPE_ = 2 AND A.RESOURCE_TYPE_ = 8 AND A.RESOURCE_ID_ = '*'
  AND BITAND(A.PERMS_, 8) <> 8
```

`BITAND(A.PERMS_, 8)` is the Oracle, DB2 and H2 form; on PostgreSQL, MySQL, MariaDB and SQL Server write `(A.PERMS_ & 8)`. Use the table prefix of your database if you configured one.

To stop starts that such a revoke used to stop:

1. Make sure the engine checks **Create Instance**: authorization must be enabled (`authorizationEnabled`) and checks must be on for the calls that start the process (code in a delegate runs without them by default), and if the configuration option `disabledPermissions` contains `CREATE_INSTANCE`, the engine does not check it, so no grant or revoke of it can stop a start (other checks, such as the tenant check, still apply) until you remove it from there.
2. For each listed revoke, take **Create Instance** on the process definitions its users must not start away from them: remove the grants that give it to them (their own, those of their groups or global ones, on the key or `*`), or add revokes of **Create Instance** that win over those grants according to [Authorization Precedence](#authorization-precedence) and the [revoke check](#check-revoke-authorizations) mode.
3. Check for each user concerned that the engine no longer grants it: call `AuthorizationService#isUserAuthorized` with the user id, the user's groups, **Create Instance**, the Process Definition resource and the process definition key, and expect `false`.
4. Check that the path the user normally takes (REST, a webapp or your own code) no longer lets the user start the process: a request that reaches the start fails for lack of **Create Instance**, and the Tasklist no longer offers the process. Do both steps 3 and 4, since `isUserAuthorized` checks the permission only, not whether that path enforces it.
5. Leave the listed revoke in place: its **Create** is no longer checked when a user starts an instance, but it can still revoke other permissions on process instances, such as **Read**, **Update** or **Delete** (a revoke of **All** keeps none), and with the revoke check mode `auto` its existence is one of the reasons revokes are checked for its user at all, so deleting it can change other permissions of that user.

Grants of **Create** on Process Instance can stay; a user's start does not check them.

### Resource types the engine does not check {#unchecked-resources}

**Report**, **Dashboard** and **Optimize** come from products EximeeBPMS does not ship. No operation of the engine checks a permission on them, so authorizations on them grant or deny nothing on these resource types; they are still stored, and `isUserAuthorized` and `GET /authentication/me/permissions` (when the type is requested) still report them. A revoke on them still counts like any revoke when the [revoke check](#check-revoke-authorizations) mode `auto` decides whether revokes are checked for its user, so deleting one can change that user's other permissions. They are deprecated and kept only so that existing authorizations and API calls naming them stay valid. Since the next 1.4 EE release, the administrator setups (the [`eximeebpms-admin` group](#the-eximeebpms-admin-group) and the [Administrator Authorization Plugin](#the-administrator-authorization-plugin)) no longer grant them, and `GET /authentication/me/permissions` leaves them out unless they are requested.

**Process Instance** and **Historic Process Instance** authorizations name a single instance or `*`. They are managed through the REST API (`POST /authorization/create`), the Java API or the legacy Admin, not through the Cockpit, whose authorization screens grant permissions on the process definition key instead (**Read Instance**, **Update Instance**, **Read History** and so on). Historic Process Instance authorizations take effect only with [historic instance permissions](#historic-instance-permissions) enabled.


## Authorization Type

There are three types of authorizations:

<table class="table matrix-table table-condensed table-hover table-bordered">
  <tr>
    <th>Authorization type</th>
    <th>Description</th>
    <th>Integer representation</th>
  </tr>
  <tr>
    <td>Global Authorization (<code>AUTH_TYPE_GLOBAL</code>)</td>
    <td>Ranges over all users and groups (<code>userId = ANY</code>) and are usually used for fixing the "base" permission for a resource.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>Grant Authorization (<code>AUTH_TYPE_GRANT</code>)</td>
    <td>Ranges over users and groups and grants a set of permissions. Grant authorizations are commonly used for adding permissions to a user or group that the global authorization revokes.</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Revoke Authorization (<code>AUTH_TYPE_REVOKE</code>)</td>
    <td>Ranges over users and groups and revokes a set of permissions. Revoke authorizations are commonly used for revoking permissions to a user or group that the global authorization grants.</td>
    <td>2</td>
  </tr>  
</table>

{{< note class="warning" title="Performance of REVOKE Authorizations" >}}
See the [Performance Considerations]({{< relref "#performance-considerations" >}}) section on this Page.
{{< /note >}}

## Authorization Precedence

Authorizations may range over all users, an individual user or a group of users, or they may apply to an individual resource instance or all instances of the same type (resourceId = ANY). The precedence is as follows:

* An authorization applying to an individual resource instance precedes over an authorization applying to all instances of the same resource type.
* An authorization for an individual user precedes over an authorization for a group.
* A Group authorization precedes over a GLOBAL authorization.
* A Group GRANT authorization precedes over a Group REVOKE authorization.
* A User GRANT authorization precedes over a User REVOKE authorization.

## When are Authorizations checked?

Authorizations are checked if

* the configuration option `authorizationEnabled` is set to `true` (default value is `false`).
* there is a currently authenticated user.

The last item means that even if authorization is enabled, authorization checks are only performed if a user is currently authenticated.
If no user is authenticated, then the engine does not perform any checks.

When using the EximeeBPMS Webapps, it is always ensured that a user is authenticated before the user can access any restricted resources.
When embedding the process engine into a custom application, the application needs to take care of authentication if it needs authorization checks to be performed.

{{< note class="info" title="Authentication vs. Authorization" >}}
Authentication and Authorization are two distinct concepts as explained [here](https://en.wikipedia.org/wiki/Authentication#Authorization).
{{< /note >}}

## Which permissions does the current user have?

{{< note title="Enterprise Edition 1.4.3-ee and later" class="warning" >}}
`GET /authentication/me`, `GET /authentication/me/permissions`, `IdentityService#getCurrentUser()` and `AuthorizationService#getCurrentUserPermissions(Resource...)` are available in Enterprise Edition 1.4.3-ee and later.
{{< /note >}}

A user interface that disables the operations a user is not allowed to run can ask the engine for the user's permissions instead of reading and evaluating authorizations itself. Two [REST API]({{< ref "/reference/rest/_index.md" >}}) operations answer for the currently authenticated user and need no permission beyond being authenticated:

* `GET /authentication/me` returns the user's id and profile (first name, last name, email), the groups and tenants the engine applies to the request, and the web applications the user may open. The user always sees their own profile, even without a `READ` permission on their `User` resource; the profile fields are empty when the identity provider holds no record of the user.
* `GET /authentication/me/permissions` returns the user's effective permissions per resource type and resource id. The query parameter `resourceType` (for example `PROCESS_DEFINITION,BATCH`) limits the answer to some resource types.

```json
{
  "authorizationEnabled": true,
  "admin": false,
  "disabledPermissions": [],
  "omittedResourceTypes": ["DASHBOARD", "HISTORIC_PROCESS_INSTANCE", "HISTORIC_TASK", "OPTIMIZE", "PROCESS_INSTANCE", "REPORT", "TASK"],
  "resources": {
    "BATCH": { "*": ["CREATE_BATCH_DELETE_RUNNING_PROCESS_INSTANCES"] },
    "PROCESS_DEFINITION": {
      "*": ["READ", "READ_INSTANCE"],
      "invoice": ["READ", "READ_INSTANCE", "UPDATE_INSTANCE", "DELETE_INSTANCE"],
      "loan": []
    }
  }
}
```

The permissions are evaluated from the user's own authorizations, those of the user's groups and the global authorizations, with the [precedence](#authorization-precedence) and the [revoke check mode](#check-revoke-authorizations) the engine applies to its own permission checks. A resource type is listed when such an authorization exists for it. Its rows are `*` and every other resource id named by such an authorization whose permissions differ from the row `*`, also when the row is empty because a revoke takes the permissions away, as for `loan` above. A permission passes the engine's check when

* `authorizationEnabled` is `false`, or
* `disabledPermissions` (configuration option `disabledPermissions`) contains it, or
* the row of the resource id contains it; a resource id without a row of its own uses the row `*`.

A check without a resource id, such as creating a user, group, tenant, authorization, filter, deployment, task or batch, uses the row `*`; the engine checks it only against authorizations on `*`, so the row of another resource id says nothing about it. For example, a revoke of `CREATE` on the user id `x` appears in the row `x`, but does not stop the user from creating the user `x`. Where the engine enforces the permission to create a process instance at a start, it checks only `CREATE_INSTANCE` on the process definition, on the row of its key; `CREATE` on `PROCESS_INSTANCE` is not checked when a user starts an instance ([Starting a process instance](#start-process-instance)). Creating a group or tenant membership is checked on the row of the group or tenant id.

On the `BATCH` resource type, a row contains a "Create Batch …" permission such as `CREATE_BATCH_MIGRATE_PROCESS_INSTANCES` when the user can create a batch of that type. The engine checks that permission and then `CREATE`, and the first of them that a grant or a revoke decides wins (see [Additional Batch Permissions](#additional-batch-permissions)). So `CREATE` lets the user create every type of batch except the types whose permission a revoke takes away; with revoke checks, a global authorization on `*` without the type's permission takes it away too. A disabled one of the two permissions is not checked. For the "Create Batch …" permissions the row is the answer also when `disabledPermissions` contains them. A new batch has no id, so every row of `BATCH` gives the answer of the row `*` for them. Some batches need further permissions on other resources, for example a migration batch on the process definitions.

A resource type that is not listed has no permission, unless `omittedResourceTypes` names it: those resource types were not evaluated, and the answer says nothing about them. Without `resourceType`, the answer leaves out `TASK`, `PROCESS_INSTANCE`, `HISTORIC_TASK` and `HISTORIC_PROCESS_INSTANCE`, whose authorizations can name every single task or process instance (the engine creates one for each candidate group of a task, for example), and the deprecated `REPORT`, `DASHBOARD` and `OPTIMIZE`, which the engine does not check ([Resource types the engine does not check](#unchecked-resources)); a client that needs them requests them with `resourceType`. `HISTORIC_TASK` and `HISTORIC_PROCESS_INSTANCE` are left out also when requested unless [historic instance permissions](#historic-instance-permissions) are enabled, since the engine does not check them otherwise. With authorization disabled, `omittedResourceTypes` is empty.

The answer covers authorizations only. An operation on data of a tenant the user is not a member of is refused by the engine's [tenant check]({{< ref "/user-guide/process-engine/multi-tenancy.md" >}}) whatever the permissions.

Resource ids are returned as stored, while the engine compares them with the database's collation. On a database that compares them case-insensitively (SQL Server with its default collation), ids that differ only in case get rows of their own, and such a row can differ from the engine's decision. There the engine treats such ids as one id in its other queries too, for example when it looks up the latest version of a process definition by key, so give authorizations only to ids as they are used.

The rows name the resource ids of the authorizations of the user, the user's groups and the global authorizations whose permissions differ from the row `*`, also ids of resources the user may not read, such as the key of a process definition or the id of another user. A row for a [definition id](#definition-key-only) is listed like any other stored resource id, but grants nothing.

`admin` tells whether the user is an administrator (`adminUsers` or `adminGroups`): the engine allows some operations, such as history cleanup, to administrators without a permission, but grants them no permission on resources.

An application embedding the engine gets the same answers from the Java API for the user set with `IdentityService#setAuthentication`: `IdentityService#getCurrentUser()` returns the user's own record (`null` without one) and `AuthorizationService#getCurrentUserPermissions(Resource...)` the permissions, of the given resource types or, without arguments, of all except those listed in `omittedResourceTypes`; with authorization disabled, both `resources` and `omittedResourceTypes` are empty. Both throw a `ProcessEngineException` when no user is authenticated.

The answer tells which permissions pass; which permissions an operation needs is described in the following sections. The engine still checks every operation, so a client must handle a rejected one.

# Permissions by Resource

This section explains which permissions are available on which resources.

## Read, Update, Create, Delete

The permissions **Read**, **Update**, **Create**, and **Delete** are available for most of the resources.
The following table gives an overview for which resources they are available:

<table class="table matrix-table table-condensed table-hover table-bordered">
<thead>
  <tr>
    <th></th>
    <th>Read</th>
    <th>Update</th>
    <th>Create</th>
    <th>Delete</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Authorization</th>
      <td>X</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Batch</th>
      <td>X</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Decision Definition</th>
      <td>X</td>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Decision Requirements Definition</th>
      <td>X</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Deployment</th>
      <td>X</td>
      <td></td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Filter</th>
      <td>X</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Group</th>
      <td>X</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Group Membership</th>
      <td></td>
      <td></td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Process Definition</th>
      <td>X</td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Process Instance</th>
      <td>X</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Task</th>
      <td>X</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Historic Task</th>
      <td>X</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Historic Process Instance</th>
      <td>X</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Tenant</th>
      <td>X</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>Tenant Membership</th>
      <td></td>
      <td></td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>User</th>
      <td>X</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th>User Operation Log Category</th>
      <td>X</td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
  </tbody>
</table>

Creating a batch requires **Create** (or the "Create Batch …" permission of its type) on the Batch Resource. The batch then changes only the items its creator may change with the same operation synchronously: when a batch job runs, the engine checks each item with the permissions of the user who created the batch, for example **Delete** on the **Process Instance Resource** of the item's process definition, or **Delete History** on the process definition for a batch that deletes historic process instances. An item the creator may not change is skipped, the batch still completes, and the skipped item is recorded with its reason ([Batch Item Authorization]({{< ref "/user-guide/process-engine/batch.md#batch-item-authorization" >}})).

For example, a user granted **Create** on the Batch Resource but without **Update** on the **Process Instance Resource** can create a batch that modifies process instances, but the batch changes none of them: every item is skipped and recorded. In earlier versions **Create** on the Batch Resource alone allowed the batch to change any item; see [Security Notice EXBPMS-23](/security/notices/#notice-exbpms-23) and the engine property `batchItemAuthorizationEnabled`.

The seed, execution and monitor jobs of a batch, and their job definitions, have no process definition: the batch protects them (since 1.4.5-ee, **Enterprise Edition only**; see [Security Notice EXBPMS-22](/security/notices/#notice-exbpms-22)). Deleting, retrying, executing, suspending or activating them, changing their priority or due date, and retrying, suspending, activating or re-prioritizing the jobs of their job definitions require **Update** on the Batch Resource (the batch id or `*`), as suspending the batch does. When suspending or activating jobs by a batch job definition, this replaces the previous global **Update** on Process Instance; that grant alone no longer suffices. This applies to retrying them asynchronously too: creating a batch that sets the retries of a batch's jobs also requires **Update** on that batch.

## Additional Task Permissions

In addition to **Update**, **Read**, and **Delete**, the following permissions are available on the Task Resource:

* Task Assign
* Task Work
* Update Variable

A user can perform different actions on a task, like assigning the task, claiming the task or completing the task.
If a user has **Update** permissions on a task (or **Update Task** permissions on the corresponding process definition), the user is authorized to perform _all_ these task actions.
If finer grained authorizations are required, the permissions **Task Work** and **Task Assign** can be used.
The intuition behind **Task Work** is that it only authorizes the user to _work_ on a task (i.e., claim and complete it) but not assign it to another user or in another way "distribute work" to colleagues.

If a user has **Update Variable** permission on a task (or **Update Task Variable** permission on the corresponding process definition) the user is authorized to perform set/remove task variable actions.

The table below shows a detailed overview on which permissions authorize a user to perform which task actions:

<table class="table matrix-table table-condensed table-hover table-bordered">
<thead>
  <tr>
    <th></th>
    <th>Task Work</th>
    <th>Task Assign</th>
    <th>Update Variable</th>
    <th>Update</th>
    </tr>
  </thead>
  <tbody>
     <tr>
      <th>Claim</th>
      <td>X</td>
      <td></td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Complete</th>
      <td>X</td>
      <td></td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Add Candidate User</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Delete Candidate User</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Set Assignee</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Set Owner</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Add Candidate Group</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Delete Candidate Group</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Save</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Set Priority</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Set Name</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Set Description</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Set Due Date</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Set Follow Up Date</th>
      <td></td>
      <td>X</td>
      <td></td>
      <td>X</td>
    </tr>
	<tr>
      <th>Set Local Variable</th>
      <td></td>
      <td></td>
      <td>X</td>
      <td>X</td>
    </tr>
	<tr>
      <th>Remove Local Variable</th>
      <td></td>
      <td></td>
      <td>X</td>
      <td>X</td>
    </tr>
  </tbody>
</table>

GRANT and REVOKE authorizations with **Task Work**, **Task Assign**, and **Update Variable** permissions precede over **Update** and **Update Task**.

### Default Task Permissions

When a user is related to a task as an assignee, a candidate user, a part of a candidate group, or an owner, these users
obtain the default permissions as either **Task Work** or **Update**, based on the process engine configuration property **defaultUserPermissionNameForTask**. 

If the "defaultUserPermissionNameForTask" configuration option is not set, then by default **Update** permission is granted.

The same applies to a user or group with an identity link of any other type, added with the TaskService or
[declared on the user task]({{< ref "/reference/bpmn20/tasks/user-task.md#identity-links" >}}). The type does not limit the permissions.

In each case the engine grants **Read** together with the default permission.

## Additional Process Definition Permissions

In Addition to **Update**, **Read** and **Delete**, the following permissions are available on the Process Definition Resource:

* Read Task
* Update Task
* Task Work
* Task Assign
* Create Instance
* Read Instance
* Update Instance
* Retry Job
* Suspend
* Suspend Instance
* Update Instance Variable
* Update Task Variable
* Migrate Instance
* Delete Instance
* Read History
* Delete History
* Update History

Where the engine enforces the permission to create a process instance at a start ([Starting a process instance](#start-process-instance) lists when), **Create Instance** is the only permission it checks for creating the instance. Instances started by the running process itself, such as by a call activity or a signal thrown in a process, are not checked ([Starting a process instance](#start-process-instance)).

GRANT and REVOKE authorizations with **Retry Job**, **Suspend**, **Suspend Instance**, **Update Instance Variable**, and **Update Task Variable** permissions precede over **Update**.
Keep in mind that user who is allowed to perform variable updates could trigger other changes in the process by updating a variable. For example, successful evaluation of conditional event related to this variable.

## Additional Process Instance Permissions

In addition to **Read**, **Update**, and **Delete**, the following permissions are available on the Process Instance Resource (**Create** is accepted as well, but is not checked when a user starts an instance, see [Starting a process instance](#start-process-instance)):

* Retry Job
* Suspend
* Update Variable

GRANT and REVOKE authorizations with **Retry Job**, **Suspend**, and **Update Variable** permissions precede over **Update**.
Keep in mind that user who is allowed to perform variable updates could trigger other changes in the process by updating a variable. For example, successful evaluation of conditional event related to this variable.

## Additional Decision Definition Permissions

In addition to **Update**, **Read**, and **Delete**, the following permissions are available on the Decision Definition Resource:

* Create Instance
* Read History
* Delete History

The **Create Instance** permission is required to evaluate decisions with the decision service.

## Additional Batch Permissions

In addition to **Create**, **Update**, **Read**, and **Delete**, the following permissions are available on the Batch Resource:

* Read History
* Delete History
* Create Batch Migrate Process Instances
* Create Batch Modify Process Instances
* Create Batch Restart Process Instances
* Create Batch Delete Running Process Instances
* Create Batch Delete Finished Process Instances
* Create Batch Delete Decision Instances
* Create Batch Set Job Retries
* Create Batch Set External Task Retries
* Create Batch Update Process Instances Suspend
* Create Batch Set Removal Time
* Create Batch Set Variables
* Create Batch Correlate Messages

GRANT and REVOKE authorizations with "Create Batch …" permissions precede over Create.
The engine checks both only on the resource id `*`, since a new batch has no id: an authorization with a "Create Batch …" permission or Create on the id of an existing batch has no effect on creating batches. For example, a REVOKE of "Create Batch Migrate Process Instances" on the batch id `x` does not stop a user with a GRANT of Create on `*` from creating a migration batch.

## Default Read Variable Permissions
When the `enforceSpecificVariablePermission` process engine configuration is enabled, in order to read variables, the user needs to be granted the following permissions:

In case of Tasks

* Read Variable (for process and standalone tasks)

In case of Historic Tasks

* Read Variable (only enforced when [Historic Instance Permissions](#historic-instance-permissions) are enabled)

In case of Process Definitions

* Read Instance Variable (for runtime process instance variables)
* Read History Variable (for historic variables)
* Read Task Variable (for runtime task variables)

## Application Permissions

The resource "Application" uniquely supports the **Access** permission.
The **Access** permission controls whether a user has access to a EximeeBPMS web application or not. Out of the box, it can be granted for the following applications (resource ids):

* `admin`
* `cockpit`
* `tasklist`
* `optimize`
* `*` (Any / All)

## User Operation Log Permissions

The resource "User Operation Log Category" controls whether a user can access user operation log entries from the specified categories.
Out of the box, it can be granted for the following categories (resource ids):

* `TaskWorker`
* `Admin`
* `Operator`
* `*` (Any / All)

## Historic Instance Permissions

The resources control whether a user can read the history related to a specific instance.

Compared to runtime permissions, historic permissions are not immediately removed when the related 
instance has been finished. The [Removal-Time-based History Cleanup Strategy] removes historic 
permissions at a later point.

You can enable the permissions with the help of a [process engine configuration flag][hist-inst-perm-config-flag]:

```xml
<property name="enableHistoricInstancePermissions">true</property>
```

The feature is disabled by default because of two reasons:

1. When enabled, the SQL queries are more complex because additional authorization checks are performed.
   More complex queries may degrade the performance.
2. When enabled and an Identity Link is added to a Task, the respective User or Group is authorized
   to read the associated history (e. g. for the Task, Variable, or Identity Link History).
   For Camunda versions <= 7.12, the history is not readable in this case.

### Historic Task Permissions

When permission is granted to a Historic Task, you can use the following queries to retrieve the 
entities related to the Historic Task:

* Historic Task Instance Query
* Historic Variable Instance Query
* Historic Detail Query
* Identity Link Log Query
* User Operation Log Query

### Historic Process Instance Permissions

When permission is granted to a Historic Process Instance, you can use the following queries to 
retrieve the entities related to the Historic Process Instance:

* Historic Process Instance Query
* Historic Activity Instance Query
* Historic Task Instance Query
* Historic Variable Instance Query
* Historic Detail Query
* Identity Link Log Query
* Historic Incident Query
* Job Log Query
* External Task Log Query
* User Operation Log Query

## System permissions

Permissions for the system resource are usually granted to operations engineers who supervise processes and applications and ensure they run smoothly from a technical perspective.
Typically, those people do not need full access to the system like an administrator does. They must be able to access and change system information, including system properties, metrics, database information, telemetry, and license key data. Administrators will not need to have system permissions because their role already grants them access to all features. See also the <a href="#Administrators">Administrators</a> section.

The following table gives an overview of the features that the system permissions grant access to.

<table class="table matrix-table table-condensed table-hover table-bordered">
<thead>
  <tr>
    <th></th>
    <th>Read</th>
    <th>Set</th>
    <th>Delete</th>
    </tr>
  </thead>
  <tbody>
     <tr>
      <th>Configure Telemetry (Deprecated)</th>
      <td></td>
      <td>X</td>
      <td></td>
    </tr>
    <tr>
      <th>Get Telemetry Data</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Get Telemetry Status (Deprecated)</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Get Database Table Count</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Get Database Table Name</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Get Database Table Meta Data</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Get History Level</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Get Property</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Set Property</th>
      <td></td>
      <td>X</td>
      <td></td>
    </tr>
    <tr>
      <th>Delete Property</th>
      <td></td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Get License Key</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Set License Key</th>
      <td></td>
      <td>X</td>
      <td></td>
    </tr>
    <tr>
      <th>Delete License Key</th>
      <td></td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Register Process Application</th>
      <td></td>
      <td>X</td>
      <td></td>
    </tr>
    <tr>
      <th>Unregister Process Application</th>
      <td></td>
      <td>X</td>
      <td></td>
    </tr>
    <tr>
      <th>Get Process Application for Deployment</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Register Deployment</th>
      <td></td>
      <td>X</td>
      <td></td>
    </tr>
    <tr>
      <th>Unregister Deployment</th>
      <td></td>
      <td>X</td>
      <td></td>
    </tr>
    <tr>
      <th>Get Registered Deployment</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Delete Metrics</th>
      <td></td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Delete Task Metrics</th>
      <td></td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <th>Query Schema Log</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Query Script Violations</th>
      <td>X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th>Delete Script Violations</th>
      <td></td>
      <td></td>
      <td>X</td>
    </tr>
  </tbody>
</table>

# Administrators

A user is an administrator when the engine configuration lists the user or one of the user's groups as an administrator (`adminUsers`, `adminGroups`; engine initialization adds the group `eximeebpms-admin`). The administrator setups below make the user or group one and grant it **All** on `*` (the plugin only when authorization is enabled) for every built-in resource type except the deprecated **Report**, **Dashboard** and **Optimize** on which it has no authorization on `*` yet (an existing partial grant or revoke is left as it is) ([Resource types the engine does not check](#unchecked-resources)).

## The "eximeebpms-admin" Group

When downloading the EximeeBPMS distribution, the invoice example application creates a group with id `eximeebpms-admin` and grants it all authorizations on each built-in resource type except the deprecated Report, Dashboard and Optimize where it has no authorization on `*` yet.

In absense of the demo application, this task is performed by the [EximeeBPMS Admin Web Application]({{< ref "/webapps/admin/user-management.md#initial-user-setup" >}}). If the EximeeBPMS webapplication is started for the first time and no user exists in the database, it asks you to perform the "initial setup". In this process, the `eximeebpms-admin` group is created and granted all permissions on each built-in resource type except the deprecated Report, Dashboard and Optimize where it has no authorization on `*` yet.

{{< note title="LDAP" class="info" >}}
The group "eximeebpms-admin" is not created when using LDAP (since LDAP is only accessed in a read-only way). Also see the below section on the administrator authorization plugin.
{{< /note >}}

## The Administrator Authorization Plugin

The administrator authorization plugin is a process engine plugin with the following functionality: when the process engine is started, it grants administrative access to a configured group or user. Effectively this means that, when authorization is enabled, it grants all permissions to the configured group or user on each built-in resource type except the deprecated Report, Dashboard and Optimize where they have no authorization on `*` yet.

Usually this is used to bootstrap an LDAP installation: granting administrative access to an initial user who can then log in to Admin and configure additional authorizations using the UI.

The following is an example of how to configure the administrator authorization plugin in bpm-platform.xml / processes.xml:

```xml
<process-engine name="default">
  ...
  <plugins>
    <plugin>
      <class>org.eximeebpms.bpm.engine.impl.plugin.AdministratorAuthorizationPlugin</class>
      <properties>
        <property name="administratorUserName">admin</property>
      </properties>
    </plugin>
  </plugins>
</process-engine>
```

Whenever the process engine is started with authorization enabled, the plugin grants ALL permissions on `*` to the user or group on each built-in resource type except the deprecated Report, Dashboard and Optimize on which it has no authorization on `*` yet; an existing authorization of any kind there (also a partial grant or a revoke) is left as it is.

{{< note title="" class="info" >}}
  It is not necessary to configure all LDAP users and groups which should have administrator authorization. It is usually enough to configure a single user and use that user to log into the webapplication and create additional authorizations using the User Interface.
{{< /note >}}

Complete list of configuration properties:

<table class="table table-striped">
  <tr>
    <th>Property</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>administratorUserName</code></td>
    <td>The name of the administrator user. If this name is set to a non-null and non-empty value, the plugin will create user-level Administrator authorizations on all built-in resource types except the deprecated Report, Dashboard and Optimize, when authorization is enabled and the user has no authorization on <code>*</code> of that type yet.</td>
  </tr>
  <tr>
    <td><code>administratorGroupName</code></td>
    <td>The name of the administrator group. If this name is set to a non-null and non-empty value, the plugin will create group-level Administrator authorizations on all built-in resource types except the deprecated Report, Dashboard and Optimize, when authorization is enabled and the group has no authorization on <code>*</code> of that type yet.</td>
  </tr>
</table>

# Configuration Options

This section explains available process engine configuration options related to authorization.

## Enable Authorization Checks

Authorization checks can be globally enabled or disabled using the configuration option `authorizationEnabled`. The default setting for this configuration option is `false`.

## Enable Authorization Checks for User Code

The configuration option `authorizationEnabledForCustomCode` controls whether authorization checks are performed for commands executed by delegation code (i.e., a Java Delegate). The default setting for this configuration option is `false`.

## Check Revoke Authorizations

The configuration option `authorizationCheckRevokes` controls whether authorization checks take into account authorizations of type `Revoke`.

Available values are:

* `always`: Always enables check for revoke authorizations. This mode is equal to the &lt; 7.5 behavior. *NOTE:* Checking revoke authorizations is very expensive for resources with a high potential cardinality like tasks or process instances and can render authorized access to the process engine effectively unusable on most databases. You are therefore strongly discouraged from using this mode.

* `never`: Never checks for revoke authorizations. This mode has best performance and effectively disables the use of revoke authorizations. *Note*: It is strongly recommended to use this mode.

* `auto` (**default value**): This mode only checks for revoke authorizations if at least one revoke authorization currently exits for the current user or one of the groups the user is a member of. To achieve this it is checked once per command whether potentially applicable revoke authorizations exist. Based on the outcome, the authorization check then uses revoke or not. *NOTE:* Checking revoke authorizations is very expensive for resources with a high potential cardinality like tasks or process instances and can render authorized access to the process engine effectively unusable on most databases.

Also see the [Performance Considerations]({{< relref "#performance-considerations" >}}) section on this page.

# Java API example

An authorization is created between a user/group and a resource. It describes the user/group's permissions to access that resource. An authorization may express different permissions, such as the permission to **Read**, **Update**, and **Delete** the resource. (See Authorization for details).

To grant the permission to access a certain resource, an authorization object is created. For example, to give access to a certain filter:

```java
Authorization auth = authorizationService.createNewAuthorization(AUTH_TYPE_GRANT);

// The authorization object can be configured either for a user or a group:
auth.setUserId("john");
//  -OR-
auth.setGroupId("management");

//and a resource:
auth.setResource("filter");
auth.setResourceId("2313");
// a resource can also be a process definition
auth.setResource(Resources.PROCESS_INSTANCE);
// the process defintion key is the resource id
auth.setResourceId("invoice");

// finally the permissions to access that resource can be assigned:
auth.addPermission(Permissions.READ);
// more than one permission can be granted
auth.addPermission(Permissions.CREATE);

// and the authorization object is saved:
authorizationService.saveAuthorization(auth);
```

As a result, the given user or group will have permission to **Read** the referenced filter.

Another possible example would be to restrict the group of persons who are allowed to start a specific process:

```java
//one authorization is enough: Create Instance on the process definition
Authorization authProcessDefinition = authorizationService.createNewAuthorization(AUTH_TYPE_GRANT);

authProcessDefinition.setUserId("johnny");

authProcessDefinition.setResource(Resources.PROCESS_DEFINITION);
//the resource id for a process definition is the process definition key
authProcessDefinition.setResourceId("invoice");
// allow the user to create instances of this process definition
authProcessDefinition.addPermission(Permissions.CREATE_INSTANCE);

authorizationService.saveAuthorization(authProcessDefinition);
```
# EximeeBPMS Admin Webapp

The EximeeBPMS Admin Webapplication provides an out of the box [UI for configuring Authorizations]({{< ref "/webapps/admin/authorization-management.md" >}}).

# Performance Considerations

Authorizations are calculated by the database which is most efficient. Example: when performing a task query, the database query only returns the tasks for which the user has a READ authorization.

## Performance of Checking Grant Authorizations

When only Grant authorizations are used, the check is very efficient since the authorization table can be joined with the resource table (task table, process instance table,    etc...).

## Performance of Checking Revoke Authorizations

Revoke authorizations are expensive to check. The check needs to consider the precedence of authorizations. Example: a user level Grant is stronger than a group level Revoke. A sequence of nested SQL `CASE` statements and a subselect is used to account for the precedence. This has two downsides:

* The check scales linearly with the cardinality of the resource table (doubling the number of tasks makes the query twice as slow)
* The particular construct based on `CASE` statements performs extremely poorly on the following databases: PostgreSQL, DB2

On these databases, revoke authorizations are effectively unusable.

Also see the [Configuration Options](#check-revoke-authorizations) section on this page.

[hist-inst-perm-config-flag]: {{< ref "/reference/deployment-descriptors/tags/process-engine.md#enable-historic-instance-permissions" >}}
[Removal-Time-based History Cleanup Strategy]: {{< ref "/user-guide/process-engine/history/history-cleanup.md#removal-time-based-strategy" >}}
