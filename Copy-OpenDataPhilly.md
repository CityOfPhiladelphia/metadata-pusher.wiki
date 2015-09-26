After installing CKAN, use the following commands from the CKAN machine with [ckanapi](https://github.com/ckan/ckanapi) and [jq](http://stedolan.github.io/jq/) to copy OpenDataPhilly's metadata.

To copy the organizations
```bash
$ ckanapi dump organizations --all -q -r https://opendataphilly.org \
   | jq --compact-output '{name, title, description}' \
   | ckanapi load organizations -c $CKAN_INI
```

To copy the groups/topics
```bash
$ ckanapi dump groups --all -q -r https://opendataphilly.org \
   | jq --compact-output '{name, title, description}' \
   | ckanapi load groups -c $CKAN_INI
```

To copy the datasets
```bash
$ ckanapi dump datasets --all -q -r https://opendataphilly.org \
   | jq --compact-output '{name, title, notes, license_id, license_title, maintainer, maintainer_email, owner_org: .organization.name, extras, groups: [.groups[] | {name}], resources: [.resources[] | {url, name, format, description}]}' \
   | ckanapi load datasets -c $CKAN_INI
```
Note: It may be too memory intensive to extract, transform, and load all the datasets at once. Alternatively, you can fetch, transform them, and save them to a file via `> datasets.json` instead of the last line. Following that, you can load the file via `ckanapi load datasets -I datasets.json -c $CKAN_INI`