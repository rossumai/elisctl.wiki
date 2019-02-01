### Create

Will create a workspace in an organization.
```shell
elisctl workspace create NAME
231
```

* `--organization-id, -o`: useful only for superadmin (no need to advertise)


### List

Shows table of workspaces in organization.
```shell
elisctl workspace list

| id | name           | queues
|----|----------------|-------
| 1  | My company     | 1, 2
| 2  | A test company | 
```


### Delete

Deletes whole workspace with all queues and annotations.

```shell
elisctl workspace delete ID --yes
```

### Change

ADVANCED

```shell
elisctl workspace change ID
```

* `--name, -n`
