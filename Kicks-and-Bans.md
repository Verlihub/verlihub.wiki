Kicks, drops, bans and temporary bans, as they are in Verlihub 2.0.0.0. All commands are on [Command List](Command-List#kicks), variables on [Kicks and bans](Variable-List#kicks-and-bans).

Kick and drop
==================

    !kick <nick> [reason]
    !drop <nick> [reason]

  * Kick disconnects user and bans nick and IP for `tban_kick` seconds, by default 5 minutes.
  * Drop only disconnects user, without ban.
  * Operators can kick users whose class plus `classdif_kick` is not higher than their own class and who are not protected from their class. VIPs can kick, drop and gag with `!maykick` right, using `+kick`, `+drop`, `+vipgag` and `+vipungag`.
  * Kick message in main chat is hidden when `hide_all_kicks` is 1, by default, or for kicker with `!hidekick`. When `notify_kicks_to_all` is 0 or higher, users with that class get message about kicks, bans, drops and gags in main chat, else only operator gets result.

## Ban by kick

Reason that contains `_ban_` also bans nick and IP of kicked user:

    !kick Mario Sharing fake files _ban_2d
    !kick Mario Spam _ban_

  * With time after `_ban_`, ban lasts that time, at most `tban_max` seconds, by default 30 days. Time units are on [Command List](Command-List#time-units).
  * Without time, ban is permanent.
  * `msg_replace_ban` replaces `_ban_` part in reason, empty keeps reason as it is.

Ban commands
==================

Ban commands add ban to database table `banlist`. Users online that match new ban are dropped at once with ban message. Every ban command takes time after underscore, for example `!ban_2d`, without time ban is permanent.

| Command | Bans | Value |
|---------|------|-------|
|!ban[_time] &lt;nick&gt; [reason]|Nick and IP of online user|Nick of online user, else "User not online"|
|!bannick[_time] &lt;nick&gt; [reason]|Nick|Any nick|
|!banip[_time] &lt;ip&gt; [reason]|IP address|Valid IP address|
|!banrange[_time] &lt;range&gt; [reason]|IP range|`1.2.3.4-1.2.3.9`, `1.2.3.4..1.2.3.9`, `1.2.3.0/24` or single IP|
|!banprefix[_time] &lt;prefix&gt; [reason]|Nick prefix|Start of nick, applies to guests only|
|!banshare[_time] &lt;share&gt; [reason]|Exact share size|Bytes, digits only, applies to guests and registered users with share above 0|
|!banhost1[_time] &lt;host&gt; [reason]|Host level 1|`user.isp.com` bans `.com`, needs admin|
|!banhost2[_time] &lt;host&gt; [reason]|Host level 2|`user.isp.com` bans `.isp.com`, needs cheef|
|!banhost3[_time] &lt;host&gt; [reason]|Host level 3|`user.isp.com` bans `.user.isp.com`|
|!banhostr1[_time] &lt;host&gt; [reason]|Leftmost host part|`user.isp.com` bans `user`, needs admin|

`!bannick` and `!banip` without online user look for your drop of that nick or IP from last 50 minutes, and take reason, IP, host and share from it.

Host bans work only when hub knows host names of users, see `dns_lookup`.

Users with class `ban_bypass_class` or higher, by default master, are never banned at login.

Ban information
==================

| Command | Description |
|---------|-------------|
|!lstban [count=100]|Newest bans|
|!infoban &lt;value&gt;|All bans that match nick, IP, range or host of value|
|!infoban&lt;type&gt; &lt;value&gt;|Bans of one type, for example `!infobanip 1.2.3.4` or `!infobanrange 1.2.3.5`|

Range search with single IP finds all ranges that contain it, with range it finds that exact range.

Bans are saved with key in nick or IP column that tells their type. `!infoban` with key lists all bans of that type:

| Key | Bans |
|-----|------|
|`_nickban_`|Nick bans|
|`_ipban_`|IP bans|
|`_rangeban_`|Range bans|
|`_host1ban_`, `_host2ban_`, `_host3ban_`, `_hostr1ban_`|Host bans of that level|
|`_shareban_`|Share bans|
|`_prefixban_`|Nick prefix bans|

Remove ban
==================

| Command | Description |
|---------|-------------|
|!unban &lt;value&gt; [reason]|Remove nick and IP bans of value|
|!unban&lt;type&gt; &lt;value&gt; [reason]|Remove bans of one type, for example `!unbanrange 1.2.3.0/24`|

Removed bans are moved to table `unbanlist` with reason and operator. `!unban` with key from table above removes all bans of that type, for example `!unban _ipban_`.

Temporary bans
==================

Hub itself bans nick or IP for short time. These bans are kept only in memory, not in `banlist` table, and are gone after hub restart:

| Reason | Bans | Length |
|--------|------|--------|
|Wrong password|IP|`pwd_tmpban` seconds|
|Wrong authorization IP of account|IP|`pwd_tmpban` seconds|
|Reconnecting too fast|Nick, on every login of users up to `max_class_int_login`|`int_login` seconds|
|Clone detection|Nick, also IP when `clone_ip_tban_time` is set|`clone_det_tban_time` and `clone_ip_tban_time` seconds|
|Protocol flood with action 3|IP|`proto_flood_tban_time` seconds|
|Same message flood in private message or $MCTo|IP|`same_flood_ban_time` seconds|
|Lua call `VH:PassTempBan`|IP|`pwd_tmpban` seconds times given number|

Ban by kick and `!ban_<time>` are not temporary bans in this meaning, they are saved in `banlist` table with end time.

| Command | Description |
|---------|-------------|
|!infotempban &lt;value&gt;|Temporary ban of nick or IP|
|!infotempbannick &lt;nick&gt;|Temporary nick ban|
|!infotempbanip &lt;ip&gt;|Temporary IP ban|
|!untempban &lt;value&gt;|Remove temporary ban of nick or IP|
|!untempbannick &lt;nick&gt;|Remove temporary nick ban|
|!untempbanip &lt;ip&gt;|Remove temporary IP ban|

Cleanup
==================

| Command | Description |
|---------|-------------|
|!cleanbanlist|Remove all bans|
|!cleanunbanlist|Remove all removed bans|
|!cleankicklist|Remove all kicks|
|!cleantempbans|Remove all temporary bans|
|!cleanallban|All of above, also chat gags when `clean_gags_cleanbans` is enabled|

From command line, `verlihub --clean` asks to clean ban, kick and unban tables, see [Utilities](Verlihub-Utilities#commands).

Ban message
==================

Banned user gets ban details with type, value, reason, operator and time left. `ban_extra_message` is added to them, for example address of your site where users can ask for unban.
