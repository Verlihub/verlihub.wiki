Broadcasts, welcome messages, chat limits and file triggers, as they are in Verlihub 2.0.0.0.

Broadcasts
==================

Broadcast is sent as private message from hub security to every user in class range.

| Command | Sends to | Who can send |
|---------|----------|--------------|
|!broadcast &lt;message&gt;|All users. Same as `!bc`|`min_class_bc`, by default cheef|
|!ccbroadcast &lt;:CC:CC:&gt; &lt;message&gt;|All users with these country codes. Same as `!ccbc`|`min_class_bc`|
|!guests &lt;message&gt;|Guests, class 0|`min_class_bc_guests`, by default cheef|
|!regs &lt;message&gt;|Registered users, class 1|`min_class_bc_regs`, by default cheef|
|!vips &lt;message&gt;|VIPs, class 2|`min_class_bc_vips`, by default cheef|
|!ops &lt;message&gt;|Operators and higher, class 3 to 10|Operator|
|!cheefs &lt;message&gt;|Cheefs and higher, class 4 to 10|Cheef|
|!admins &lt;message&gt;|Admins and higher, class 5 to 10|Admin|
|!masters &lt;message&gt;|Masters, class 10|Master|

These variables in message are replaced for each user that gets it:

| Variable | Value |
|----------|-------|
|%[NICK]|Nick|
|%[CLASS]|Class number|
|%[CC]|Country code|
|%[CN]|Country name|
|%[CITY]|City|
|%[IP]|IP address|
|%[HOST]|Host name|

Example:

    !ccbroadcast :PL:SE:US: Hello %[NICK], hub restarts in 5 minutes.

Welcome messages
==================

When user logs in, message of their class is sent to main chat of all users that have chat enabled. Empty message is not sent.

| Variable | Class |
|----------|-------|
|msg_welcome_guest|0|
|msg_welcome_reg|1|
|msg_welcome_vip|2|
|msg_welcome_op|3|
|msg_welcome_cheef|4|
|msg_welcome_admin|5|
|msg_welcome_master|10|

Variables `%[NICK]`, `%[CC]`, `%[CN]` and `%[CITY]` are replaced with data of user who logs in, `%[nick]` works same as `%[NICK]`. Example:

    !set msg_welcome_op Operator %[NICK] from %[CN] is here.

Hub information message
==================

Hub sends information about itself, its version, uptime, users and status to users:

| Variable | Default | Description |
|----------|---------|-------------|
|host_header|`1`|0 = never, 1 = on login, 2 = on connection|
|extended_welcome_message|`1`|1 = each value on its own line, 0 = all in one line|
|hub_version_special|*empty*|Extra text added to the message|

Main chat
==================

Users write to main chat when their class is at least `mainchat_class`. `+chat` and `+nochat` turn main chat on and off for user, `chat_default_on` sets it for new users. Limits of length, lines and speed of messages are in [Chat](Variable-List#chat), flood protection in [Flood protection per user](Variable-List#flood-protection-per-user).

Other texts
==================

| Variable | Description |
|----------|-------------|
|hubfull_message|Shown when hub is full|
|wrongpass_message|Reason of temporary ban after wrong password|
|ban_extra_message|Added to ban details that banned user sees|
|msg_replace_ban|Replaces `_ban_` with time in kick reason, empty keeps reason as it is|

See [Variable List](Variable-List) for all of them.

File triggers
==================

Commands that send text from file or database are on [Triggers](Triggers) page.
