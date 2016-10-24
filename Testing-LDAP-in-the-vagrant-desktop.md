## Testing LDAP in the vagrant on your desktop
## (note: do not do this on staging as it does not have ssl to protect your login, the desktop version does not leave your desktop)

* login as admin
* enable the ldap users module
* logout of admin
* login as your netid ( this will put your netid user in the users list but not a role)
* logout
* login as admin and put your user in the role you want to test
* logout
* login as your netid
* ( to return to using the test users, you need to disable the ldap user module)
