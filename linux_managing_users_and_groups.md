[README.md](README.md)

# Linux Users and Groups

This is based around working w/ Ubuntu derivatives, where necessary I'll 
specify which distro the example applies to.

## Create a User

`sudo adduser USERNAME`

## Adding a supplmental group (i.e. sudo group) to user

| Option | Description        |
|--------|--------------------|
| `a`    | append             |
| `G`    | supplemental group |

`sudo username -aG docker USERNAME`

`sudo usermod -aG sudo USERNAME`


## Check the user’s login shell and password status.

### Check User's shell

`getent passwd username`

* If the last field is something like /bin/bash or /bin/sh, login is allowed.
* If it is /usr/sbin/nologin or /bin/false, normal login is blocked.

### Check password/account status:

`sudo passwd -S username`

Common results:

| Code | Meaning      |
|------|--------------|
| P    | password set |
| L    | locked       |
| NP   | no password  |

## inspect account expiry:

`sudo chage -l username`

Most common signs a user cannot log in:

* shell is nologin or false
* password is locked
* account is expired