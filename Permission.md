There is a simple built-in permission system in MCDR for plugin maker to use

There are 4 different level of permission:

| Name | Value | Description |
|---|---|---|
| admin | 3 | A group with the highest power to control the MCDR
| helper | 2 | A group of admin's helper
| user | 1 | A group that normal player will be in
| guest | 0 | A group for guest

The permission level of console input is always the highest level `admin`

### Permission File

Permission file `permission.yml` is the config and storage file for the system

- `default_level`: The default permission level a new player will get. Default: `user`
- `admin`: A list of names of players who has the permission level `admin`
- `helper`: A list of names of players who has the permission level `helper`
- `user`: A list of names of players who has the permission level `user`
- `guest`: A list of names of players who has the permission level `guest`

Player name list of permission levels can be filled like this:

```
admin:
- Notch
helper:
- Steve
- Alex
user:
guest:
```
