In order to operate correctly, the management agent requires an account with permission to manage the objects, which has an associated service account that has access to the appropriate API scopes. 

Note that granting the scopes to the service account is not enough. The user object must either have admin rights, or have delegated permissions to the required object.

_Note that the required scopes have changed between **V1** and **V2** depending on what functionality of the Connector you're using. You could need to review the scopes when upgrading the agent to avoid permission errors._

E.g. the following errors indicate that the scopes for the User Schema needs to be reviewed:
> "Permission to read the user custom schema was denied"

> "Permission related TokenResponseException while reading the user custom schema"

Versions of the MA prior to build 1.1.6663 require all scopes to be granted to the service account
```
https://www.googleapis.com/auth/admin.directory.domain.readonly
http://www.google.com/m8/feeds/contacts/
https://www.googleapis.com/auth/admin.directory.user
https://www.googleapis.com/auth/admin.directory.group
https://www.googleapis.com/auth/admin.directory.group.member
https://www.googleapis.com/auth/admin.directory.userschema.readonly
https://www.googleapis.com/auth/apps.groups.settings
https://www.googleapis.com/auth/admin.directory.resource.calendar
https://www.googleapis.com/auth/calendar
https://www.googleapis.com/auth/gmail.settings.basic
https://www.googleapis.com/auth/gmail.settings.sharing
```

Versions after 1.1.6663 only require permissions for the object types you want to manage. The minimum scopes required for each object type are shown below. 

## user
```
https://www.googleapis.com/auth/admin.directory.user
https://www.googleapis.com/auth/admin.directory.userschema.readonly
```

If delegates or send-as addresses are required, then the following scopes are also required (Requires v2 management agent or later)
```
https://www.googleapis.com/auth/gmail.settings.basic
https://www.googleapis.com/auth/gmail.settings.sharing
```

## group
```
https://www.googleapis.com/auth/admin.directory.group
https://www.googleapis.com/auth/admin.directory.group.member
https://www.googleapis.com/auth/apps.groups.settings
https://www.googleapis.com/auth/admin.directory.domain.readonly
```

## contact
```
http://www.google.com/m8/feeds/contacts/
```

## calendar
```
https://www.googleapis.com/auth/calendar
https://www.googleapis.com/auth/admin.directory.resource.calendar
```

## building
```
https://www.googleapis.com/auth/admin.directory.resource.calendar
```

## feature 
```
https://www.googleapis.com/auth/admin.directory.resource.calendar
```

## domain
```
https://www.googleapis.com/auth/admin.directory.domain.readonly
```

## classroom (Requires v2 management agent or later)
```
https://www.googleapis.com/auth/classroom.courses
https://www.googleapis.com/auth/classroom.rosters
```