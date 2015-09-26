To remove all records from a CKAN database:
```bash
$ paster db clean
$ paster db init
```
Afterwards, you'll need to create a sysadmin user again:
```bash
$ paster sysadmin add <username>
```
Don't forget to update your API key after creating the new user