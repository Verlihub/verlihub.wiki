How to set up a new hub after Verlihub 2.0.0.0 is built and installed, see [Installation](Installation). Setup is done by `verlihub --install` in console, it asks questions and shows default answer in brackets, Enter takes the default. Ctrl+C stops it at any time.

1. Database
==================

    verlihub --install

Installation asks for:

| Question | Default | Note |
|----------|---------|------|
|Database name|`verlihub`||
|MySQL user|`verlihub`|Account that hub uses|
|MySQL password||Shown while typing in MSYS2 terminal, hidden in other consoles|
|MySQL hostname|`localhost`|Add `:port` for custom port|
|MySQL charset|`cp1250`|Experts only, see `db_charset` on [Configuration](Configuration#dbconfig)|
|Hub locale|*empty*|Experts only, for example `ru_RU.CP1251`|
|Hub encoding|*empty*|Experts only, see `hub_encoding` on [Variable List](Variable-List)|
|MaxMindDB path|*empty*|Experts only, see `mmdb_path` on [Configuration](Configuration#dbconfig)|

After you confirm the answers:

  * With database on other server, installation asks for IP address of this server, database account is created for that address.
  * With `localhost` and no port, path of local MySQL socket is found and saved.
  * When database account or database does not exist, installation asks for administrator credentials of database server, for example root, and creates them. New database gets same character set as MySQL charset above.
  * On MySQL server, the account also gets permission to read memory usage of server for `!sysinfo` command. MariaDB server needs no extra permission.

2. Configuration folder
==================

Installation offers these places:

| Run as | Places |
|--------|--------|
|super user on Linux and BSD|`/etc/verlihub`, `<prefix>/etc/verlihub`, home folder of system user `verlihub` when it exists|
|normal user|`~/.config/verlihub`, also `~/.verlihub` when it exists|

Choose `9` to type other path. When the folder already exists, old configuration is moved to a backup folder, nothing is deleted. Installation tests that it can write to the folder.

Hub finds configuration folder in same places when it starts, see [Utilities](Verlihub-Utilities#configuration-folder). When it's somewhere else, give it to every command, for example `verlihub --run /path/to/config`.

Installation then:

  * writes `dbconfig` file,
  * copies default files, help texts, `motd`, `rules` and `faq`, and creates `plugins` and `scripts` folders,
  * puts Plugman into `plugins` folder, so it loads on start,
  * creates database tables, log of it is written to `install_log` file.

When the folder is home of system user `verlihub`, the folder is given to that user, so the hub can run as `verlihub`.

3. Master account and hub settings
==================

| Question | Default | Note |
|----------|---------|------|
|Master nick|`[SU]<your user name>`|Account with class 10|
|Master password||Asked twice|
|Hub port|`411` for root, else `4111`|Normal user can't listen on port below 1024|
|Hub host|name of this computer|Address that users connect to|
|Hub name|`Hub of <your user name>`||

Don't use special characters here, change them later in the hub. Installation saves `hub_name`, `hub_host` and `listen_port`, also `hub_encoding` when given, creates the master account and registers known hublist pingers.

4. Start the hub
==================

    verlihub --run

Add configuration folder when it's not in default places. Hub runs in background with watchdog, its output goes to `log` and `err` files in configuration folder, see [Utilities](Verlihub-Utilities#run-stop-and-restart). Check that it runs:

    verlihub --status

To start hub with system, see [Utilities](Verlihub-Utilities#start-with-system). On Windows, run these commands in console where MSYS2 libraries are found, see [Installation](Installation#windows-1).

5. First login
==================

Connect to `dchub://<hub host>:<port>` with your DC client and log in with master nick and password. Then:

  * Type `!help` for commands of your class, see [Command List](Command-List).
  * Set basic settings with `!set`, for example `hub_desc`, `hub_topic`, `hub_owner` and `max_users`, see [Variable List](Variable-List#hub-information).
  * Edit `motd`, `rules` and `faq` files in configuration folder, they are shown by `+motd`, `+rules` and `+faq`.
  * Register operators with `!regnew <nick> 3`, see [Users](Users).
  * Load Lua plugin and scripts if you want them, see [Plugins](Plugins).
