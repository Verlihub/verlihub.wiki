Short guides for common tasks with Verlihub 2.0.0.0.

Open files limit
==================

Every user uses one open file, so big hub needs higher open files limit than system default, often 1024.

`verlihub --run` raises open files limit by `max_users` before it starts the hub, it prints the result. Only super user can raise it above hard limit of system. When hub runs as normal user, raise hard limit for that user in `/etc/security/limits.conf`:

    verlihub soft nofile 20480
    verlihub hard nofile 20480

Here `verlihub` is name of system user that runs the hub, new limit applies on next login of that user. Check it with `ulimit -n`.

On Windows there is no such limit.

Faster database writes
==================

By default MySQL and MariaDB write every change to disk before the query returns. Hub and Lua scripts write on every login, so on usual disk each write takes few milliseconds, and during login of many users at once this adds up. With these settings the database writes its log to disk once per second instead, and writes take well under one millisecond. When database server or whole system crashes, changes of the last second can be lost, the tables stay consistent. Hub tables use InnoDB, default table engine of both servers.

Add them to `[mysqld]` section of database server configuration:

    [mysqld]
    innodb_flush_log_at_trx_commit = 2
    sync_binlog = 0

| Server and system | File |
|-------------------|------|
|MySQL on Debian or Ubuntu|`/etc/mysql/mysql.conf.d/mysqld.cnf`|
|MariaDB on Debian or Ubuntu|`/etc/mysql/mariadb.conf.d/50-server.cnf`|
|MySQL on RHEL, Rocky or Alma|`/etc/my.cnf.d/mysql-server.cnf` or `/etc/my.cnf`|
|MariaDB on RHEL, Rocky or Alma|`/etc/my.cnf.d/mariadb-server.cnf`|
|FreeBSD|`/usr/local/etc/mysql/my.cnf`|
|Windows|`my.ini` in data folder of the server|

Then restart the database server, for example `systemctl restart mysql` or `systemctl restart mariadb`.

  * MySQL 8.0 has binary log enabled by default and writes it to disk on every change too, so it needs both settings. Binary log is used for replication and point in time recovery. When you use neither, you can disable it with `skip-log-bin` in same section, which also saves disk space.
  * MariaDB has binary log disabled by default, so `innodb_flush_log_at_trx_commit` alone is enough. `sync_binlog = 0` is already its default and does no harm.

MySQL 8.0 can also apply them without restart, and keeps them after restart, run as database administrator:

    SET PERSIST innodb_flush_log_at_trx_commit = 2;
    SET PERSIST sync_binlog = 0;

MariaDB has no `SET PERSIST`, there `SET GLOBAL` applies them at once until next restart, so add them to configuration file as well:

    SET GLOBAL innodb_flush_log_at_trx_commit = 2;
    SET GLOBAL sync_binlog = 0;

Check the result:

    SHOW VARIABLES WHERE Variable_name IN ('innodb_flush_log_at_trx_commit', 'sync_binlog', 'log_bin');

How long database queries of hub and scripts take is shown by `!procinfo`, see [Profiler](Command-List#profiler).

Update GeoIP databases
==================

MaxMind updates its free databases every month. Update them with:

    verlihub --geoip

It needs super user on Linux and writes to `/usr/share/GeoIP`, or give other path, same as `mmdb_path` in dbconfig. Then use `!reload` in hubs. See [Utilities](Verlihub-Utilities#geoip).

Monthly update with cron of super user, `crontab -e`:

    0 4 2 * * /usr/local/bin/verlihub --geoip >/dev/null

Change path of `verlihub` to your installation prefix.

Hub can also update them itself with `!mmdbupdate`, when `mmdb_path` in dbconfig is set to a folder that hub user can write to. Hub downloads databases in background and replaces them without `!reload`, see [Command list](Command-List).

Change Lua version
==================

Lua plugin works with Lua 5.2 to 5.5. CMake finds installed Lua when Verlihub is built. To use other version:

  1. Install development package of that version, for example `liblua5.4-dev` on Debian.
  2. Build Verlihub again in new build folder. When more versions are installed, choose one with `-DLUA_INCLUDE_DIR=<path>` and `-DLUA_LIBRARY=<file>`.
  3. Install and restart the hub, `!luaversion` shows used Lua version.

Use only one installed copy of each Lua version, from package manager or from source, not both.

Debug and report crash
==================

When hub crashes, it writes stack backtrace to `err` file in configuration folder and sends it to [Verlihub crash server](https://crash.verlihub.net) over HTTPS, unless `send_crash_report` is 0. Watchdog of `verlihub --run` starts hub again, see [Utilities](Verlihub-Utilities#run-stop-and-restart).

Backtrace is more useful from debug build:

    cmake -DDEFINE_DEBUG=ON ..

For more details run hub in debugger:

    gdb --args verlihub -d /path/to/config

Type `run`, wait for crash, then:

    (gdb) backtrace full
    (gdb) info registers
    (gdb) x/16i $pc
    (gdb) thread apply all backtrace
    (gdb) quit

Send the output to [Verlihub GitHub issues](https://github.com/verlihub/verlihub/issues) or to support hub `nmdcs://hub.verlihub.net:7777`.

Use translation
==================

Hub messages are translated by `locale` in dbconfig, language and country code with charset after dot:

    locale = ru_RU.CP1251

NMDC protocol is not UTF-8, so use codepage of the language that clients of your users use:

| Language | Locale |
|----------|--------|
|Bulgarian|`bg_BG.CP1251`|
|Czech|`cs_CZ.CP1250`|
|German|`de_DE.CP1252`|
|Spanish|`es_ES.CP1252`|
|French|`fr_FR.CP1252`|
|Hungarian|`hu_HU.CP1250`|
|Italian|`it_IT.CP1252`|
|Dutch|`nl_NL.CP1252`|
|Polish|`pl_PL.CP1250`|
|Romanian|`ro_RO.CP1250`|
|Russian|`ru_RU.CP1251`|
|Slovak|`sk_SK.CP1250`|
|Swedish|`sv_SE.CP1252`|
|Turkish|`tr_TR.CP1254`|
|Ukrainian|`uk_UA.CP1251`|
|Chinese|`zh_CN.GB18030`|

Locale does not have to be installed on system, hub translates messages also with other installed locale. Restart the hub after change. Check that texts look right, for example with `+myinfo`.

Translations are made on [Transifex](https://explore.transifex.com/feardc/verlihub). When your language is missing or not complete, join its team there. See also [Installation](Installation#translations).
