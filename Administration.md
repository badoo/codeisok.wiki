
### Who is administrator?
Availability of this interface depends on config settings and authorisation method you've chosen.

1) For AUTH_METHOD_CROWD and AUTH_METHOD_JIRA authorisation methods administration interface will be enabled for users in group 'gitosis-admin' by default. Name of the group may be changed in .include/Acl.php file:
```
uyga@greybox ~/dev/codeisok (master) $ grep 'const GITOSIS_ADMIN_GROUP' .include/Acl.php
    const GITOSIS_ADMIN_GROUP = 'gitosis-admin';
uyga@greybox ~/dev/codeisok (master) $
```
In few words: those who have 'gitosis-admin' group in JIRA are admins.

2) For AUTH_METHOD_CONFIG authorisation method administration interface will be enabled when configured user has *'admin' => true* option value set in `\GitPHP_Config::CONFIG_AUTH_USER` constant in .config/gitphp.conf.php file.

3) AUTH_METHOD_REDMINE authorisation method doesn't intend to have administration interface enabled yet. But all contributions are welcomed.

### How to find administration interface? 
Users who have permissions to administer codeisok will have 'Admin' link in top menu next to username and Logout link.
![admin interface](https://raw.githubusercontent.com/wiki/badoo/codeisok/administration_interface.png)

### What can an administrator do?
There are 3 things to configure trough administration interface: Users, Repositories and Access. In this sections administrators can add, edit and delete all corresponding objects in the system.
![admin menu](https://raw.githubusercontent.com/wiki/badoo/codeisok/administration_menu.png)


# Users management

### Create a user
To be able to clone a repository and work with it administrator has to create a user and give them appropriate permissions.
![create user](https://raw.githubusercontent.com/wiki/badoo/codeisok/administration_create_user.png)

Fields to be filled:
1) Username - the name of user. Name doesn't need to be ssh compliant as for clone/pull/push/etc universal 'git' user will be used.
2) Email - email of the user.
3) Public ssh key - codeisok authorises users with their [ssh public](https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key) keys. Refer to user manual if you don't know what ssh keys are.
4) Access mode - option to identify what is permitted for user. Modes are:
   * Normal. When this mode is enabled for user permissions are based on "Access" settings in the interface. By default nothing is permitted and admin should manage access on user<->repository basis.
   * Everywhere. Users who have this option set will have read/write access to all repositories in the system. Except repos with `Restricted access = Yes` setting.
   * Everywhere-ro. The same as above but read-only access only.

### Edit/Delete an existing user
To edit or delete an user in the system, you need to find that user in the list and choose appropriate action in "Actions" table column.
![edit or delete user](https://raw.githubusercontent.com/wiki/badoo/codeisok/administration_edit_delete_user.png)


# Repositories management

### Create a repository
There are two ways to create a repository by default: by administrator or by users. If you'd like to disallow your users to create new repositories themselves, change in .config/gitphp.conf.php constant value into 'false':
```
uyga@greybox ~/dev/codeisok (master) $ git grep ALLOW_USER_CREATE_REPOS .config/gitphp.conf.php
.config/gitphp.conf.php:    \GitPHP_Config::ALLOW_USER_CREATE_REPOS => true,
uyga@greybox ~/dev/codeisok (master) $
```

To create a repository one needs to fill appropriate fields and save changes.
![create repo](https://raw.githubusercontent.com/wiki/badoo/codeisok/administration_create_repo.png)

Fields to be filled:
1) Project - project name. You new repository will get <project>.git name.
2) Description - any text describing the repo. Text will be displayed in repos list for everyone.
3) Category - repositories list supports grouping. Repos in one category will be grouped to one block in the list.
4) Notify email - all changes made with repository as well as code reviews will be sent to this email address.
5) Restricted access - option to set access mode for new repository. Values are:
   * No. Permissions are based on "Normal" user mode and user<->repository access basis. Users with "Everywhere/Everywhere-ro" access mode will automatically have access to such repositories.
   * Yes. Access is based on "Access" configuration settings based on user<->repository relations. Users with "Everywhere/Everywhere-ro" access mode will NOT have access to such repositories.
6) Owner(s) - who is owner of the repo. By default owner is set as a current logged user.
7) Display - should the tool display this repository in the list for everyone or not. Values are:
   * Yes. Repository will be displayed in the list and accessible trough web-interface.
   * No. Repository will be hidden in the web-interface.

### Edit an existing repository
To edit an repository, you need to find that repository in the list and choose appropriate action in "Actions" table column.
![edit repository](https://raw.githubusercontent.com/wiki/badoo/codeisok/administration_edit_repo.png)

# Access management

Access management in codeisok is based on simple things:
1) Rules apply to users with "Access mode = Normal" setting.
2) By default noone has access to repository. Unless repository has "Restricted access = No" setting enabled.
3) User can have read or write permission to repository. 

Access management can be displayed in 2 modes:
1) By user. It this more the list is a users list with options available to set. Administrator can choose repository (multiple selection is supported) and grant or restrict access to that repo.
![access by user](https://raw.githubusercontent.com/wiki/badoo/codeisok/administration_access_by_user.png)

2) By repository. In this mode the list is a repositories list with options to set. Administrator can choose user (multiple selection is supported) and grant or restrict access to that user.
![access by repo](https://raw.githubusercontent.com/wiki/badoo/codeisok/administration_access_by_repo.png)