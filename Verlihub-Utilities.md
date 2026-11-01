The `verlihub` executable is the hub and also all its utilities, as they are in Verlihub 2.0.0.0. There are no utility scripts anymore. Same text is in `man verlihub` and `man vhm`.

Usage
==================

    verlihub [options] [port]
    verlihub <command> [parameters]

Without command, `verlihub` starts the hub in front, in the current console. With command as first argument, it does that command and does not start the hub. `verlihub --help` lists all options and commands.

On Linux and BSD, two symbolic links to `verlihub` are installed:

| Link | Works as |
|------|----------|
|`vh`|Same commands as `verlihub`, but without command it shows help instead of starting the hub, and `-v` shows version. Old `vh` commands keep working, for example `vh -r`|
|`vhm`|Same as `verlihub -m`, manages multiple hubs, see [Multiple hubs](#multiple-hubs)|

On Windows there are no links, use `verlihub` and `verlihub -m`.

Commands are shown in language of system environment, for example `LANG`. Hub itself uses `locale` from dbconfig.

Options to start hub
==================

| Option | Description |
|--------|-------------|
|`-d, --config-dir <path>`|Use configuration folder at given path|
|`-v, --verbose`|Increase log level, can be given more times|
|`--syslog`|Log to syslog instead of console, when it's enabled at compile time|
|`--syslog-suffix <suffix>`|Add suffix to syslog name|
|`[port]`|Listen on given port instead of configured one|

## Configuration folder

When configuration folder is not given, these folders are checked and last existing one is used:

1. `~/.config/verlihub`, or `~/.verlihub` when the first one does not exist
2. `./.verlihub`
3. value of `VERLIHUB_CFG` environment variable

When none of them exists, `<prefix>/etc/verlihub` is used when it contains dbconfig file, then home folder of system user `verlihub` when it contains dbconfig file, else `/etc/verlihub`. Commands find configuration folder the same way.

Commands
==================

Commands with optional `[config]` use the configuration folder found as above when it's not given. Configuration folder must contain dbconfig file.

| Command | Description |
|---------|-------------|
|`-i, --install`|Install new hub, see [Installation](Installation#install-new-hub)|
|`-r, --run [config]`|Run the hub in background|
|`-s, --stop [config]`|Stop the hub and wait until it ends|
|`-q, --restart [config]`|Stop the hub and start it again, it is started also when it was not running|
|`-R, --reload [config]`|Force hub to reload its configuration and caches, same as SIGHUP on Linux|
|`-t, --status [config]`|Check if hub is running or not|
|`-g, --geoip [path]`|Update all free MaxMind databases|
|`-a, --autoload [option] [-d config]`|Load plugin automatically when hub starts|
|`-b, --backup <path> [config]`|Make backup of hub database|
|`-w, --restore <file> [config]`|Import SQL file in hub database|
|`-m, --multi <option>`|Manage multiple hubs, see [Multiple hubs](#multiple-hubs)|
|`-uh, --uphelp [config]`|Update help files of hub from installed ones, including language folders|
|`-mp, --modport <config> <main> [extra]`|Modify main port and extra ports of hub, extra ports are separated by space. Running hub uses new ports after restart|
|`-u, --adduser <nick> <password> <class> [config]`|Register new user|
|`-gc, --getconf <variable> <config>`|Get value of hub configuration variable|
|`-sc, --setconf <variable> <value> <config>`|Set value of existing hub configuration variable, use `_` for empty value. Running hub uses new value after reload or restart|
|`-c, --clean [config]`|Ask to truncate kicklist, banlist and unbanlist tables, it removes all data in them|
|`-tc, --tlscert [config]`|Create new TLS certificate same way as hub does, see [TLS certificate](#tls-certificate)|
|`--version`|Print version of Verlihub, MySQL or MariaDB client library and OpenSSL|
|`-h, --help`|Show help with options and commands|

Examples:

    verlihub --getconf hub_name /etc/verlihub
    verlihub --adduser "[SU]Admin" secret 10

## Run, stop and restart

`--run` starts the hub in background:

  * Old `log` and `err` files in configuration folder are renamed to `log.old` and `err.old`, new output of hub goes to `log` and `err`.
  * Plugin links in `plugins` folder are checked.
  * On Linux open files limit is raised by `max_users`.
  * Process ID is written to `pid` file.
  * Hub runs with watchdog. When hub exits with code 1, after `!restart` command, watchdog starts it again after 5 seconds. When hub crashes, watchdog starts it again after 2 seconds, but stops after more than 3 crashes with less than 60 seconds between them. Any other exit stops watchdog too.

`--stop` waits up to 30 seconds until hub finishes its database writes and ends.

Hub that was not started with `--run`, for example in front with `verlihub`, has no watchdog.

## TLS certificate

Hub creates its own self signed TLS certificate only when it is missing or expired. `--tlscert` creates new one at any time, for example to replace old RSA certificate, with same settings that hub uses:

  * Files and data from `tls_cert_file`, `tls_key_file`, `tls_cert_org`, `tls_cert_mail` and `tls_cert_host` in hub database, file name without path is in configuration folder.
  * ECDSA P-256 key, SHA-256 signature, valid for 5 years, host names and addresses from `tls_cert_host`.

When certificate exists, its expiry date and keyprint are shown and the command asks before replacing it. Old files are copied to same names with `.old` ending. At the end new keyprint is shown. Users who have old keyprint in hub address, like `nmdcs://host:port?kp=SHA256/...`, need the new one. Running hub loads new certificate on reload, for example with `--reload` or `!reload`.

    verlihub --tlscert /etc/verlihub

## GeoIP

`--geoip` downloads Country, City and ASN databases from [ledo.feardc.net/mmdb](https://ledo.feardc.net/mmdb) over HTTPS and unpacks them. Default path is `/usr/share/GeoIP` on Linux and `/usr/local/share/GeoIP` on FreeBSD. On Windows path must be given, same as `mmdb_path` in dbconfig. On Linux it must be run as super user. Use `!reload` command in hubs after update.

## Autoload

`--autoload` puts plugin into `plugins` folder of configuration folder as symbolic link, on Windows plugin is copied there. Plugins in that folder are loaded when hub starts.

| Option | Description |
|--------|-------------|
|`-l, --list`|Show list of available plugins and their status, this is default|
|`-n, --on`|Run plugin automatically with hub|
|`-f, --off`|Disable auto load of plugin|
|`-d, --configdir [config]`|Configuration folder of hub|

## Backup and restore

`--backup` writes structure and data of all tables into `<path>/<time>.sql`, same as mysqldump makes. mysqldump is not needed. The file can be imported with `--restore` or with mysql client.

`--restore` imports SQL file made by `--backup` or by mysqldump. File name must end with `.sql`. It stops at first failed statement.

## Add user

Allowed classes are -1 (pinger), 1, 2, 3, 4, 5 and 10. Guest class 0 can not be registered. Password is hashed same way as hub does, using `default_password_encryption`.

Multiple hubs
==================

`verlihub -m <option>`, or `vhm <option>` on Linux and BSD, runs, restarts and stops more hubs from one list. On Linux only super user can use it, each hub is started as its process owner, without login shell of that user.

| Option | Description |
|--------|-------------|
|`-l, --list`|List added hubs and their status, first number is ID of entry, green is running, red is stopped|
|`-a, --add`|Add new hub to the list, one configuration folder can be added only once|
|`-d, --del [ID]`|Delete entry from the list|
|`-r, --run [ID]`|Start hub|
|`-s, --stop [ID]`|Stop hub|
|`-q, --restart [ID]`|Restart hub|
|`-R, --reload [ID]`|Force hub to reload its configuration and caches|
|`-uh, --uphelp`|Update help files of all hubs|
|`-v, --version`|Print version information|
|`-h, --help`|Show help|

Without ID, the list is shown and you choose a number, or `A` for all hubs.

The list is file `/etc/verlihub.conf` on Linux, `<prefix>/etc/verlihub.conf` on FreeBSD and Windows. Each line is one hub:

    CONFIG_PATH:NICKNAME:PROCESS_OWNER:DATE

| Field | Meaning |
|-------|---------|
|CONFIG_PATH|Full path to configuration folder of the hub, it contains dbconfig file|
|NICKNAME|Reference name, for example hub owner|
|PROCESS_OWNER|System user that runs the hub|
|DATE|Unix time of last change|

Please do not edit this file, use the options above.

## Start with system

Source contains `scripts/verlihub.service` for systemd. It starts hubs with `verlihub --multi --run <ID>` or `verlihub --run <config>` and stops them with `verlihub --multi --stop <ID>` or `verlihub --stop <config>`, see the comments in that file.

Removed scripts
==================

| Old script | Now |
|------------|-----|
|`vh`|`verlihub`, or `vh` link|
|`vhm`|`verlihub -m`, or `vhm` link|
|`vh_daemon`|Watchdog of `verlihub --run`|
|`vh_gui`|None|
|`vh_regimporter`|None|
|`vh_migration`|None|
|`verlihub_config`|CMake package configuration, see [Installation](Installation#build-plugins-outside-of-verlihub-source)|
