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

### Change

Probably ADVANCED

```shell
elisctl user ID change
```

* `--queue_id, -q`: queue IDs to associate the user with (multiple ids allowed). Original queues not preserved.
* `--group, -g`: permission group (one of `admin`, `annotator`, `viewer`, multiple groups allowed). Original groups not preserved.
* `--locale, -l`: localization of Verification interface (one of `en` (default), `cs`)
* `--username, -u`
* `--password, -p` (we should check if this actually works over API)

### Reset password

```shell
elisctl user ID reset-password
```

It's not possible over API at the moment. Must be implemented.