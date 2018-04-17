# Administration interface

### Who is administrator?
Availability of this interface depends on config settings and authorisation method you've chosen.

1) For AUTH_METHOD_CROWD and AUTH_METHOD_JIRA authorisation methods enabled administration interface will be enabled for users in group 'gitosis-admin' by default. Name of the group may be changed in .include/Acl.php file:
```
uyga@greybox ~/dev/codeisok (master) $ grep 'const GITOSIS_ADMIN_GROUP' .include/Acl.php
    const GITOSIS_ADMIN_GROUP = 'gitosis-admin';
uyga@greybox ~/dev/codeisok (master) $
```
In few words: those who has 'gitosis-admin' group in JIRA are admins.

2) For AUTH_METHOD_CONFIG authorisation method administration interface will be enabled when configured user has 'admin' => true option value set in `\GitPHP_Config::CONFIG_AUTH_USER` constant in .config/gitphp.conf.php file.

3) AUTH_METHOD_REDMINE authorisation method doesn't intend to have administration interface enabled yet. But all contributions are welcomed.

### How to find administration interface? 