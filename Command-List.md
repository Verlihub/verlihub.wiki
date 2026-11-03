All hub commands, as they are in Verlihub 2.0.0.0 with Lua plugin 1.9.0.0. Commands are grouped by the lowest class that can use them with default configuration. Every class can also use all commands of lower classes.

Classes are: -1 = pinger, 0 = guest, 1 = registered, 2 = VIP, 3 = operator, 4 = cheef, 5 = admin, 10 = master. Some commands have their class in configuration, these are named at the command, see [Variable List](Variable-List).

Command prefix
==================

Commands are written in main chat or in private message to hub security. A command starts with one of the characters in configuration `cmd_start_user` for user commands and `cmd_start_op` for operator commands, both are `+!/` by default. Operator commands work only for operators and higher. This page writes user and operator chat commands with `+` and operator commands with `!`.

When a command is not known, the hub answers with "Unknown hub command", or sends the message to main chat when `unknown_cmd_chat` is enabled. User commands are turned off with `disable_usr_cmds`.

`+help` or `!help` shows the help text for your class. The help texts are files `help_usr`, `help_reg`, `help_vip`, `help_op`, `help_cheef`, `help_admin` and `help_master` in configuration folder, sent by file triggers.

Time units
==================

Commands that take time use a number with a unit, for example `30m` or `2d`.

| Unit | Meaning |
|------|---------|
|s|Seconds|
|m|Minutes|
|h|Hours|
|d|Days|
|w|Weeks|
|M|Months|
|y|Years|

Guest (class 0)
==================

| Command | Description |
|---------|-------------|
|+help|Help text for your class|
|+rules|Hub rules, file trigger|
|+motd|Message of the day, file trigger|
|+faq|Frequently asked questions, file trigger|
|+info|General hub and user information|
|+myinfo|Your information|
|+myip|Your IP address|
|+release|Verlihub information. Same as `+about`, `+verlihub` and `+vh`|
|+regme [password]|Register your nick. With automatic registration (`autoreg_class`) the nick is registered at once, otherwise the request is sent to operators. Turned off with `disable_regme_cmd`|
|+chat|Enable main chat for you|
|+nochat|Disable main chat for you|
|+me &lt;message&gt;|Speak in third person, class from `mainchat_class`|
|+report &lt;nick&gt; [reason]|Report user to operators. Turned off with `disable_report_cmd`. Pinger can also use it|

Registered (class 1)
==================

| Command | Description |
|---------|-------------|
|+passwd &lt;password&gt;|Set or change your password. Same as `+password`|
|+unregme|Unregister your nick. Done at once when your class is not higher than `autounreg_class`, otherwise the request is sent to operators|

VIP (class 2)
==================

These commands need the right to kick, which operators give with `!maykick`. Operators and higher always have it. Users whose class plus `classdif_kick` is higher than your class are not affected.

| Command | Description |
|---------|-------------|
|+kick &lt;nick&gt; [reason]|Kick user|
|+drop &lt;nick&gt; [reason]|Drop user without kick message|
|+vipgag &lt;nick&gt;|Mute user in main chat|
|+vipungag &lt;nick&gt;|Unmute user in main chat|

Operator (class 3)
==================

## Kicks

| Command | Description |
|---------|-------------|
|!kick &lt;nick&gt; [reason]|Kick user. Reason that contains `_ban_` also bans the user, permanently or for time like `_ban_2d`, see [Kicks and Bans](Kicks-and-Bans)|
|!drop &lt;nick&gt; [reason]|Drop user without kick message|
|!vipgag &lt;nick&gt;|Mute user in main chat|
|!vipungag &lt;nick&gt;|Unmute user in main chat|
|!hidekick &lt;nick&gt; [another]|Hide kicks of online users with lower class. Same as `!hk`|
|!unhidekick &lt;nick&gt; [another]|Show kicks of these users again. Same as `!uhk`|
|!hideme &lt;class&gt;|Hide your kicks from users up to this class, at most your own class. Same as `!hm`|

## Bans

Every ban command takes optional time after underscore, for example `!ban_2d` or `!banip_12h`. Without time the ban is permanent. Online users that match a new ban are dropped with ban message. Users with class `ban_bypass_class` or higher are never banned. `!addban` and `!newban` are same as `!ban`.

| Command | Description |
|---------|-------------|
|!ban[_time] &lt;nick&gt; [reason]|Ban nick and IP of online user. Same rights as `!drop`|
|!banip[_time] &lt;ip&gt; [reason]|Ban IP address, value must be valid IP|
|!banrange[_time] &lt;range&gt; [reason]|Ban IP range, as `from-to`, `from..to`, `ip/bits` or single IP|
|!bannick[_time] &lt;nick&gt; [reason]|Ban nick|
|!banprefix[_time] &lt;prefix&gt; [reason]|Ban nick prefix, applies to guests only|
|!banhost1[_time] &lt;host&gt; [reason]|Ban first level host, for `user.isp.com` that is `.com`, needs admin|
|!banhost2[_time] &lt;host&gt; [reason]|Ban second level host, for `user.isp.com` that is `.isp.com`, needs cheef|
|!banhost3[_time] &lt;host&gt; [reason]|Ban third level host, for `user.isp.com` that is `.user.isp.com`|
|!banhostr1[_time] &lt;host&gt; [reason]|Ban leftmost part of host, for `user.isp.com` that is `user`, needs admin|
|!banshare[_time] &lt;share&gt; [reason]|Ban exact share size in bytes, digits only. Applies to guests and registered users with share above 0|

## Ban information and removal

Each `!infoban` and `!unban` command has same types as ban commands: `ip`, `range`, `nick`, `prefix`, `host1`, `host2`, `host3`, `hostr1` and `share`. `!delban` and `!rmban` are same as `!unban`.

| Command | Description |
|---------|-------------|
|!lstban [count=100]|List newest bans. Same as `!lsban` and `!listban`|
|!infoban &lt;value&gt;|Information about any ban that matches value|
|!infoban&lt;type&gt; &lt;value&gt;|Information about ban of this type, for example `!infobanip 1.2.3.4`|
|!unban &lt;value&gt; [reason]|Remove any ban that matches value|
|!unban&lt;type&gt; &lt;value&gt; [reason]|Remove ban of this type, for example `!unbannick Mario`|
|!infotempban &lt;value&gt;|Information about temporary ban of nick or IP|
|!infotempbannick &lt;nick&gt;|Information about temporary nick ban|
|!infotempbanip &lt;ip&gt;|Information about temporary IP ban|
|!untempban &lt;value&gt;|Remove temporary ban of nick or IP. Same as `!deltempban`|
|!untempbannick &lt;nick&gt;|Remove temporary nick ban|
|!untempbanip &lt;ip&gt;|Remove temporary IP ban|

## Cleanup

| Command | Description |
|---------|-------------|
|!cleanbanlist|Clean ban list|
|!cleantempbans|Clean temporary ban list|
|!cleanunbanlist|Clean unban list|
|!cleankicklist|Clean kick list|
|!cleantemprights|Clean list of rights and restrictions|
|!cleanallban|Clean ban, unban, kick and temporary ban lists, also chat gags when `clean_gags_cleanbans` is enabled|

## Rights and restrictions

See [Rights](Rights) for how they work. Default time is 7 days. Each command has `!un` form that removes it, for example `!ungag <nick>`. They work for offline nicks too and apply on next login.

| Command | Description |
|---------|-------------|
|!gag &lt;nick&gt; [time]|Mute user in main chat. Same as `!nochat` with nick|
|!nopm &lt;nick&gt; [time]|Mute user in private messages|
|!nochats &lt;nick&gt; [time]|Mute user in main chat and private messages|
|!nodl &lt;nick&gt; [time]|Disallow user to download. Same as `!noctm`|
|!nosearch &lt;nick&gt; [time]|Disallow user to search|
|!noshare &lt;nick&gt; [time]|Allow user to share less than minimum|
|!maykick &lt;nick&gt; [time]|Allow user to kick, drop and gag. Same as `!kvip`|
|!mayreg &lt;nick&gt; [time]|Allow user to register users|
|!mayopchat &lt;nick&gt; [time]|Allow user to use operator chat|
|!noinfo &lt;nick&gt;|Rights of online user. Same as `!mayinfo`|
|!temprights|List all rights and restrictions|

## User information

| Command | Description |
|---------|-------------|
|!getip &lt;nick&gt; [another]|IP addresses of users. Same as `!gi`|
|!gethost &lt;nick&gt; [another]|Hosts of users. Same as `!gh`|
|!getinfo &lt;nick&gt; [another]|IP addresses and hosts of users. Same as `!gn`|
|!whoip &lt;ip&gt;|Users with IP address. Same as `!whoaddr`|
|!whorange &lt;range&gt;|Users within IP range. Same as `!whosubnet` and `!whosub`|
|!whocc &lt;code&gt;|Users with country code. Same as `!whocountry`|
|!whocity &lt;city&gt;|Users with city|
|!whoport &lt;port&gt;|Users on hub port. Same as `!whohubport`|
|!whourl &lt;url&gt;|Users on hub URL. Same as `!whohuburl`|
|!whotls &lt;version&gt;|Users with TLS version|
|!whosups &lt;supports&gt;|Users with supports. Same as `!whosupports`|
|!whonmdc &lt;version&gt;|Users with NMDC version. Same as `!whover`|
|!whoinfo &lt;text&gt;|Users with text in MyINFO. Same as `!whomyinfo`|

Every `!who` command can also start with `!w`, for example `!wip`.

## Operator chat

These commands are sent as private message to operator chat bot (`opchat_name`). Users with class `opchat_class` or higher, users with `!mayopchat` right and invited users can use them.

| Command | Description |
|---------|-------------|
|+invite &lt;nick&gt; [reason]|Add online user to operator chat|
|+out &lt;nick&gt; [reason]|Remove user from operator chat, not users with higher class|
|+leave|Leave operator chat|
|+members|List operator chat members|

## Other

| Command | Description |
|---------|-------------|
|!help|Help text for your class. Same as `!?`|
|!commands|List all operator command patterns. Same as `!cmds`|
|!lstplug|List plugins registered in Plugman|
|!hplug|Help for Plugman commands|

Cheef (class 4)
==================

## Registration

Class from `min_class_register`, operators can get the right with `!mayreg`. You can change accounts and give classes up to your class minus `classdif_reg`, master can change all. Account class can be 1, 2, 3, 4, 5, 10 or -1 for pinger.

| Command | Description |
|---------|-------------|
|!regnew &lt;nick&gt; [class=1] [password]|Register new user. Same as `!regnewuser` and `!regn`|
|!regpass &lt;nick&gt; [password]|Set password, without password allow user to set own password with `+passwd`. Same as `!regpasswd`|
|!regclass &lt;nick&gt; &lt;class&gt;|Set account class. Same as `!regsetclass`|
|!regdel &lt;nick&gt;|Remove account. Same as `!regdelete`|
|!reginfo &lt;nick&gt;|Account information, operators can also use it|
|!reglist [class=1]|List accounts with class, up to your class|
|!regenable &lt;nick&gt;|Enable account|
|!regdisable &lt;nick&gt;|Disable account|
|!regprotect &lt;nick&gt; &lt;class&gt;|Protect user from kicks of class and lower. Same as `!regprotectclass`|
|!reghidekick &lt;nick&gt; &lt;class&gt;|Hide kicks of user from class and lower. Same as `!reghidekickclass`|
|!regset &lt;nick&gt; &lt;field&gt; [value]|Set account field. Fields `class`, `class_protect` and `class_hidekick` are set only with their own commands, master can set all. Same as `!reg=`|

Every `!reg` command can also start with `!r`, for example `!rinfo`.

Fields of `!regset` that are useful:

| Field | Meaning |
|-------|---------|
|hide_keys &lt;1/0&gt;|Hide operator key|
|show_keys &lt;1/0&gt;|Show operator key also below `oplist_class`|
|hide_kick &lt;1/0&gt;|Hide kick messages|
|hide_share &lt;1/0&gt;|Hide share size|
|hide_chat &lt;1/0&gt;|Hide main chat|
|hide_ctmmsg &lt;1/0&gt;|Hide connection request messages|
|pwd_crypt &lt;0/1/2&gt;|Password encryption: 0 = none, 1 = encrypt, 2 = MD5|
|auth_ip [ip]|Authorization IP address|
|alternate_ip [ip]|Alternative IP address|
|fake_ip [ip]|Fake IP address|
|reg_op [nick]|Account owner nick|
|note_op [note]|Operator note|
|note_usr [note]|User note|

## Broadcast

| Command | Description |
|---------|-------------|
|!broadcast &lt;message&gt;|Message to all users, class from `min_class_bc`. Same as `!bc`|
|!ccbroadcast &lt;:CC:CC:&gt; &lt;message&gt;|Message to all users with these country codes, class from `min_class_bc`. Same as `!ccbc`|
|!guests &lt;message&gt;|Message to guests, class from `min_class_bc_guests`|
|!regs &lt;message&gt;|Message to registered users, class from `min_class_bc_regs`|
|!vips &lt;message&gt;|Message to VIPs, class from `min_class_bc_vips`|
|!ops &lt;message&gt;|Message to operators and higher, class 3|
|!cheefs &lt;message&gt;|Message to cheefs and higher, class 4|
|!admins &lt;message&gt;|Message to admins and higher, class 5|
|!masters &lt;message&gt;|Message to masters, class 10|

## Other

| Command | Description |
|---------|-------------|
|!topic [topic]|Set topic, without topic remove it. Class from `topic_mod_class`. Same as `!hubtopic`|
|!class &lt;nick&gt; [class=3]|Change class of online user until logout, up to your class minus 1 and at most 5|
|!protect &lt;nick&gt; &lt;class&gt;|Protect online user from kicks of class and lower until logout, up to your class minus 1 and at most 5|

## Redirects

Class from `min_class_redir`, `!lstredirect` from `min_class_lstredir`. See [Redirects](Redirects).

| Command | Description |
|---------|-------------|
|!addredirect &lt;address&gt; [parameters]|Add redirect|
|!modredirect &lt;address&gt; &lt;parameters&gt;|Modify redirect|
|!delredirect &lt;address&gt;|Remove redirect|
|!lstredirect|List redirects|
|!hredirect|Supported redirect flags|

| Parameter | Meaning |
|-----------|---------|
|-f &lt;flags&gt;|Redirect flags|
|-e &lt;1/0&gt;|Enabled|
|-a &lt;hour&gt;|Start hour|
|-z &lt;hour&gt;|Stop hour|
|-c &lt;:CC:&gt;|Country codes|
|-s &lt;2/1/0&gt;|Secure connection|
|-g &lt;gb&gt;|Share in GB|

Admin (class 5)
==================

## Configuration

| Command | Description |
|---------|-------------|
|!getconfig [file]|List configuration variables, by default of hub. Same as `!gc` and `!getconf`|
|!getvar [file.]&lt;mask&gt;|Find variables that contain mask in their name or value, or use `*` as wildcard, for example `!gv tls`, `!gv 4111` or `!gv tls_*`. Same as `!gv`|
|!set &lt;variable&gt; &lt;value&gt;|Set configuration variable, for other file with file name in brackets, for example `!set [pi_lua] log_level 1`, or `!set pi_lua.log_level 1`. Same as `!=`|
|!userlimit &lt;limit&gt; [minutes=60]|Change user limit for some time. Same as `!ul`|
|!reload|Reload cache lists and configuration. Same as `!re`|
|!mmdbupdate|Download free MaxMind Country, City and ASN databases in background and replace them, without `!reload`. Needs `mmdb_path` in dbconfig, a folder that hub user can write to. Databases are replaced only when all three were downloaded. Reply comes when update is done, also when paid GeoIP2 database in same folder is used instead of free one. Same as `!geoipupdate`|

## Hub information

| Command | Description |
|---------|-------------|
|!hubinfo|Hub information|
|!sysinfo|System information. Same as `!serverinfo`, `!servinfo`, `!systeminfo` and `!osinfo`|
|!protinfo|Protocol information. Same as `!protoinfo` and `!protocolinfo`|
|!bufinfo|Buffer information. Same as `!bufferinfo`|
|!zlibinfo|ZLib information: upload saved with ZLib, compression level, memory of cache, memory of compression buffer, then cache hits by position and misses. Position 1 is data compressed most recently, misses are real compressions. With `disable_zlib` set it only tells that ZLib is disabled, and `!protinfo` then shows no ZLib line|
|!portinfo|Port information|
|!urlinfo|Hub URL information. Same as `!huburlinfo`|
|!mmdbinfo|MaxMind database information. Same as `!geoipinfo`|
|!procinfo [time/reset] [filter]|Profiler information, see [Profiler](#profiler). Same as `!processinfo`|

## Profiler

With `adv_enable_profiler` set to 1, hub measures how long each part of its work takes. `!procinfo` shows it with the largest first:

  * **Threads** with CPU time of main thread and of each worker pool: `mysql`, `dns`, `tls`, `http`, `hublist`, `update` and `mmdb`. Pools show number of threads, jobs, busy time and longest job. Percent is share of CPU time of all threads. Pools that never started are not shown.
  * **Main thread sections** with own time of each part: protocol commands like `NMDC $MyINFO`, Lua script events like `Lua ledokol.lua VH_OnParsedMsgChat`, network read, network write of all data that really goes to users split in `Network zlib` compression, `Network zlib cached` for same data that was compressed just before for other users, `Network TLS` encryption, `Network send` to socket and `Network write` for the rest, accept, timers and results of worker pools. Database queries that main thread waits for are shown by the section that runs them, and for VH:SQLQuery also by name of Lua function that called it, for example `MySQL in Lua ledokol.lua VH_OnUserLogin: resetrealnick`, they include wait for queued writes and reconnect. Time of section does not include time of sections that run inside it, so Lua script called during `$MyINFO` is counted only in its own line. Percent is share of time of all sections. Section time is clock time, so blocking call shows its whole wait.

Without time, data since hub start or last reset is shown. Time uses same units as ban time, up to one day, for example `!procinfo 15m`, `!procinfo 2h` or `!procinfo 1d`. Periods up to one hour are counted in whole minutes, longer ones in whole hours, current minute or hour included. `!procinfo reset` clears all data.

Filter after time, or alone, shows only main thread sections whose name contains it, without case, for example `!procinfo lua`, `!procinfo 1h ledokol` or `!procinfo 15m MySQL in`. Filter can contain spaces. It only hides lines, threads and all numbers stay same as in full list, so percent is still share of all sections.

Worker threads have names with `vh-` prefix, for example `vh-mysql`, so `top -H -p <pid>` shows them by name on Linux.

## Raw commands

`!proto<target>_<action> [nick] <data>` sends protocol command to users, for example `!protoall_chat Hello`. Nick is given only with target `user`.

| Target | Meaning |
|--------|---------|
|all|All users|
|user|One user, same as `usr`|
|active|Active users, same as `act`|
|passive|Passive users, same as `pas`|

| Action | Meaning |
|--------|---------|
|hubname|Hub name, same as `name`|
|quit|User logout|
|redir|Redirect, same as `move`|
|pm|Private message|
|chat|Main chat, same as `mc`|

## Triggers

See [Triggers](Triggers).

| Command | Description |
|---------|-------------|
|!addtrigger &lt;trigger&gt; &lt;parameters&gt;|Add trigger|
|!modtrigger &lt;trigger&gt; &lt;parameters&gt;|Modify trigger|
|!deltrigger &lt;trigger&gt;|Remove trigger|
|!gettrigger &lt;trigger&gt;|Show full trigger definition|
|!lsttrigger|List triggers|
|!htrigger|Supported trigger flags and variables|

| Parameter | Meaning |
|-----------|---------|
|-d &lt;"definition"&gt;|Definition, text or file path. `%[CFG]` is configuration folder|
|-h &lt;"description"&gt;|Description|
|-f &lt;flags&gt;|Flags|
|-n [nick]|Sender nick, empty is hub security|
|-c &lt;class&gt;|Minimum class|
|-C &lt;class&gt;|Maximum class|
|-t &lt;time&gt;|Repeat time|

## Clients

| Command | Description |
|---------|-------------|
|!addclient &lt;"client"&gt; &lt;parameters&gt;|Add client|
|!modclient &lt;"client"&gt; &lt;parameters&gt;|Modify client|
|!delclient &lt;"client"&gt;|Remove client|
|!lstclient|List clients|
|!hclient|More about clients|

| Parameter | Meaning |
|-----------|---------|
|-t &lt;"id"&gt;|Tag ID|
|-v &lt;version&gt;|Minimum version|
|-V &lt;version&gt;|Maximum version|
|-u &lt;version&gt;|Minimum version for search and download|
|-e &lt;1/0&gt;|Enabled|
|-b &lt;1/0&gt;|Banned|

## Connection types

| Command | Description |
|---------|-------------|
|!addconntype &lt;type&gt; [parameters]|Add connection type|
|!modconntype &lt;type&gt; &lt;parameters&gt;|Modify connection type|
|!delconntype &lt;type&gt;|Remove connection type|
|!lstconntype|List connection types|
|!hconntype|More about connection types|

| Parameter | Meaning |
|-----------|---------|
|-d &lt;"description"&gt;|Description|
|-s &lt;slots&gt;|Minimum slots|
|-S &lt;slots&gt;|Maximum slots|
|-l &lt;limit&gt;|Minimum upload limit|
|-ls &lt;ratio&gt;|Minimum upload limit per slot|

## Plugins

Class of loaded plugin commands from `plugin_mod_class`. Plugman keeps the list of plugins in database, see [Plugins](Plugins). Below master, plugin files are loaded only from plugin folders, see [Plugins](Plugins#commands).

| Command | Description |
|---------|-------------|
|!pluglist|Loaded plugins|
|!plugcalls|Plugin callbacks. Same as `!plugreg`, `!plugcall`, `!plugcallback` and `!plugcallbacks`|
|!plugin &lt;path&gt;|Load plugin from file|
|!plugout &lt;name&gt;|Unload plugin|
|!plugreload &lt;name&gt;|Reload plugin|
|!addplug &lt;name&gt; &lt;parameters&gt;|Register plugin in Plugman|
|!modplug &lt;name&gt; &lt;parameters&gt;|Modify registered plugin|
|!delplug &lt;name&gt;|Remove registered plugin|
|!onplug &lt;name&gt;|Load registered plugin|
|!offplug &lt;name&gt;|Unload registered plugin|
|!replug &lt;name&gt;|Reload registered plugin|

| Parameter | Meaning |
|-----------|---------|
|-p &lt;"path"&gt;|Path to plugin file|
|-d &lt;"description"&gt;|Description|
|-a &lt;1/0&gt;|Load on hub start|

## Lua

Class from `plugin_mod_class`. Script is a file name in scripts folder, a path, or a number. Below master, script path must be in scripts folder, see [Plugins](Plugins#commands).

| Command | Description |
|---------|-------------|
|!lualist|Loaded scripts with ID and memory|
|!luafiles|Script files in scripts folder with number|
|!luaload &lt;script&gt;|Load script, number is from `!luafiles`|
|!luaunload &lt;script&gt;|Stop script, number is ID from `!lualist`|
|!luareload &lt;script&gt;|Reload script, number is ID from `!lualist`|
|!luainfo|Lua plugin information|
|!luaversion|Lua library version|
|!lualog [level]|Show or set `log_level` of Lua plugin|
|!luaerr [class]|Show or set `err_class` of Lua plugin, lowest class that gets script errors|

Master (class 10)
==================

| Command | Description |
|---------|-------------|
|!update|Check for updates|
|!hublist|Register on hublists now|
|!restart [time]|Restart hub, after time when given|
|!quit [time]|Stop hub, after time when given|
|!dbg_hash|Stop hub and dump user list|
|!core_dump|Crash hub and write stack backtrace|
