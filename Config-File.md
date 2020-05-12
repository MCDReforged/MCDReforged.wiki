# Config

The config file is `config.yml`

### language

Default: `en_us`

The language that MCDR will use

Language file `my_lang.yml` needs to be in `lang/` folder, and encoded in utf8

### working_directory

Default: `server`

The working directory of the server

Default value is `server`, which means the server will run in the `server/` folder

### start_command

Default: `java -Xms1G -Xmx2G -jar minecraft_server.jar nogui`

The start command, like `java -jar minecraft_server.jar` or `./start.sh`

### parser

Default: `vanilla_parser`

The specific parser for different type of server. Available options:

| Parser Name | Compatible server types |
|---|---|
| vanilla_parser | For Vanilla / Carpet / Fabric server |
| bukkit_parser | For Bukkit / Spigot server with Minecraft version below 1.14, and Paper server in all version |
| bukkit_parser_14 | For Bukkit / Spigot server with Minecraft version 1.14 and above |
| forge_parser | For Forge server |
| cat_server_parser | For [CatServer](https://github.com/Luohuayu/CatServer) server |
| bungeecord_parser | For Bungeecord. Please add `-Djline.terminal=jline.UnsupportedTerminal` before `-jar` in the start command for MCDR support. From [here](https://www.spigotmc.org/wiki/start-up-parameters/) |
| waterfall_parser | For Waterfall server |

### encoding

Default: ` `

The encoding format used to encode message to the stdin of the server

Leave it blank for MCDR to auto detect the encoding. 

### decoding

Default: ` `

The decoding format used to decode message from the stdout of the server

Leave it blank for MCDR to auto detect the decoding

### console_command_prefix

Default: `!!`

If any command input to the console is prefixed with with the string below, MCDR will not send this command to server's standard input steam

### enable_rcon

Default: `false`

If the value is `true`, MCDR will start a rcon to the server after server startup, which means plugins can use rcon to send command and get result through rcon from the server

If the value is `false`, MCDR will not start rcon connection to the server

### rcon_address

The address for rcon to connect. For local server (It is already) just keep default value

Default: `127.0.0.1`

### rcon_port

The port for rcon to connect. It should be the same as `rcon.port` in `server.properties` file

Default: `25575`

### rcon_password

The password for of rcon. It should be the same as `rcon.password` in `server.properties` file

Default: `password`

### disable_console_thread

Default: `false`

If set to `true`, the thread that used for console command input will be disabled and you can't control MCDR from the console

Keep it as `false` unless necessary

### download_update

Default: `true`

If the value is `true`, if MCDR detects a newer version it will automatically download it

### debug_mode

Default: `false`

Debug mode switch

Keep it as `false` unless necessary