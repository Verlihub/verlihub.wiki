Connection types limit open slots and upload limit of users by their connection, as they are in Verlihub 2.0.0.0.

How it works
==================

  * Connection type of user is the speed field of MyINFO without its last character, for example `DSL` or `100`.
  * Hub looks for connection type with exactly that name. When none matches, type named `default` is used.
  * Slots and upload limit are read from client tag, for example `<++ V:0.871,M:A,H:1/0/0,S:5,L:100>` has 5 slots and upload limit 100.
  * Upload limits are checked only when tag contains limit `L:`.
  * Users with class `tag_min_class_ignore` or higher, by default operators, and pingers are not checked. See [Tags and description](Variable-List#tags-and-description) for other tag checks.

User who breaks a rule is disconnected with message that tells the limit.

Commands
==================

All commands need admin.

| Command | Description |
|---------|-------------|
|!lstconntype|List connection types and their limits|
|!addconntype &lt;type&gt; [parameters]|Add connection type|
|!modconntype &lt;type&gt; &lt;parameters&gt;|Modify connection type|
|!delconntype &lt;type&gt;|Remove connection type|
|!hconntype|Help for connection types|

| Parameter | Default | Description |
|-----------|---------|-------------|
|-d &lt;"description"&gt;|`no description`|Description|
|-s &lt;slots&gt;|`0`|Minimum open slots, 0 for no limit|
|-S &lt;slots&gt;|`0`|Maximum open slots, 0 for no limit|
|-l &lt;limit&gt;|`-1`|Minimum upload limit, -1 for no limit|
|-ls &lt;ratio&gt;|`-1`|Minimum upload limit per slot, -1 for no limit|

Connection types are kept in database table `conn_types`. Changes made with commands are used at once, changes made directly in the table after `!reload`. Connection type of user is found again on every MyINFO, so new limits and speed changes apply without reconnect.

Default types
==================

New hub has these types, all without limits:

| Type | Description |
|------|-------------|
|default|Used for users whose type is not in the list|
|28.8Kbps, 33.6Kbps, 56Kbps, Modem, ISDN, Cable, DSL, Satellite, Microwave, Wireless, LAN(T1), LAN(T3)|Old style connection names|
|0.005, 0.01, 0.02, 0.05, 0.1, 0.2, 0.5, 1, 2, 5, 10, 20, 50, 100, 1000|New style connection speeds in Mbit/s|

Example
==================

At least 2 and at most 50 slots for users whose type is not in the list:

    !modconntype default -s 2 -S 50

At least 3 slots for users with 100 Mbit/s:

    !modconntype 100 -s 3
