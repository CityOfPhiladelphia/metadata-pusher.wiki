After installing CKAN, use the following commands with [ckanapi](https://github.com/ckan/ckanapi) and [jq](http://stedolan.github.io/jq/) to copy OpenDataPhilly's metadata.

To copy the organizations
```bash
$ ckanapi dump organizations --all -q -r https://opendataphilly.org \
   | jq --compact-output '{title: .title, name: .name}' \
   | ckanapi load organizations -c $CKAN_INI
```

To copy the groups/topics
```bash
$ ckanapi dump groups --all -q -r https://opendataphilly.org \
   | jq --compact-output '{title: .title, name: .name}' \
   | ckanapi load groups -c $CKAN_INI
```

To copy the datasets
```bash
$ ckanapi dump datasets --all -q -r https://opendataphilly.org \
   | jq --compact-output 'del(.owner_org,.resources[].revision_id,.organization.revision_id)' \
   | ckanapi load datasets -c $CKAN_INI
```