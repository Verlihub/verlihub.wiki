Users, classes and registered accounts, as they are in Verlihub 2.0.0.0. All commands are on [Command List](Command-List), all variables on [Variable List](Variable-List).

Classes
==================

Higher class has more rights. Every class can use commands of lower classes.

| Class | Name | Description |
|-------|------|-------------|
|-1|Pinger|Hublist pinger, only reads hub information|
|0|Guest|Unregistered user|
|1|Registered|Registered user|
|2|VIP|Registered user with more rights, for example VIP commands with `!maykick` right|
|3|Operator|Operator, has operator key and operator commands|
|4|Cheef|Operator who registers users and sends broadcasts by default|
|5|Admin|Administrator, changes hub configuration|
|10|Master|Hub owner, all rights|

Many class limits are in configuration, see [Classes and rights](Variable-List#classes-and-rights).

Registration
==================

## By operators

    !regnew <nick> [class=1] [password]

Registering needs class from `min_class_register`, by default cheef, or operator with `!mayreg` right. You can register and change accounts up to your class minus `classdif_reg`, by default 2, so cheef registers up to VIP. Master can change all accounts. Other registration commands, like `!regpass`, `!regclass`, `!regdel` and `!regset`, follow the same rule.

When account is created without password, user must set it with `+passwd <password>` after next login, within `timeout_setpass` seconds, else user is disconnected. With `send_pass_request` the client also opens password dialog.

## By users

    +regme [password]

  * When `autoreg_class` is 1, 2 or 3, user is registered at once with that class. Password must be at least `password_min_len` characters, nick must start with `nick_prefix_autoreg` when it is set, and share must be at least `min_share_reg`, `min_share_vip` or `min_share_ops` of that class.
  * When `autoreg_class` is 0, request is sent to operators, with password when given.
  * `disable_regme_cmd` turns the command off.

    +unregme

Removes own account at once when its class is not higher than `autounreg_class`, else sends request to operators.

Passwords
==================

  * `+passwd <password>` works only when password must be set, after `!regnew` or `!regpass` without password. Users with class `max_class_self_repass` or higher can always change their own password.
  * Password must be at least `password_min_len` characters.
  * New passwords are stored with `default_password_encryption`: 0 = plain text, 1 = classic DES crypt, 2 = MD5.
  * Wrong password closes the connection with `wrongpass_message` and bans IP for `pwd_tmpban` seconds, operators are told when `wrongpassword_report` is enabled. Account gets `error_last`, `error_cnt` and `error_ip`.
  * `always_ask_password` asks password also from account that must set new one.

Variables are in [Login and passwords](Variable-List#login-and-passwords).

Account fields
==================

Registered accounts are in database table `reglist`. `!reginfo <nick>` shows them, `!regset <nick> <field> <value>` changes them. Fields `class`, `class_protect` and `class_hidekick` are changed only with `!regclass`, `!regprotect` and `!reghidekick`, master can change all.

| Field | Description |
|-------|-------------|
|nick|Nick of account|
|class|Class of account|
|class_protect|User can not be kicked by this class and lower|
|class_hidekick|Kicks of user are hidden from this class and lower|
|hide_kick|User does not see kick messages|
|hide_keys|Operator key of user is hidden|
|show_keys|Operator key of user is shown also below `oplist_class`|
|hide_share|Share of user is hidden from others and from total share|
|hide_chat|User does not see main chat|
|hide_ctmmsg|User does not see messages about refused connection requests|
|reg_date|Time of registration, Unix time|
|reg_op|Nick of operator who registered account|
|pwd_change|1 = user can set password with `+passwd`|
|pwd_crypt|Password encryption: 0 = plain text, 1 = DES crypt, 2 = MD5|
|login_pwd|Password, encrypted by pwd_crypt|
|login_last|Time of last login, Unix time|
|logout_last|Time of last logout, Unix time|
|login_cnt|Number of logins|
|login_ip|IP address of last login|
|error_last|Time of last login error, Unix time|
|error_cnt|Number of login errors|
|error_ip|IP address of last login error|
|enabled|0 = account is disabled, user logs in as guest without password|
|note_op|Note of operators|
|note_usr|Note of user|
|auth_ip|User can log in only from this IP address, other address gets IP ban for `pwd_tmpban` seconds|
|alternate_ip|Second IP address that user may give in search and connection requests|
|fake_ip|IP address that hub uses for user instead of real one|

Rights between classes
==================

| Variable | Default | Rule |
|----------|---------|------|
|classdif_reg|`2`|Register and change accounts up to own class minus this value|
|classdif_kick|`0`|Kick, drop and gag users whose class plus this value is not higher than own class|
|classdif_rights|`0`|Set rights and restrictions of users whose class plus this value is not higher than own class|
|classdif_pm|`10`|Private messages to users whose class is not higher than own class plus this value|
|classdif_mcto|`10`|$MCTo messages, same as classdif_pm|
|classdif_download|`10`|Download from users whose class is not higher than own class plus this value|

Protection from kicks is set permanently with `!regprotect <nick> <class>`, or until logout with `!protect <nick> <class>`. `!class <nick> <class>` changes class of online user until logout.

Temporary rights and restrictions
==================

Operators give or take rights for some time, default 7 days, for example `!gag`, `!nopm`, `!nodl`, `!nosearch`, `!maykick`, `!mayreg` and `!mayopchat`. They work for offline nicks too and are kept in database. See [Rights](Rights).

Nicks
==================

No nick, also no registered one, may have space, `$`, `|`, `<`, `>` or a control character (bytes 1 to 31 and 127). Bytes above 127 are letters of the hub codepage and are allowed.

Rules for nicks of unregistered users:

  * Length from `min_nick` to `max_nick` characters.
  * Only characters from `nick_chars` when it's set.
  * Nick must start with one of prefixes in `nick_prefix` when it's set, `nick_prefix_nocase` ignores case.
  * Nick must not start with `[OP]`.

Nick that is already online is refused, unless it comes from same IP address. Variables are in [Nicks and registration](Variable-List#nicks-and-registration).
