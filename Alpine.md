[README.md](README.md)

# Alpine, ash, apk

## Alpine

### services

Alpine uses `rc-service` to manage services. However, the "slim" versions of 
Alpine do not include `rc-service` or even an init system 
(which rc-service requires).

The Docker way of doing things splits services onto separate containers with 
Docker ensuring that those containers are running.

## ash

* supposedly you can run a command from history via `!42` (or whatever the 
* number is).  The `fc` command (program?) was also mentioned. 


## apk

### Searching for packages

`apk search PACKAGE_NAME`

If you get an error such as:
> WARNING: opening from cache 
> https://dl-cdn.alpinelinux.org/alpine/v3.24/main/x86_64/APKINDEX.tar.gz: 
> No such file or directory`
 
Run the command with the `--no-cache` option.  i.e.

`apk search --no-cache PACKAGE_NAME`



### Adding packages

* It's not `apk install` it's `apk add` PACKAGE_NAME
* Packages to build `uwsgi`:
  * python3
  * py3-pip
  * gcc - C compiler
  * musl-dev - Implementation of the C standard library
  * python3-dev
  * linux-headers
  * pcre-dev


Frequently? installed package:

* `postgresql18-dev` (contains pg_config executable used by psycopg2-binary)
* `util-linux` (pulls in `whereis` and some other stuff)