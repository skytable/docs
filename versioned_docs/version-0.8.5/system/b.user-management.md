---
id: user-management
title: User management
---

Skytable's access control is very simple:

- there is only one `root` account
- there are zero or more standard users

## Types of users

### Root users

As noted earlier there can be only one `root` account and this is primarily for security concerns. We however do plan to support
creating multiple users (the implementation isn't hard but security is key).

#### Exclusive rights

Root users have exclusive rights to use plus everything that standard users have access to:

- `CREATE`
- `ALTER`
- `DROP`
- `SYSCTL CREATE`
- `SYSCTL DROP`

#### Resetting the root password

It is strongly recommended for you to keep the root password stored in a safe place because in order to reset it you will need to stop the database instance. Once you've terminated the database instance, use your chosen mode of configuration (CLI/env/configuration file) and set the appropriate root password option. Once you do this start the database server again and the root password will be updated.
If the change is successful, a warning is issued but you can safely ignore this.

### Standard users

You can have any number of standard users. Standard users can essentially manipulate data but can't modify the objects that store them.

#### Creating user accounts

To create an user account, run the following BlueQL query:

```sql
SYSCTL CREATE USER <username> WITH { password: 'password' }
```

Read more about [creating users here](/blueql/dcl#sysctl-create-user).

#### Updating and removing user accounts

To remove or update an account, you can follow the [instructions on BlueQL's DCL guide here](/blueql/dcl).

#### Rights

Standard users can access the following query types:

- `SYSCTL REPORT STATUS`
- `INSERT`
- `SELECT`
- `UPDATE`
- `DELETE`
- `INSPECT`
