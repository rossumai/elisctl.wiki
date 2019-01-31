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

### Queues

Probably ADVANCED

#### List
Shows IDs of queues, to which the user is associated
```shell
elisctl user ID queues
1, 2
```

#### Add
Associates a user with queues specified by queue IDs.
Those already associated with the user stay in place.
```shell
elisctl user ID queues add [ID ...]
1, 2
```

* `--workspace_id, -w`: add all queues from a workspace
* `--all`: add all queues from organization the user is part of

#### Remove
Removes a user from queues specified by queue IDs
```shell
elisctl user ID queues remove [ID ...]
1, 2
```

* `--workspace_id, -w`: remove all queues from a workspace
* `--all`: remove all queues from organization the user is part of

#### Set
Associates a user to queues specified by queue IDs.
Those already associated with the user are **replaced**.
```shell
elisctl user ID queues set [ID ...]
1, 2
```

* `--workspace_id, -w`: set all queues from a workspace
* `--all`: set all queues from organization the user is part of (equal to `add --all`)