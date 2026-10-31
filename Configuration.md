How Verlihub 2.0.0.0 is configured. All variables with their default values and descriptions are on the [Variable List](Variable-List) page, grouped by topic.

Where configuration is
==================

  * File `dbconfig` in configuration folder has database connection and few settings that are needed before database is opened, see [dbconfig](#dbconfig).
  * All other variables are in database table `SetupList`, each one with its configuration file name, variable name and value. Hub variables are in file `config`, Lua plugin variables in file `pi_lua`.

Configuration folder is found as described on [Utilities](Verlihub-Utilities#configuration-folder).

Read and change variables
==================

In the hub, admin and higher:

| Command | Description |
|---------|-------------|
|!getconfig [file]|List variables of file, by default `config`. Same as `!gc`|
|!getvar [file.]&lt;mask&gt;|Find variables that contain mask in their name or value, or use `*` as wildcard, for example `!gv tls`, `!gv 4111` or `!gv tls_*`. Same as `!gv`|
|!set &lt;variable&gt; &lt;value&gt;|Set hub variable. Same as `!=`|
|!set [file] &lt;variable&gt; &lt;value&gt;|Set variable of other file, for example `!set [pi_lua] log_level 1`|
|!set file.variable &lt;value&gt;|Same as above, for example `!set pi_lua.log_level 1`|
|!reload|Reload configuration and caches from database. Same as `!re`|

Variables changed with `!set` are used at once, unless their description says they take effect on hub start. `!getconfig` with file name and `!getvar` also list unused variables separately, these are left in database from older hub version.

From command line, also when hub is not running:

    verlihub --getconf <variable> <config>
    verlihub --setconf <variable> <value> <config>

Running hub uses value changed from command line after `!reload`, `verlihub --reload` or restart. See [Utilities](Verlihub-Utilities#commands).

dbconfig
==================

File `dbconfig` in configuration folder, one `variable = value` per line. `verlihub --install` creates it. Changes take effect on hub start.

| Variable | Default | Description |
|----------|---------|-------------|
|db_host|`localhost`|Host name of MySQL or MariaDB server. Add `:port` for custom port, connection uses TCP then.|
|db_user|`verlihub`|Database user name.|
|db_pass|*empty*|Database user password.|
|db_data|`verlihub`|Database name.|
|db_charset|*empty*|Character set of database connection. Installation sets `cp1250` and creates new database with same character set, so database stores bytes from hub as they are. Empty uses default of client library, often `utf8mb4`, which breaks NMDC texts that are not UTF-8. For experts only.|
|db_tls|`0`|Requires encrypted connection to database server.|
|db_socket|*empty*|Path of local database socket, used with `localhost` without port. Empty uses built in path of client library, set it when server uses another path. Installation finds it.|
|config_name|`config`|Name of hub configuration file in database table `SetupList`.|
|locale|*empty*|Locale of hub messages, with charset after dot, for example `ru_RU.CP1251` or `ru_RU.UTF-8`, see [Installation](Installation#translations).|
|mmdb_path|*empty*|Folder with MaxMind databases. Empty checks `/usr/share/GeoIP`, `/usr/local/share/GeoIP` and current folder.|
