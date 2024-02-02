# COMET_VolcDB

## requirements

## hosting

This site is currently hosted on JASMIN's un-managed cloud and access to the system is via ssh.

## Encrypted files
 
`.env` is encrypted for security reasons. To unencypt this  please use the [cemac gpg key](https://github.com/cemac/cemac_generic/wiki/Sensitive-information) with [git-crypt](https://github.com/AGWA/git-crypt)

and example .env file is here: 
```
APP_SETTINGS=config.DevelopmentConfig
SECRET_KEY=secretkey
ADMIN_PWD=psswd
mailusername=example@mail.com
mailpassword=password
```

# Databases

* volcano.db Volcano info, edit data base
* users.db (user database, gitcrypted)
* sitetext.db (static site text)

The databases need to be owned by commetapp so when a db is updated the permissions must be changed  `chown cometapp:cometapp <filename>`
