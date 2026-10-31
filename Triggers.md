File triggers, as they are in Verlihub 2.0.0.0. File trigger is a command that sends text from file or from database to user or to all users. It can also run on login, on help command or by timer.

Default triggers of new hub are `+motd`, `+rules`, `+faq` and `+help_<class>` help files. Triggers are kept in database table `file_trigger`, `!reload` reads changes made directly in the table.

Commands
==================

All commands need admin.

| Command | Description |
|---------|-------------|
|!lsttrigger|List triggers|
|!addtrigger &lt;trigger&gt; &lt;parameters&gt;|Add trigger|
|!modtrigger &lt;trigger&gt; &lt;parameters&gt;|Modify trigger|
|!deltrigger &lt;trigger&gt;|Remove trigger|
|!gettrigger &lt;trigger&gt;|Show full trigger definition|
|!htrigger|Help with flags and variables|

| Parameter | Description |
|-----------|-------------|
|&lt;trigger&gt;|Command that runs the trigger, with its prefix, for example `+rules`. Case of letters does not matter when users type it|
|-d &lt;"definition"&gt;|File path, or text itself with flag 16. Use quotes when it contains spaces, text in quotes can not contain quotes. `%[CFG]` is configuration folder|
|-h &lt;"description"&gt;|Description for operators|
|-f &lt;flags&gt;|Sum of flags below|
|-n [nick]|Sender nick, empty is hub security|
|-c &lt;class&gt;|Minimum class of users, default 0|
|-C &lt;class&gt;|Maximum class of users, default 10|
|-t &lt;time&gt;|Run trigger by timer every given time, for example `30m`, see [time units](Command-List#time-units)|

File path must be in configuration folder. Users with class below operator can not run timed triggers by command.

Flags
==================

| Flag | Description |
|------|-------------|
|0|Send to main chat of user who runs it|
|1|Execute command, functionality removed|
|2|Send as private message|
|4|Run when user logs in|
|8|Run on `+help` or `!help`|
|16|Definition is the text itself, not file path|
|32|Replace variables|
|64|Send to all users in class range|

Sum the flags, for example `-f 6` sends private message on login (2 + 4), `-f 116` sends text from definition with variables to all users in class range on login (4 + 16 + 32 + 64). Timed trigger has no user that runs it, so it needs flag 64 to send anything.

Variables
==================

With flag 32, these variables in text are replaced:

| Variable | Value |
|----------|-------|
|%[PARALL]|All parameters after trigger command|
|%[PAR1]|First parameter|
|%[END1]|Trigger command with all parameters|
|%[NICK]|Nick of user|
|%[CLASS]|Class number of user|
|%[CLASSNAME]|Class name of user|
|%[CC]|Country code of user|
|%[CN]|Country name of user|
|%[CITY]|City of user|
|%[IP]|IP address of user|
|%[HOST]|Host name of user|
|%[TLS]|TLS version of user connection to hub|
|%[CLI_TLS]|TLS support of user client to client connections|
|%[CLI_NAT]|NAT traversal support of user client to client connections|
|%[MODE]|Active or passive|
|%[SHARE]|Share of user|
|%[SHARE_EXACT]|Exact share of user in bytes|
|%[USERS]|Online users|
|%[USERS_ACTIVE]|Online active users|
|%[USERS_PASSIVE]|Online passive users|
|%[USERSPEAK]|Peak of online users|
|%[UPTIME]|Hub uptime|
|%[VERSION]|Hub version|
|%[HUBNAME]|Hub name|
|%[HUBTOPIC]|Hub topic|
|%[HUBDESC]|Hub description|
|%[TOTAL_SHARE]|Total share|
|%[SHAREPEAK]|Peak of total share|
|%[ss]|Current second, 2 digits|
|%[mm]|Current minute, 2 digits|
|%[HH]|Current hour, 2 digits|
|%[DD]|Current day, 2 digits|
|%[MM]|Current month, 2 digits|
|%[YY]|Current year, 4 digits|

User variables are not replaced in timed triggers. Also without flag 32:

  * `%[CFG]` and `%[CC]` are replaced in file path, so `-d "%[CFG]/motd_%[CC]"` sends file of user country.
  * `%[PAR1]` and `%[NICK]` are replaced in sender nick.

Examples
==================

Hub rules in private message:

    !modtrigger +rules -f 2

Own command with text from definition:

    !addtrigger +site -d "Our site is https://example.com" -f 16

Message to all users every hour:

    !addtrigger +hourly -d "Hub %[HUBNAME] has %[USERS] users." -f 112 -t 1h
