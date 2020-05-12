There several commands to control MCDR. These command can be both input in game chat or in console:

| Command | Short form | Function |
|---|---|---|
| !!MCDR |  | Show help message 
| !!MCDR status |  | show MCDR status
| !!MCDR reload | !!MCDR r | Show reload command help message
| !!MCDR reload plugin | !!MCDR r plg | Reload all **changed** plugins 
| !!MCDR reload config | !!MCDR r cfg | Reload config file
| !!MCDR reload permission | !!MCDR r perm | Reload permission file
| !!MCDR reload all | !!MCDR r all | Reload everything above
| !!MCDR permission | !!MCDR perm | Show permission command help message
| !!MCDR permission list \[\<level\>\] | !!MCDR perm list \[\<level\>\] | List all player's permission. Only list permission level \[\<level\>\] if \[\<level\>\] has set
| !!MCDR permission set \<player\> \<level\> | !!MCDR perm set \<player\> \<level\> | Set the permission level of \<player\> to \<level\>
| !!MCDR permission remove \<player\> | !!MCDR perm remove \<player\> | Remove \<player\> from the permission database
| !!MCDR permission setdefault \<level\> | !!MCDR perm setd \<level\> | Set the default permission level to \<level\>
| !!MCDR plugin list | !!MCDR plg list | List all plugins
| !!MCDR plugin load \<plugin\> | !!MCDR plg load \<plugin\> | Load / Reload a plugin named \<plugin\>
| !!MCDR plugin enable \<plugin\> | !!MCDR plg enable \<plugin\> | Enable a plugin named \<plugin\>
| !!MCDR plugin disable \<plugin\> | !!MCDR plg disable \<plugin\> | Disable a plugin named \<plugin\>
| !!MCDR plugin reloadall | !!MCDR plg ra | Load / Reload / Unloaded every plugins
| !!MCDR plugin checkupdate | !!MCDR plg cu | Check update from Github

Only player with `admin` permission level is allow to execute these command in game chat

And there is a `!!help` command to display registered help messages from plugins