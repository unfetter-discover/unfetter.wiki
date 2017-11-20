Unfetter has three user roles:
* Standard User
* Organization Leader
* Admin

***

### STIX Permissions by Role:

|    Role    | Add           | Edit  | Update | Delete
| ------------- |-------------| -----|-----|-----|
| Standard User | x | x | x | x|
| Organization Leader  | x | x | x | x|
| Admin  | x | x | x | x|

Note: No one can create STIX with a `created_by_ref` to an organization he/she does not belong to.

### Organization Management Dashboard

Organization Leader: Can view and approve/deny people whom ask to join a group he/she is an organization leader of

Admin: Can approve/deny anyone to any group

### Additional Admin Privileges

* Can join organizations with approval of the organization leader
* Can promote people to organization leader
* Can approve people to use Unfetter
* Can view Unfetter web analytics