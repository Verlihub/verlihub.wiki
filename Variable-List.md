All variables of hub configuration and Lua plugin, grouped by topic, as they are in Verlihub 2.0.0.0. How to read and change them, and variables of dbconfig file, are on the [Configuration](Configuration) page.

Default column shows value that new hub gets. Classes are: -1 = pinger, 0 = guest, 1 = registered, 2 = VIP, 3 = operator, 4 = cheef, 5 = admin, 10 = master. Boolean variables take 1 to enable and 0 to disable.

Hub configuration
==================

Variables of configuration file `config`.

## Hub information

| Variable | Default | Description |
|----------|---------|-------------|
|hub_name|`Verlihub`|Name of the hub, sent to users on login and to hublists and pingers.|
|hub_desc|*empty*|Description of the hub, sent to hublists and pingers.|
|hub_topic|*empty*|Topic of the hub, sent to users on login and shown together with hub name.|
|hub_category|*empty*|Category of the hub, for example movies, sent to hublist pingers and shown in hub information.|
|hub_owner|*empty*|Owner of the hub, sent to hublist pingers and shown in hub information.|
|hub_host|*empty*|Public address of the hub, sent to hublists and pingers and shown in hub information. Port is added when it is missing and listen_port is not 411.|
|hub_failover_hosts|*empty*|Alternative hub addresses sent to clients that support FailOver feature, used when the hub is not reachable. Addresses are separated by comma without spaces, for example: `nmdcs://hub.example.com:411,hub.example.com:4111`|
|hub_icon_url|*empty*|URL of hub icon, sent to hublist pingers. An `http://` or `https://` address is also avatar of the hub for clients with Avatar support, a change goes to them at once and empty removes it.|
|hub_logo_url|*empty*|URL of hub logo, sent to hublist pingers.|
|hub_encoding|`CP1252`|Character encoding of the hub, used to convert UTF-8 texts like MaxMind country and city names, also sent to hublist pingers. Takes effect on hub start.|
|hub_version|`current version`|Version of the running hub. It is read only and the hub writes it itself.|
|hub_version_special|*empty*|Extra text added to hub information message that users get on connection or login, see host_header.|
|extended_welcome_message|`1`|Shows hub header with software, uptime, users, share and status on separate lines instead of one line.|
|host_header|`1`|When hub header is sent: 0 = never, 1 = on login, 2 = on connection. Higher values work as 2.|

## Hub security and operator chat

| Variable | Default | Description |
|----------|---------|-------------|
|hub_security|`Verlihub`|Nick of hub security bot that sends hub messages. It can not be empty or same as opchat_name.|
|hub_security_desc|`Hub security`|Description of hub security bot.|
|opchat_name|`OpChat`|Nick of operator chat bot, empty disables operator chat. It can not be same as hub_security.|
|opchat_desc|`Operator chat`|Description of operator chat bot.|
|opchat_class|`3`|Minimum class that can read and write in operator chat.|

## Listening ports

| Variable | Default | Description |
|----------|---------|-------------|
|listen_ip|`0.0.0.0`|IPv4 address the hub listens on, 0.0.0.0 means all addresses. A specific address, other than 127.x, is also the source address of all outgoing connections of the hub: script HTTP requests, update check, hublist registration and crash report. Takes effect on hub start.|
|listen_ip6|*empty*|Public IPv6 address of hub, used on listen_port, or `::` to listen on all IPv6 addresses and find the public one. Loopback, IPv4 in IPv6 form, link local and multicast addresses are not accepted, because this address is given to clients. Passive clients with NATIP6 and TLS support prove their IPv6 address there and then connect to each other over IPv6 with TLS 1.3 or newer. Hub itself stays on IPv4. Empty turns it off. Takes effect on hub start.|
|listen_port|`4111`|Main port the hub listens on, it can not be one of extra_listen_ports. Takes effect on hub start.|
|extra_listen_ports|*empty*|Space separated list of extra ports the hub listens on. Takes effect on hub start.|

## TLS

| Variable | Default | Description |
|----------|---------|-------------|
|tls_enable|`1`|Enables native TLS on hub ports when hub is built with TLS support, plain and TLS connections are detected automatically.|
|tls_listen_ip|*empty*|IP address of external TLS proxy, connections from it can send $MyIP with real IP and TLS version of user. It is used only when listen_ip is same address or tls_force_myip is 1, empty disables it.|
|tls_only_mode|`0`|Disconnects users with plain connections and tells them to use TLS address of the hub.|
|not_tls_redirect|*empty*|Address that plain connections are redirected to when tls_only_mode is 1. When empty, they are redirected to nmdcs:// address made from hub_host.|
|tls_detect_wait|`500`|Time in milliseconds the hub waits for TLS handshake on new connection before treating it as plain, 0 disables native TLS.|
|tls_cert_file|`hub.crt`|Certificate file for native TLS, file name without path is looked up in configuration folder. When certificate is missing or expired, new self signed one is created.|
|tls_key_file|`hub.key`|Private key file for native TLS, file name without path is looked up in configuration folder.|
|tls_cert_org|`Verlihub`|Organization and common name written into new self signed certificate.|
|tls_cert_mail|`verlihub@localhost`|E-mail address written into new self signed certificate.|
|tls_cert_host|`localhost`|Comma separated host names and IP addresses written into new self signed certificate.|
|tls_min_ver|`2`|Minimum TLS version for native TLS: 0 = 1.0, 1 = 1.1, 2 = 1.2, 3 = 1.3.|
|tls_force_myip|`0`|Accepts $MyIP from tls_listen_ip also when listen_ip is different address.|
|tls_err_log|`0`|Writes TLS errors to log at every log level, otherwise they are logged only at log level 2 and above.|
|myinfo_tls_filter|`0`|Removes TLS flag from MyINFO of TLS users when it is sent to users that do not have TLS flag themselves.|
|hide_msg_badtlsctm|`0`|Hides messages about missing or incompatible TLS support between clients of two users on connection requests.|

## Hublist registration and update check

| Variable | Default | Description |
|----------|---------|-------------|
|hublist_host|`hublist.te-home.net hublist.pwiam.com`|Space separated list of hublist servers the hub registers in.|
|hublist_port|`2501`|Port used to connect to all hublist servers in hublist_host.|
|hublist_send_minshare|`1`|Adds minimum share to hub description sent to hublists, higher value of min_share and min_share_use_hub is used.|
|hublist_send_listhost|`1`|Adds hublist host and port to registration data sent to each hublist.|
|timer_hublist_period|`21600`|Time in seconds between automatic hublist registrations, 0 disables automatic registration.|
|update_check_git|`0`|Checks for new development versions from Git instead of stable releases.|
|update_check_period|`43200`|Time in seconds between automatic update checks, 0 disables them. New version is announced in operator chat.|
|send_crash_report|`1`|Sends stack backtrace to Verlihub crash server over HTTPS after crash.|

## User limits

| Variable | Default | Description |
|----------|---------|-------------|
|max_users|`6000`|Maximum number of users in the hub, class 3 (operator) and above can always enter. With 0, only users with extra slots from max_extra_\* can enter and hubfull_message is shown to others.|
|max_users_passive|`-1`|Maximum number of passive users below class 3 (operator), -1 means no limit.|
|max_users_from_ip|`0`|Maximum number of online users of class 1 (registered) or lower from same IP address, 0 disables the limit.|
|max_extra_pings|`10`|Extra slots above max_users and zone limits for hublist pingers, class -1 (pinger).|
|max_extra_regs|`25`|Extra slots above max_users and zone limits for class 1 (registered).|
|max_extra_vips|`50`|Extra slots above max_users and zone limits for class 2 (VIP).|
|hubfull_message|*empty*|Text added to hub full message when max_users is 0. When empty, default text says the hub is for registered users only.|
|allow_same_user|`1`|When same user logs in again with nick that is online, 1 closes old connection and 0 refuses new one for classes up to max_class_same_user. Registered users always count as same user, guests count only with same IP address, share and MyINFO.|
|max_class_same_user|`0`|Maximum class whose new connection is refused when allow_same_user is 0.|

## Zones

Each zone has its own user limit, zones 1 to 3 by country code, zones 4 to 6 by IP range. Zone 0 is for all other users.

| Variable | Default | Description |
|----------|---------|-------------|
|cc_zone1|*empty*|Country codes that put users in zone 1, in uppercase and separated by colons, for example RU:UA:BY. Zone has its own user limit max_users1. Zone is set when user connects. Empty disables.|
|cc_zone2|*empty*|Same as cc_zone1, for zone 2 with user limit max_users2.|
|cc_zone3|*empty*|Same as cc_zone1, for zone 3 with user limit max_users3.|
|ip_zone4_min|*empty*|First IPv4 address of range that puts users in zone 4, with user limit max_users4. Works only together with ip_zone4_max. IP zones are checked after country zones.|
|ip_zone4_max|*empty*|Last IPv4 address of range for zone 4, see ip_zone4_min.|
|ip_zone5_min|*empty*|First IPv4 address of range that puts users in zone 5, with user limit max_users5. Works only together with ip_zone5_max.|
|ip_zone5_max|*empty*|Last IPv4 address of range for zone 5, see ip_zone5_min.|
|ip_zone6_min|*empty*|First IPv4 address of range that puts users in zone 6, with user limit max_users6. Works only together with ip_zone6_max.|
|ip_zone6_max|*empty*|Last IPv4 address of range for zone 6, see ip_zone6_min.|
|max_users0|`6000`|Maximum number of users that are not in any country or IP zone.|
|max_users1|`1000`|Maximum number of users in country zone 1, see cc_zone1.|
|max_users2|`1000`|Maximum number of users in country zone 2, see cc_zone2.|
|max_users3|`1000`|Maximum number of users in country zone 3, see cc_zone3.|
|max_users4|`1000`|Maximum number of users in IP zone 4, see ip_zone4_min and ip_zone4_max.|
|max_users5|`1000`|Maximum number of users in IP zone 5, see ip_zone5_min and ip_zone5_max.|
|max_users6|`1000`|Maximum number of users in IP zone 6, see ip_zone6_min and ip_zone6_max.|

## Share

| Variable | Default | Description |
|----------|---------|-------------|
|min_share|`0`|Minimum share in MiB for class 0 (guest), users who share less can not enter. It is also sent to hublists and pingers.|
|min_share_reg|`0`|Minimum share in MiB for class 1 (registered).|
|min_share_vip|`0`|Minimum share in MiB for class 2 (VIP).|
|min_share_ops|`0`|Minimum share in MiB for class 3 (operator), class 4 (cheef) and above have no share limits.|
|min_share_factor_passive|`1.0`|Multiplier for min_share\* and min_share_use_hub\* limits of passive users, for example 2 means passive users must share twice as much.|
|min_share_use_hub|`0`|Share in MiB that class 0 (guest) needs to search and download, users with less can enter but can not search or download. 0 disables it.|
|min_share_use_hub_reg|`0`|Share in MiB that class 1 (registered) needs to search and download, 0 disables it.|
|min_share_use_hub_vip|`0`|Share in MiB that class 2 (VIP) needs to search and download, 0 disables it.|
|max_share|`157286400`|Maximum share in MiB for class 0 (guest), users who share more can not enter. 0 means no limit.|
|max_share_reg|`157286400`|Maximum share in MiB for class 1 (registered), 0 means no limit.|
|max_share_vip|`157286400`|Maximum share in MiB for class 2 (VIP), 0 means no limit.|
|max_share_ops|`157286400`|Maximum share in MiB for class 3 (operator), 0 means no limit. Class 4 (cheef) and above have no share limits.|

## Search

| Variable | Default | Description |
|----------|---------|-------------|
|use_search_filter|`1`|Sends searches only to users who can answer them, skipping users without share, chat only users, pingers and the searcher, and sends short TTH searches to clients that support them. With 0, searches go to all users, passive searches to active users only.|
|filter_lan_requests|`0`|Refuses active connection requests between users with LAN addresses and users with public addresses.|
|search_number|`1`|Number of searches a user can make within search interval of their class (int_search\*), 0 disables the limit.|
|int_search|`32`|Search interval in seconds for active class 0 (guest) users, 0 disables it.|
|int_search_pas|`48`|Search interval in seconds for passive class 0 (guest) users, 0 disables it.|
|int_search_reg|`16`|Search interval in seconds for active class 1 (registered) users, 0 disables it.|
|int_search_reg_pas|`48`|Search interval in seconds for passive class 1 (registered) users, 0 disables it.|
|int_search_vip|`8`|Search interval in seconds for class 2 (VIP), 0 disables it.|
|int_search_op|`1`|Search interval in seconds for class 3 (operator) to class 5 (admin), 0 disables it. Class 10 (master) has no search interval.|
|min_search_chars|`4`|Minimum length of search text for users below class 3 (operator), TTH searches are not checked.|
|max_passive_sr|`25`|Maximum number of search results a passive user receives for one search, 0 means no limit.|
|delayed_search|`1`|Searches and passive search results wait in output buffer and are sent with next flush instead of right away, which lowers CPU usage.|

## Nicks and registration

| Variable | Default | Description |
|----------|---------|-------------|
|max_nick|`64`|Maximum nick length for unregistered users. It also sets nick column size when reglist table is created.|
|min_nick|`1`|Minimum nick length for unregistered users. A shorter nick is rejected at login.|
|nick_chars|*empty*|When not empty, unregistered users may only use these characters in their nick. Empty allows all characters except the ones no nick may have: space, `$`, `\|`, `<`, `>` and control characters (bytes 1 to 31 and 127).|
|nick_prefix|*empty*|Space separated list of nick prefixes, for example "[A] [AB]". When not empty, unregistered users must start their nick with one of them.|
|nick_prefix_nocase|`0`|When enabled, nick_prefix is compared case insensitively.|
|nick_prefix_cc|`0`|When enabled, users below class 1 (registered) must start their nick with their country code in brackets, for example [DE]. This applies only when the country is known.|
|nick_prefix_autoreg|*empty*|Nick prefix a user must have to register with +regme when autoreg_class is set. %[CC] is replaced with country code of user.|
|autoreg_class|`0`|Class given to users who register themselves with +regme command. 0 disables automatic registration and sends the request to operators instead. Values above 3 (operator) make +regme and +unregme fail.|
|autounreg_class|`0`|Users registered with this class or lower can unregister themselves with +unregme command. 0 disables it and sends the request to operators instead.|

## Login and passwords

| Variable | Default | Description |
|----------|---------|-------------|
|always_ask_password|`0`|Asks registered users for their password at login even when they are allowed to change it, as long as password is set.|
|default_password_encryption|`2`|How new passwords are stored: 0 = plain text, 1 = crypt with random salt, 2 = MD5.|
|password_min_len|`6`|Minimum password length for +passwd, +regme and password dialog.|
|pwd_tmpban|`60`|Seconds an IP address is temporarily banned after registered user enters wrong password or connects from wrong authorization IP.|
|wrongpass_message|*empty*|Custom reason for temporary ban after wrong password. Empty uses default text.|
|wrongpassword_report|`1`|Reports wrong password attempts of registered users to OpChat.|
|report_pass_reset|`0`|Reports to OpChat when operator resets password of user with !regpass without new password.|
|wrongauthip_report|`1`|Reports authorization IP mismatches to OpChat for registered users with this class or higher.|
|wrongip_message|`0`|Tells user when hub replaces wrong IP address in their connection or search request with their real IP address.|
|send_pass_request|`1`|When user must set their password at login, also opens password dialog in their client, and password entered there is set like with +passwd.|
|max_class_self_repass|`0`|Registered users with this class or higher can change their own password with +passwd at any time. 0 disables it.|
|int_login|`60`|Seconds after login during which same nick can not log in again, for users up to max_class_int_login. 0 disables it.|
|max_class_int_login|`2`|Maximum class that int_login applies to.|
|drop_invalid_key|`0`|Disconnects users whose client answers $Lock of the hub with invalid $Key.|
|timeout_key|`60`|Seconds the hub waits for $Key after it sends $Lock to new connection. 0 disables.|
|timeout_nick|`30`|Seconds the hub waits for $ValidateNick after $Key. 0 disables.|
|timeout_login|`600`|Seconds from connection until user must be fully logged in. 0 disables.|
|timeout_myinfo|`40`|Seconds the hub waits for $MyINFO after $ValidateNick. 0 disables.|
|timeout_setpass|`300`|Seconds a registered user has after login to set their password when they must set or change it, after that they are disconnected. 0 disables.|

## Chat

| Variable | Default | Description |
|----------|---------|-------------|
|max_chat_msg|`256`|Maximum number of characters in main chat message for users below class 2 (VIP). Longer message is rejected. With 0 these users can not write in main chat.|
|max_pm_msg|`1024`|Maximum number of characters in private message ($To) for users below class 2 (VIP). Longer message is rejected. 0 disables the check.|
|max_mcto_msg|`1024`|Maximum number of characters in $MCTo message for users below class 2 (VIP). Longer message is rejected. 0 disables the check.|
|max_chat_lines|`5`|Maximum number of lines in main chat message for users below class 2 (VIP). Message with more lines is rejected. With 0 these users can not write in main chat.|
|delayed_chat|`0`|When enabled, main chat messages to all users wait in output buffer and are sent with next flush instead of right away.|
|int_chat_ms|`1000`|Minimum delay in milliseconds between two main chat messages from users below class 2 (VIP). Message sent too early is rejected and the delay starts again. 0 disables the check.|
|chat_default_on|`1`|When disabled, users below class 3 (operator) do not receive main chat after login until they use +chat command.|
|mainchat_class|`0`|Minimum class that can write in main chat.|
|private_class|`0`|Minimum class that can send private messages ($To) and $MCTo messages.|
|chatonly_bypass_class|`3`|Users with this class or higher can download from users whose client is in chat only mode.|
|notify_gag_chats|`0`|When enabled, hub reports to operator chat when gagged user tries to write in main chat, $To or $MCTo.|
|clean_gags_cleanbans|`0`|When enabled, !cleanallban command also removes all main chat and private chat gags from temporary rights list.|

## Classes and rights

| Variable | Default | Description |
|----------|---------|-------------|
|classdif_reg|`2`|To register or change registered user, your class must be at least class of that user plus this value, same applies to new class you set. Class 10 (master) is not limited, valid values are 0 to 5.|
|classdif_kick|`0`|User can kick, drop or gag only users whose class plus this value is not higher than their own class.|
|classdif_rights|`0`|User can set rights and restrictions only for users whose class plus this value is not higher than their own class. Offline nick that is not registered counts as class 0.|
|classdif_pm|`10`|User can send private messages only to users whose class is not higher than their own class plus this value.|
|classdif_mcto|`10`|User can send $MCTo messages only to users whose class is not higher than their own class plus this value.|
|classdif_download|`10`|User can connect to download only from users whose class is not higher than their own class plus this value.|
|min_class_use_hub|`0`|Minimum class an active user needs to search and download. Lower classes get message that they must be registered with this class.|
|min_class_use_hub_passive|`0`|Minimum class a passive user needs to search and download. Lower classes get message that they must be registered with this class.|
|use_hub_msg_time|`0`|Minimum seconds between repeated messages that tell user they can not search or download because of their class or share. 0 sends the message every time.|
|min_class_register|`4`|Minimum class that can use !reg commands to register and manage users. Lower classes can use them only with temporary right, and class 3 (operator) is always needed.|
|min_class_redir|`4`|Minimum class that can redirect users with $OpForceMove and use !addredirect, !modredirect and !delredirect.|
|min_class_lstredir|`4`|Minimum class that can list custom redirects with !lstredirect.|
|min_class_bc|`4`|Minimum class that can send broadcast to all users with !bc or !broadcast.|
|min_class_bc_guests|`4`|Minimum class that can send broadcast to class 0 (guest) users with !guests.|
|min_class_bc_regs|`4`|Minimum class that can send broadcast to class 1 (registered) users with !regs.|
|min_class_bc_vips|`4`|Minimum class that can send broadcast to class 2 (VIP) users with !vips.|
|bc_reply|*empty*|Nick that gets private messages sent to hub security bot that are not commands. Every broadcast sets it to nick of sender, value disable turns this off.|
|plugin_mod_class|`5`|Minimum class that can use !plug commands and Lua script commands.|
|topic_mod_class|`4`|Minimum class that can change hub topic with !topic or $SetTopic.|
|oplist_class|`3`|Minimum class shown with operator key in user list. Single users can be changed with hide_keys and show_keys registration fields.|
|user_ip_class|`3`|Minimum class that gets IP addresses of all users with $UserIP and can use $UserIP and $WhoIP requests.|
|send_user_ip|`0`|Sends $UserIP to clients that support it. Users with user_ip_class or higher get IP addresses of all users, other users get only their own. Clients with $PortTest get their own address from it also when this is off, see [FAQ](Verlihub-FAQ's#what-is-porttest).|
|send_user_info|`1`|Sends users their own information in main chat after login.|

## Commands

| Variable | Default | Description |
|----------|---------|-------------|
|cmd_start_op|`+!/`|Characters that start operator commands for class 3 (operator) and higher. It can not be empty.|
|cmd_start_user|`+!/`|Characters that start user commands. It can not be empty.|
|unknown_cmd_chat|`0`|Passes unknown commands on as normal chat or private messages instead of replying that command is unknown.|
|disable_me_cmd|`0`|Disables +me command.|
|disable_regme_cmd|`0`|Disables +regme and +unregme commands.|
|disable_usr_cmds|`0`|Disables all user commands for everyone, who gets a message instead. Operator commands still work.|
|disable_report_cmd|`0`|Disables +report command.|
|dest_report_chat|`0`|Where +report reports go: 0 = OpChat, 1 = operators in main chat.|
|dest_regme_chat|`0`|Where +regme and +unregme requests go: 0 = OpChat, 1 = operators in main chat.|
|dest_drop_chat|`0`|Where drop notifications go when notify_kicks_to_all is -1: 0 = OpChat, 1 = operators in main chat.|

## Kicks and bans

| Variable | Default | Description |
|----------|---------|-------------|
|ban_bypass_class|`10`|Users with this class or higher skip nick, IP, range, host and prefix ban checks at login.|
|tban_kick|`300`|Seconds a kicked user is temporarily banned when kick reason gives no ban time. It is also the length of !vipgag and +vipgag.|
|tban_max|`2592000`|Longest ban time in seconds that can be given in kick reason. Longer times are cut to this value.|
|hide_all_kicks|`1`|Hides "is kicking because" chat message from all users.|
|notify_kicks_to_all|`-1`|-1 = only operator sees result of kicks, bans, drops and gags. 0 or higher = message about it goes to main chat for users with this class or higher.|
|ban_extra_message|*empty*|Extra text added to ban details that are shown to banned users, for example when they try to log in.|
|msg_replace_ban|*empty*|When operator kicks with reason that contains _BAN_ and optional time, that part of reason is replaced with this text in shown and saved reason. Empty keeps reason as it is.|

## Clones and reports

| Variable | Default | Description |
|----------|---------|-------------|
|clone_detect_count|`0`|New user is disconnected as clone when this many users with same IP address and same MyINFO are already online. 0 disables clone detection.|
|clone_detect_report|`1`|Reports detected clones to OpChat.|
|max_class_check_clone|`0`|Clone detection checks only users with this class or lower, both new user and users already online.|
|clone_det_tban_time|`1800`|Seconds the nick of detected clone is temporarily banned. 0 disables the ban.|
|clone_ip_tban_time|`0`|Seconds the IP address of detected clone is also temporarily banned, only when clone_det_tban_time is set. 0 disables it.|
|nullchars_report|`1`|Reports messages that contain NULL characters to OpChat. Connection is closed either way.|
|botinfo_report|`0`|Reports to OpChat when pinger enters the hub with $BotINFO.|
|report_dns_lookup|`0`|When dns_lookup is disabled, looks up host of user for reports to OpChat and adds it to report.|
|report_user_country|`1`|Adds country code of user after IP address in reports to OpChat.|
|hide_msg_badctm|`0`|Hides messages that tell users why their connection or search request was refused.|
|detect_ctmtohub|`1`|Detects connections from clients of other hubs that are tricked into connecting to this hub (CTM to hub DDoS), closes them and reports filtered count and exploited hubs to operator chat every minute. Connections to listen_ip6 are counted too. When disabled, these messages are treated as unknown commands.|

## Flood protection of same message

| Variable | Default | Description |
|----------|---------|-------------|
|max_flood_counter_pm|`5`|Users below class 3 (operator) who keep sending same private message ($To) are kicked when it comes value + 3 times in a row, and temporarily banned by IP for same_flood_ban_time seconds.|
|max_flood_counter_mcto|`5`|Users below class 3 (operator) who keep sending same $MCTo message are kicked when it comes value + 3 times in a row, and temporarily banned by IP for same_flood_ban_time seconds.|
|same_flood_ban_time|`900`|Time in seconds of temporary IP ban after same message flood kick in $To or $MCTo. 0 kicks without ban.|

## Flood protection per user

Each protocol command has period in seconds, limit of commands in that period and action when limit is reached.

| Variable | Default | Description |
|----------|---------|-------------|
|max_class_proto_flood|`2`|Highest class that is checked by protocol flood detection, both per user and from all users. Users with higher class are never checked.|
|proto_flood_report|`1`|When enabled, protocol flood detections and hub wide command locks and unlocks are reported to operator chat.|
|proto_flood_report_locked|`1`|When disabled, per user flood reports for main chat, $To, $MCTo, $Search and $RevConnectToMe are not sent while that command is locked by hub wide flood detection.|
|proto_flood_report_time|`600`|Minimum time in seconds between two reports of same protocol flood type from same user.|
|proto_flood_tban_time|`1800`|Time in seconds of temporary IP ban when protocol flood action is 3 (ban). 0 only disconnects the user.|
|int_flood_chat_period|`10`|Period in seconds for per user main chat flood detection. 0 disables the check.|
|int_flood_chat_limit|`5`|Maximum number of main chat messages a user may send within int_flood_chat_period seconds. 0 disables the check.|
|proto_flood_chat_action|`3`|Action when a user floods main chat: 0 = report only, 1 = skip message, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_mcto_period|`10`|Period in seconds for per user $MCTo flood detection. 0 disables the check.|
|int_flood_mcto_limit|`5`|Maximum number of $MCTo commands a user may send within int_flood_mcto_period seconds. 0 disables the check.|
|proto_flood_mcto_action|`3`|Action when a user floods $MCTo: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_to_period|`10`|Period in seconds for per user private message ($To) flood detection. Requests for direct private chat (CCPM) count as private messages. 0 disables the check.|
|int_flood_to_limit|`5`|Maximum number of $To commands and direct private chat requests a user may send within int_flood_to_period seconds. 0 disables the check.|
|proto_flood_to_action|`3`|Action when a user floods $To or direct private chat requests: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_myinfo_period|`60`|Period in seconds for per user $MyINFO flood detection. 0 disables the check.|
|int_flood_myinfo_limit|`20`|Maximum number of $MyINFO commands a user may send within int_flood_myinfo_period seconds. 0 disables the check.|
|proto_flood_myinfo_action|`3`|Action when a user floods $MyINFO: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_in_period|`60`|Period in seconds for per user $IN flood detection. 0 disables the check.|
|int_flood_in_limit|`20`|Maximum number of $IN commands a user may send within int_flood_in_period seconds. 0 disables the check.|
|proto_flood_in_action|`3`|Action when a user floods $IN: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_extjson_period|`60`|Period in seconds for per user $ExtJSON flood detection. 0 disables the check.|
|int_flood_extjson_limit|`20`|Maximum number of $ExtJSON commands a user may send within int_flood_extjson_period seconds. 0 disables the check.|
|proto_flood_extjson_action|`3`|Action when a user floods $ExtJSON: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_search_period|`60`|Period in seconds for per user search flood detection ($Search, $MSearch, $SA and $SP). 0 disables the check.|
|int_flood_search_limit|`30`|Maximum number of search commands ($Search, $MSearch, $SA and $SP) a user may send within int_flood_search_period seconds. 0 disables the check.|
|proto_flood_search_action|`3`|Action when a user floods search commands: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_sr_period|`30`|Period in seconds for per user $SR flood detection. 0 disables the check.|
|int_flood_sr_limit|`500`|Maximum number of $SR commands a user may send within int_flood_sr_period seconds. 0 disables the check.|
|proto_flood_sr_action|`3`|Action when a user floods $SR: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_ctm_period|`10`|Period in seconds for per user $ConnectToMe flood detection. 0 disables the check.|
|int_flood_ctm_limit|`300`|Maximum number of $ConnectToMe commands a user may send within int_flood_ctm_period seconds. 0 disables the check.|
|proto_flood_ctm_action|`3`|Action when a user floods $ConnectToMe: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_rctm_period|`10`|Period in seconds for per user $RevConnectToMe flood detection. 0 disables the check.|
|int_flood_rctm_limit|`300`|Maximum number of $RevConnectToMe commands a user may send within int_flood_rctm_period seconds. 0 disables the check.|
|proto_flood_rctm_action|`3`|Action when a user floods $RevConnectToMe: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_nicklist_period|`60`|Period in seconds for per user $GetNickList flood detection. 0 disables the check.|
|int_flood_nicklist_limit|`3`|Maximum number of $GetNickList commands a user may send within int_flood_nicklist_period seconds. 0 disables the check.|
|proto_flood_nicklist_action|`3`|Action when a user floods $GetNickList: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_getinfo_period|`10`|Period in seconds for per user $GetINFO flood detection. Only clients that send no $Supports or support NoGetINFO are checked. 0 disables the check.|
|int_flood_getinfo_limit|`200`|Maximum number of $GetINFO commands a user may send within int_flood_getinfo_period seconds. 0 disables the check.|
|proto_flood_getinfo_action|`3`|Action when a user floods $GetINFO: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_ping_period|`60`|Period in seconds for per user ping flood detection, ping is empty command "&#124;". Also used for $PortTest, $FDCX, $FDCXR, $FDCXT and $Avatar, each counted separately. 0 disables the check.|
|int_flood_ping_limit|`5`|Maximum number of pings (empty commands "&#124;") a user may send within int_flood_ping_period seconds. Same limit applies to $PortTest, $FDCX, $FDCXR, $FDCXT and $Avatar, each counted separately. 0 disables the check.|
|proto_flood_ping_action|`1`|Action when a user floods pings, $PortTest, $FDCX, $FDCXR, $FDCXT or $Avatar: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|
|int_flood_unknown_period|`30`|Period in seconds for per user flood detection of commands that hub does not know. 0 disables the check.|
|int_flood_unknown_limit|`10`|Maximum number of unknown commands a user may send within int_flood_unknown_period seconds. 0 disables the check.|
|proto_flood_unknown_action|`3`|Action when a user floods unknown commands: 0 = report only, 1 = skip command, 2 = disconnect, 3 = disconnect and temporarily ban by IP for proto_flood_tban_time seconds.|

## Flood protection from all users

Same as per user, but counted for all users together.

| Variable | Default | Description |
|----------|---------|-------------|
|int_flood_all_chat_period|`15`|Period in seconds for hub wide main chat flood detection. When all checked users together send more than int_flood_all_chat_limit messages in this period, main chat is locked for them until flood stops. 0 disables the check.|
|int_flood_all_chat_limit|`10`|Maximum number of main chat messages all checked users together may send within int_flood_all_chat_period seconds. 0 disables the check.|
|int_flood_all_mcto_period|`15`|Period in seconds for hub wide $MCTo flood detection. When all checked users together send more than int_flood_all_mcto_limit commands in this period, $MCTo is locked for them until flood stops. 0 disables the check.|
|int_flood_all_mcto_limit|`10`|Maximum number of $MCTo commands all checked users together may send within int_flood_all_mcto_period seconds. 0 disables the check.|
|int_flood_all_to_period|`15`|Period in seconds for hub wide private message ($To) flood detection. When all checked users together send more than int_flood_all_to_limit commands in this period, $To is locked for them until flood stops. Requests for direct private chat (CCPM) count as private messages. 0 disables the check.|
|int_flood_all_to_limit|`10`|Maximum number of private messages and direct private chat requests from all users together within int_flood_all_to_period seconds before more of them are blocked. It applies to users up to max_class_proto_flood, 0 disables it.|
|int_flood_all_search_period|`5`|Period in seconds for int_flood_all_search_limit, 0 disables the check.|
|int_flood_all_search_limit|`400`|Maximum number of searches from all users together within int_flood_all_search_period seconds before more searches are blocked. It counts passive $Search, $SA and $SP but not active $Search, and applies to users up to max_class_proto_flood. 0 disables it.|
|int_flood_all_rctm_period|`10`|Period in seconds for int_flood_all_rctm_limit, 0 disables the check.|
|int_flood_all_rctm_limit|`200`|Maximum number of $RevConnectToMe requests to same user from all users together within int_flood_all_rctm_period seconds before more requests to that user are blocked. It applies to users up to max_class_proto_flood, 0 disables it.|

## Protocol message length

| Variable | Default | Description |
|----------|---------|-------------|
|max_len_supports|`512`|Maximum length in bytes of $Supports command. Longer command disconnects the user. 0 disables the check.|
|max_len_version|`64`|Maximum length in bytes of $Version command. Longer command disconnects the user. 0 disables the check.|
|max_len_myinfo|`512`|Maximum length in bytes of $MyINFO command. Longer command disconnects the user. 0 disables the check.|
|max_len_in|`512`|Maximum length in bytes of $IN command. Longer command disconnects the user. 0 disables the check.|
|max_len_extjson|`1024`|Maximum length in bytes of $ExtJSON command. Longer command disconnects the user. 0 disables the check.|
|max_len_myhuburl|`128`|Maximum length in bytes of $MyHubURL command. Longer command disconnects the user. 0 disables the check.|
|max_len_search|`256`|Maximum length in bytes of $Search, $MSearch, $SA and $SP commands. Longer command disconnects the user. The value is also sent to clients in $SearchRule. 0 disables the check.|
|max_len_mynick|`128`|Maximum length in bytes of $MyNick command from a client that connects to the hub as if it were a user, see detect_ctmtohub. Longer command closes the connection.|
|max_len_lock|`256`|Maximum length in bytes of $Lock command from a client that connects to the hub as if it were a user, see detect_ctmtohub. Longer command closes the connection.|

## Tags and description

| Variable | Default | Description |
|----------|---------|-------------|
|show_tags|`1`|Shows client tags in descriptions in user list. 0 removes tag from MyINFO sent to all users.|
|tag_allow_none|`1`|Allows users without client tag. When 0, users without tag are disconnected, unless their class is tag_min_class_ignore or higher or they are pingers.|
|tag_allow_unknown|`1`|Allows clients that are not in client list. When 0, users with unknown client are disconnected.|
|tag_allow_passive|`1`|Allows users in passive mode. When 0, passive users are disconnected.|
|tag_allow_sock5|`1`|Allows users in SOCKS5 proxy mode. When 0, these users are disconnected.|
|tag_sum_hubs|`3`|Which parts of hub count H:X/Y/Z in tag are added up as open hubs: 1 = X only (guest), 2 = X+Y (guest and registered), 3 = X+Y+Z (guest, registered and operator). The sum is used by tag_max_hubs, tag_min_hubs and slots per hub ratio.|
|tag_min_class_ignore|`3`|Users with this class or higher are not checked for tags.|
|tag_min_version|`-1`|Minimum client version for clients that are not in client list. Known clients use limits from their client list entry. -1 disables.|
|tag_max_version|`-1`|Maximum client version for clients that are not in client list. Known clients use limits from their client list entry. -1 disables.|
|tag_min_hubs|`0`|Minimum number of open hubs, counted as set by tag_sum_hubs. Users with fewer hubs are disconnected. 0 disables.|
|tag_min_hubs_usr|`0`|Minimum number of hubs where user is guest, first number of H: in tag. Users with fewer are disconnected. 0 disables.|
|tag_min_hubs_reg|`0`|Minimum number of hubs where user is registered, second number of H: in tag. Checked only when tag contains this number. 0 disables.|
|tag_min_hubs_op|`0`|Minimum number of hubs where user is operator, third number of H: in tag. Checked only when tag contains this number. 0 disables.|
|tag_max_hubs|`0`|Maximum number of open hubs, counted as set by tag_sum_hubs. Users with more hubs are disconnected. 0 disables.|
|tag_min_hs_ratio|`0`|Minimum slots per hub ratio. Users with lower ratio are disconnected. When no hubs are counted, this hub counts as one. 0 disables.|
|tag_max_hs_ratio|`0`|Maximum slots per hub ratio. Users with higher ratio are disconnected. When no hubs are counted, this hub counts as one. 0 disables.|
|show_desc_len|`-1`|Maximum number of description characters shown to other users, only longer descriptions are cut. Tag is not touched, see show_tags. -1 means no limit.|
|desc_insert_mode|`0`|Inserts connection mode at start of user description: [A] for active, [P] for passive, [5] for SOCKS5, [?] for other. When desc_insert_vars is set, that text is inserted instead.|
|desc_insert_vars|*empty*|Text inserted at start of user description when desc_insert_mode is 1. It can use variables %[CLASS], %[CLASSNAME], %[MODE], %[CC], %[CN] and %[CITY].|
|show_email|`1`|Shows e-mail addresses of users in user list. 0 removes e-mail from MyINFO sent to all users.|
|show_speed|`1`|Shows connection speed of users in user list. 0 removes speed from MyINFO sent to all users and keeps only status byte.|

## Welcome messages

| Variable | Default | Description |
|----------|---------|-------------|
|msg_welcome_guest|*empty*|Message sent to main chat from hub security bot to all users with chat enabled when user with class 0 (guest) logs in. It can use variables %[NICK], %[CC], %[CN] and %[CITY]. Empty disables.|
|msg_welcome_reg|*empty*|Same as msg_welcome_guest, for users with class 1 (registered).|
|msg_welcome_vip|*empty*|Same as msg_welcome_guest, for users with class 2 (VIP).|
|msg_welcome_op|*empty*|Same as msg_welcome_guest, for users with class 3 (operator).|
|msg_welcome_cheef|*empty*|Same as msg_welcome_guest, for users with class 4 (cheef).|
|msg_welcome_admin|*empty*|Same as msg_welcome_guest, for users with class 5 (admin).|
|msg_welcome_master|*empty*|Same as msg_welcome_guest, for users with class 10 (master).|

## GeoIP

MaxMind database folder is mmdb_path in dbconfig.

| Variable | Default | Description |
|----------|---------|-------------|
|mmdb_names_lang|*empty*|Language code for country and city names from MaxMindDB, for example ru or de. Empty uses English, which is also used when name is missing in chosen language.|
|mmdb_conv_depth|`2`|How country and city names from MaxMindDB are converted: 0 = no conversion, names stay UTF-8, 1 = convert from UTF-8 to hub_encoding, 2 = transliterate to Latin ASCII first, then convert to hub_encoding.|
|mmdb_cache|`1`|Keeps MaxMindDB lookup results per IP address in memory, at most 100000 entries.|
|mmdb_cache_mins|`60`|Minutes after lookup before entry is removed from MaxMindDB cache, checked every minute. 0 keeps entries until cache is full.|

## Logging and lookups

| Variable | Default | Description |
|----------|---------|-------------|
|log_level|`0`|Detail level of hub log output. Only messages with this level or lower are written, so higher values log more, which can slow down the hub.|
|dns_lookup|`0`|Looks up host name of every connecting user. Lookup runs on worker threads when they are available.|

## Caches and timers

| Variable | Default | Description |
|----------|---------|-------------|
|use_reglist_cache|`1`|Keeps list of registered nicks in memory, so database is queried only for nicks that are registered. When external application changes reglist table, cache is refreshed by reload command or timer_reloadcfg_period.|
|use_penlist_cache|`1`|Same as use_reglist_cache, but for nicks in penalty list, which holds temporary rights.|
|use_banlist_cache|`1`|Keeps all bans in memory, so ban check on login runs without database query. Cache is reloaded in background by reload command and timer_reloadcfg_period.|
|timer_reloadcfg_period|`300`|Seconds between automatic reloads of configuration, registered user and penalty caches and ban cache from database. It also checks TLS certificate for changes. 0 disables.|
|int_myinfo|`60`|Minimum seconds between MyINFO updates of user that are sent to all users. Newer MyINFO that comes too soon is held and sent when interval is over.|
|int_nicklist|`60`|Users below class 3 (operator) can request nick list once in this many seconds, other requests are ignored.|
|delayed_myinfo|`1`|MyINFO, Quit and similar user list updates to all users wait in output buffer and are sent with next flush every second, instead of right away.|
|delayed_ping|`60`|Interval in seconds for sending empty message to every logged in user to detect frozen connections. 0 disables.|

## Compression and protocol extensions

| Variable | Default | Description |
|----------|---------|-------------|
|disable_zlib|`1`|Disables zlib compression of data sent to clients that support ZPipe0. Set to 0 to enable it.|
|zlib_compress_level|`-1`|Level of zlib compression: -1 = default level of zlib (6), 1 = fastest, 9 = best compression. 0 works as 1, values below -1 work as -1, values above 9 work as 9.|
|zlib_min_len|`300`|Minimum size in bytes of outgoing data before it is compressed with zlib.|
|disable_extjson|`1`|Disables ExtJSON2 support. Hub does not announce it and does not forward $ExtJSON messages to other users.|
|disable_fdcx|`0`|Disables FDCX support. Hub does not announce it and does not send FDCX wallet addresses of users, $FDCX from clients is an unknown command. A change applies to new logins, users already online keep what they agreed at login until they reconnect.|
|fdcx_address|*empty*|FDCX mainnet address of the hub itself (starts with `fdcx1`), users with FDCX can send tips to it. A change goes to them at once, empty, invalid or testnet address removes it. See [FAQ](Verlihub-FAQ's).|
|fdcx_mention|`5`|Tip to `fdcx_address` of at least this many whole FDCX is announced by the security bot in main chat once the explorer confirms it. `0` announces nothing and never asks the explorer.|
|disable_ccpm|`0`|Disables direct private chat between clients (CCPM). Hub does not announce it and does not pass requests for it, clients send private messages through the hub. Requests are refused at once after a change, the hub announces the change to users at their next login. Channels that are already open stay until clients close them.|
|disable_avatar|`0`|Disables Avatar support. Hub does not announce it and does not send avatar hashes of users or its own avatar from `hub_icon_url`, $Avatar from clients is an unknown command. Clients get avatar pictures from each other, the hub passes only their hashes. A change applies to new logins, users already online keep what they agreed at login until they reconnect.|

## Advanced network

Change these only when you know what they do.

| Variable | Default | Description |
|----------|---------|-------------|
|adv_timer_conn_period|`4`|Seconds in which timer of every connection runs once. It handles timeouts and other connection checks, connections are spread over the period, values below 1 count as 1.|
|adv_timer_serv_period|`1`|Seconds between runs of hub timer, which flushes user buffers, updates system load status and does other periodic tasks. 0 runs it on every main loop step.|
|adv_min_frequency|`0.3`|Lowest healthy main loop frequency in steps per second. When mean frequency falls below 120, 100, 80 or 50 percent of this value, system load status rises to progressive, capacity, recovery or system down.|
|adv_step_delay|`50`|Milliseconds the main loop sleeps between steps. Hub wakes up early when worker threads have results. Applied live.|
|adv_no_conn_delay|`50`|Microseconds to sleep when connection poll finds no socket activity, and between retries of accepting new connection.|
|adv_no_read_try|`100`|Number of times reading from socket is retried when system says to try again.|
|adv_no_read_delay|`5`|Microseconds to sleep between read retries set by adv_no_read_try.|
|adv_conn_choose_timeout|`10`|Milliseconds the connection poll waits for socket activity in each main loop step.|
|adv_conn_accept_num|`100`|Maximum number of new connections accepted on one listening port in one main loop step. Also used as listen backlog when port is opened on hub start.|
|adv_conn_accept_try|`10`|Number of times accepting new connection is retried when system says to try again, with adv_no_conn_delay between retries.|
|adv_conn_accept_ip|`10`|Maximum number of connections from same IP address that did not finish login. When new connection exceeds the limit, oldest of them is closed, so new attempt always gets in. Users that are online don't count, users behind external TLS proxy count by their own IP address. Raise it for many users behind one NAT address, 0 disables the limit.|
|adv_worker_threads|`2`|Number of worker threads for background jobs such as host name lookups. 0 uses number of CPU cores. Applied on hub start.|
|adv_http_threads|`2`|Number of threads for HTTP requests of scripts, see VH:HTTPGet. More threads let more requests run at once, so slow servers or requests waiting to retry don't hold up others. 0 uses number of CPU cores. Applied on hub start.|
|adv_enable_profiler|`0`|Measure time of hub work and CPU time of threads, shown by `!procinfo`, see [Profiler](Command-List#profiler). Costs little CPU, enable it when needed.|
|adv_max_upload_kbps|`131072`|When total hub upload over last minute is higher than this value in KiB/s, hub load level is set to progressive. 0 disables the check.|
|adv_max_outbuf_size|`1048576`|Maximum size in bytes of unsent output data for one connection. User whose buffer grows beyond this is disconnected as too slow, one single bigger message is still allowed. Applies to new connections.|
|adv_max_outfill_size|`786432`|When unsent output data of connection reaches this size in bytes, hub stops reading input from that connection until buffer is sent.|
|adv_max_unblock_size|`524288`|When unsent output data of blocked connection drops below this size in bytes, hub reads input from that connection again.|
|adv_max_message_size|`10240`|Maximum length in bytes of one incoming protocol message. Connection that sends longer message is closed.|

Lua plugin
==================

Variables of configuration file `pi_lua`, for example `!set [pi_lua] err_class 3`, or with `!lualog` and `!luaerr`. Changes apply at once.

| Variable | Default | Description |
|----------|---------|-------------|
|err_class|`3`|Minimum class that gets Lua script errors as private message. Set with !luaerr command.|
|log_level|`1`|Reports Lua script errors: 0 = errors are not reported, other value = errors are sent as private message from operator chat to users with class err_class or higher and written to error log. Set with !lualog command.|
