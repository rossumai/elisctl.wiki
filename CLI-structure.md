## User

### Create

BASIC: Will create a user in the organization of admin.
No associated queue (? might associate with the only queue in organization.)
Placed in `annotator` permission group.
```shell
elisctl user create USERNAME PASSWORD
```

ADVANCED:
* `--queue_id, -q`: queue IDs to associate the user with (multiple ids allowed)
* `--group, -g`: permission group (one of `admin`, `annotator`, `viewer`, multiple groups allowed)
* `--locale, -l`: localization of Verification interface (one of `en` (default), `cs`)
* `--organization_id, -o`: useful only for superadmin (no need to advertise)

## Queue

### Create

BASIC: Will create a queue in a workspace.
? If there is only one workspace, then workspace is optional.
```shell
elisctl queue create
```

ADVANCED:
* `--worksapce_id, -w`: workspace ID in which the queue should be created
* `--user_id, -u`: user ID, which should be associated with this queue (multiple ids allowed).
? Can be a sentinel `all` to include all users of organization.

### List

BASIC: Shows table of queues in organization.
```shell
elisctl queue list

| id | name              | workspace | users
|----|-------------------|-----------|-------
| 1  | Received invoices | 1         | 1, 2
| 2  | Test              | 1         | 
```

ADVANCED:
* `--group-by`: e.g. `workspace`
* `filter`: e.g. `--workspace_id`, `--user_id`
* ...

### Delete

BASIC: Deletes whole queue with all annotations.

```shell
elisctl queue ID delete --yes
```

### Change

Probably ADVANCED

```shell
elisctl queue ID change
```

ADVANCED:
* `--worksapce_id, -w`: move the queue to a workspace ID
* `--user_id, -u`: user ID, which should be associated with this queue (multiple ids allowed). Original queues not preserved.
? Can be a sentinel `all` to include all users of organization.
### List

BASIC: Shows table of users in organization. Does not show inactive (deleted) users.
```shell
elisctl user list

| id | username          | groups    | queues
|----|-------------------|-----------|-------
| 1  | some@example.com  | annotator | 1, 2
| 2  | other@example.com | admin     | 
```

ADVANCED:
* `--group-by`: e.g. `workspace`, `queue`
* `filter`: e.g. `--workspace_id`, `--queue_id`, `--group`
* `--show-inactive`: shows users that were deleted using `delete` command
* ...

### Delete

BASIC: Toggles flag `is_active` to `false`,
i.e. the user cannot access ELIS anymore but is preserved in DB.

```shell
elisctl user ID delete --yes
```

### Change

Probably ADVANCED

```shell
elisctl user ID change
```

* `--queue_id, -q`: queue IDs to associate the user with (multiple ids allowed). Original queues not preserved.
* `--group, -g`: permission group (one of `admin`, `annotator`, `viewer`, multiple groups allowed). Original groups not preserved.
* `--locale, -l`: localization of Verification interface (one of `en` (default), `cs`)

