To go into CKAN mode so `paster` commands work, use these commands (or create a shell script):

```bash
$ export CKAN_INI=/etc/ckan/default/production.ini
$ cd /usr/lib/ckan/default/src/ckan
$ . /usr/lib/ckan/default/bin/activate
```