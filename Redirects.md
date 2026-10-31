Redirects send users to other hub address when hub closes their connection, as they are in Verlihub 2.0.0.0.

How it works
==================

When hub closes connection with message, for example after kick, ban, full hub or wrong password, it looks for redirects that match:

  * redirect is enabled,
  * its flags contain reason of closing, or its flags are 0 for any reason,
  * current hour is between start and stop hour, or both are same,
  * its country codes contain country code of user, or one of them is empty,
  * its secure setting matches TLS connection of user,
  * share of user is at least its minimum share.

From matching redirects hub chooses one randomly and sends `$ForceMove` with its address to user. When nothing matches, user is not redirected. Connection that is closed at once, without message, is not redirected.

Commands
==================

Commands need class `min_class_redir`, `!lstredirect` needs `min_class_lstredir`, both by default cheef.

| Command | Description |
|---------|-------------|
|!lstredirect|List redirects|
|!addredirect &lt;address&gt; [parameters]|Add redirect|
|!modredirect &lt;address&gt; &lt;parameters&gt;|Modify redirect|
|!delredirect &lt;address&gt;|Remove redirect|
|!hredirect|Help with flags and parameters|

| Parameter | Default | Description |
|-----------|---------|-------------|
|&lt;address&gt;||Hub address, for example `hub.example.com:4111` or `nmdcs://hub.example.com:4111`|
|-f &lt;flags&gt;|`0`|Sum of reasons below, 0 for any reason|
|-e &lt;1/0&gt;|`1`|Enabled|
|-a &lt;hour&gt;|`0`|Start hour, 0 to 23|
|-z &lt;hour&gt;|`0`|Stop hour, same as start hour for whole day, start must be lower than stop|
|-c &lt;:CC:CC:&gt;|*empty*|Country codes, empty for all countries|
|-s &lt;2/1/0&gt;|`2`|2 = any user, 1 = users with TLS connection, 0 = users without TLS|
|-g &lt;gb&gt;|`0`|Minimum share in GB, 0 for no limit|

Redirects are kept in database table `custom_redirects`. `!reload` reads changes made directly in the table.

Flags
==================

| Flag | Reason of closing |
|------|-------------------|
|0|Any reason|
|1|Ban and kick|
|2|Hub is full|
|4|Too low or too high share|
|8|Wrong or unknown tag|
|16|Wrong password|
|32|Invalid key|
|64|Hub is busy|
|128|Too fast reconnect|
|256|Bad nick, already used, too short, etc|
|512|Clone detection|
|1024|Same user connects twice|

Sum the flags for more reasons, for example `-f 5` for ban, kick and share (1 + 4). Closing with other reason uses only redirects with flag 0.

Examples
==================

Banned and kicked users to one hub, all others to second hub:

    !addredirect ban.example.com:4111 -f 1
    !addredirect other.example.com:4111

Users with TLS connection from Poland and Sweden, when hub is full, during night:

    !addredirect nmdcs://pl.example.com:4111 -f 2 -c :PL:SE: -s 1 -a 0 -z 6

Default redirects
==================

New hub has redirects to support hub, `hub.verlihub.net:7777` for users without TLS and `nmdcs://hub.verlihub.net:7777` for users with TLS. Disable or remove them when you don't want them:

    !modredirect hub.verlihub.net:7777 -e 0
    !delredirect nmdcs://hub.verlihub.net:7777

Default triggers, redirects, clients and connection types are added when their table is created, on new hub. Default rows that newer Verlihub version brings are added once after upgrade. Removed default rows stay removed.

Redirect by operator
==================

  * Operators with class `min_class_redir` can redirect users with redirect function of their client.
  * Admins can send redirect to users with `!protouser_redir <nick> <address>` or `!protoall_redir <address>`, see [Command List](Command-List#raw-commands).
  * Lua scripts redirect users with `VH:KickRedirUser`, see [Lua methods](API-Lua-Methods).
