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