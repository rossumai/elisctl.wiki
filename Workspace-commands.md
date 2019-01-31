### Create

BASIC: Will create a workspace in an organization.
```shell
elisctl workspace create NAME
```

* `--organization_id, -o`: useful only for superadmin (no need to advertise)


### List

BASIC: Shows table of workspaces in organization.
```shell
elisctl workspace list

| id | name           | queues
|----|----------------|-------
| 1  | My company     | 1, 2
| 2  | A test company | 
```


### Delete

BASIC: Deletes whole workspace with all queues and annotations.

```shell
elisctl workspace ID delete --yes
```

### Change

Probably ADVANCED

```shell
elisctl workspace ID change
```

* `--name, -n`
