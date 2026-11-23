All methods that the Lua plugin gives to scripts, as they are in Verlihub 2.0.0.0 with Lua plugin 1.9.0.0. Events that the hub calls in scripts are on the [Lua Events](API-Lua-Events) page.

Methods are in the global `VH` table and are always called with a colon, for example `VH:SendToUser(data, nick)`. The colon passes the `VH` table as hidden first argument, a call with a dot reads every argument one place wrong.

Most methods return two values: `true` and a result or nil on success, `false` and nil or an error text on failure. Each method says what it returns. The error texts are:

| Text | Meaning |
|------|---------|
| Wrong parameters | an argument has the wrong type or a value that is not allowed |
| Empty parameter | a string argument that must have a value is empty |
| Invalid class number | a class is not one of the allowed classes |
| Call error | the hub could not do it, for example the user is not found or the change was refused |
| Error getting server | the hub is not available |
| Error getting plugin | the Lua plugin is not available |
| Error getting Lua | the calling script is not found in the Lua plugin |
| Query is not ready | the Lua plugin has no database query object |

Some methods have their own texts, for example "User not found" or "Bot not found". When a method gets too few arguments, it raises a Lua error, which stops the script function unless it is called with `pcall`.

Classes are: -1 = pinger, 0 = guest, 1 = registered, 2 = VIP, 3 = operator, 4 = cheef, 5 = admin, 10 = master. Methods that take a class allow only these numbers.

Messages
==================

Send protocol data, chat and private messages.

## VH:SendToUser

Sends protocol data to one online user. A pipe is added at the end unless the data already ends with one, so the data can also hold several commands separated by pipes.

    ok, err = VH:SendToUser(data, nick, [delay])

| Parameter | Description |
|-----------|-------------|
| data | string, data to send, must not be empty |
| nick | string, nick of an online user with a real connection, bots do not work |
| delay | optional, number, 1 or more keeps the data in the user's send buffer to go out with the next flush, 0 or less sends it at once, default 0 |

Returns: true and nil on success. False and "Wrong parameters" when data or nick is not a string or delay is given but is not a number, false and "Empty parameter" when data or nick is empty, false and "Call error" when the user is not found or is a bot. Fewer than 2 arguments raise a Lua error.

    VH:SendToUser("<Bot> Hello", "SomeNick")

## VH:SendDataToUser

Same as [VH:SendToUser](#vhsendtouser).

## VH:SendRawToUser

Sends data to one online user like [VH:SendToUser](#vhsendtouser), but reads the data with its full length, so it can hold zero bytes. A pipe is added at the end unless the data already ends with one.

    ok, err = VH:SendRawToUser(data, nick, [delay])

| Parameter | Description |
|-----------|-------------|
| data | string, data to send, may contain zero bytes, must not be empty |
| nick | string, nick of an online user with a real connection, bots do not work |
| delay | optional, number, 1 or more keeps the data in the user's send buffer to go out with the next flush, 0 or less sends it at once, default 0 |

Returns: true and nil on success. False and "Wrong parameters" when data or nick is not a string or delay is given but is not a number, false and "Empty parameter" when data or nick is empty, false and "Call error" when the user is not found or is a bot. Fewer than 2 arguments raise a Lua error.

## VH:SendToClass

Sends protocol data to all online users whose class is between min_class and max_class, both included. Bots are skipped. A pipe is added at the end unless the data already ends with one.

    ok, err = VH:SendToClass(data, [min_class], [max_class], [delay])

| Parameter | Description |
|-----------|-------------|
| data | string, data to send, must not be empty |
| min_class | optional, number, lowest class that receives the data, default 0 |
| max_class | optional, number, highest class that receives the data, default 10 |
| delay | optional, number, 1 or more keeps the data in each send buffer to go out with the next flush, 0 or less sends it at once, default 0 |

Valid classes are -1 to 5 and 10.

Returns: true and nil on success. False and "Wrong parameters" when data is not a string or a given optional argument is not a number, false and "Empty parameter" when data is empty, false and "Invalid class number" when a class is not valid, false and "Call error" when min_class is higher than max_class. Without arguments the call raises a Lua error.

    VH:SendToClass("<Bot> Hello operators", 3, 10)

## VH:SendDataToAll

Same as [VH:SendToClass](#vhsendtoclass).

## VH:SendToAll

Sends protocol data to all online users. Bots are skipped. A pipe is added at the end unless the data already ends with one.

    ok, err = VH:SendToAll(data, [delay])

| Parameter | Description |
|-----------|-------------|
| data | string, data to send, must not be empty |
| delay | optional, number, 1 or more keeps the data in each send buffer to go out with the next flush, 0 or less sends it at once, default 0 |

Returns: true and nil on success. False and "Wrong parameters" when data is not a string or delay is given but is not a number, false and "Empty parameter" when data is empty. Without arguments the call raises a Lua error.

## VH:SendToActive

Sends protocol data to all online users in active mode. A user is active when the mode in the MyINFO tag is A, users without tag or with passive, SOCKS5 or other mode are passive. A pipe is added at the end unless the data already ends with one.

    ok, err = VH:SendToActive(data, [delay])

| Parameter | Description |
|-----------|-------------|
| data | string, data to send, must not be empty |
| delay | optional, number, 1 or more keeps the data in each send buffer to go out with the next flush, 0 or less sends it at once, default 0 |

Returns: true and nil on success. False and "Wrong parameters" when data is not a string or delay is given but is not a number, false and "Empty parameter" when data is empty. Without arguments the call raises a Lua error.

## VH:SendToActiveClass

Sends protocol data to all online users in active mode whose class is between min_class and max_class, both included. A pipe is added at the end unless the data already ends with one.

    ok, err = VH:SendToActiveClass(data, [min_class], [max_class], [delay])

| Parameter | Description |
|-----------|-------------|
| data | string, data to send, must not be empty |
| min_class | optional, number, lowest class that receives the data, default 0 |
| max_class | optional, number, highest class that receives the data, default 10 |
| delay | optional, number, 1 or more keeps the data in each send buffer to go out with the next flush, 0 or less sends it at once, default 0 |

Valid classes are -1 to 5 and 10.

Returns: true and nil on success. False and "Wrong parameters" when data is not a string or a given optional argument is not a number, false and "Empty parameter" when data is empty, false and "Invalid class number" when a class is not valid, false and "Call error" when min_class is higher than max_class. Without arguments the call raises a Lua error.

## VH:SendToPassive

Sends protocol data to all online users in passive mode. Users without tag or with passive, SOCKS5 or other mode in their MyINFO tag are passive. A pipe is added at the end unless the data already ends with one.

    ok, err = VH:SendToPassive(data, [delay])

| Parameter | Description |
|-----------|-------------|
| data | string, data to send, must not be empty |
| delay | optional, number, 1 or more keeps the data in each send buffer to go out with the next flush, 0 or less sends it at once, default 0 |

Returns: true and nil on success. False and "Wrong parameters" when data is not a string or delay is given but is not a number, false and "Empty parameter" when data is empty. Without arguments the call raises a Lua error.

## VH:SendToPassiveClass

Sends protocol data to all online users in passive mode whose class is between min_class and max_class, both included. A pipe is added at the end unless the data already ends with one.

    ok, err = VH:SendToPassiveClass(data, [min_class], [max_class], [delay])

| Parameter | Description |
|-----------|-------------|
| data | string, data to send, must not be empty |
| min_class | optional, number, lowest class that receives the data, default 0 |
| max_class | optional, number, highest class that receives the data, default 10 |
| delay | optional, number, 1 or more keeps the data in each send buffer to go out with the next flush, 0 or less sends it at once, default 0 |

Valid classes are -1 to 5 and 10.

Returns: true and nil on success. False and "Wrong parameters" when data is not a string or a given optional argument is not a number, false and "Empty parameter" when data is empty, false and "Invalid class number" when a class is not valid, false and "Call error" when min_class is higher than max_class. Without arguments the call raises a Lua error.

## VH:SendPMToAll

Sends a private message to every online user whose class is between min_class and max_class, both included. Each user gets `$To: <own nick> From: <from> $<from> <text>|`, sent at once. The text is sent as it is, without escaping.

    ok, err = VH:SendPMToAll(text, [from], [min_class], [max_class])

| Parameter | Description |
|-----------|-------------|
| text | string, message text, must not be empty |
| from | optional, string, sender nick, nil or empty uses the hub security nick, default hub security |
| min_class | optional, number, lowest class that receives the message, default 0 |
| max_class | optional, number, highest class that receives the message, default 10 |

Valid classes are -1 to 5 and 10.

Returns: true and nil on success. False and "Wrong parameters" when text is not a string, from is not a string or nil, or a given class is not a number, false and "Empty parameter" when text is empty, false and "Invalid class number" when a class is not valid, false and "Call error" when min_class is higher than max_class. Without arguments the call raises a Lua error.

    VH:SendPMToAll("Hub restarts in 5 minutes", nil, 0, 10)

## VH:SendToChat

Sends a main chat message `<nick> text|` to all online users who see main chat and whose class is between min_class and max_class, both included. Users who hide main chat with +nochat do not get it. A pipe is added at the end unless the text already ends with one. The message goes out at once, or with the next flush when the delayed_chat setting is on. It does not pass any chat checks or events.

    ok, err = VH:SendToChat(nick, text, [min_class], [max_class])

| Parameter | Description |
|-----------|-------------|
| nick | string, nick shown as sender, must not be empty |
| text | string, message text, must not be empty |
| min_class | optional, number, lowest class that receives the message, default 0 |
| max_class | optional, number, highest class that receives the message, default 10 |

Valid classes are -1 to 5 and 10.

Returns: true and nil on success. False and "Wrong parameters" when nick or text is not a string or a given class is not a number, false and "Empty parameter" when nick or text is empty, false and "Invalid class number" when a class is not valid, false and "Call error" when min_class is higher than max_class. Fewer than 2 arguments raise a Lua error.

## VH:SendToOpChat

Sends a message to all members of the operator chat. Each member gets `$To: <own nick> From: <opchat name> $<sign> <text>|`, sent at once. The sign is the given nick when it belongs to an online user with a real connection, else the operator chat name. It does not call VH_OnOpChatMessage.

    ok, err = VH:SendToOpChat(text, [nick])

| Parameter | Description |
|-----------|-------------|
| text | string, message text, must not be empty |
| nick | optional, string, online user shown as sender, empty or unknown nick uses the operator chat name, default operator chat name |

Returns: true and nil on success. False and "Wrong parameters" when text is not a string or nick is given but is not a string, false and "Empty parameter" when text is empty, false and "Call error" when the operator chat is disabled because opchat_name is empty. Without arguments the call raises a Lua error.

## VH:ReportUser

Sends a report about an online user to the operator chat. The message gets the user's nick and IP, the country code when report_user_country is on, and the host when it is known. If opchat_name is set, the report is a private message from the operator chat bot to all members of the operator chat. Otherwise it goes as a chat line to the users of the operator chat list. When the host is not known yet, the hub does not use DNS and report_dns_lookup is on, the host is looked up first. The report is then sent later, also when the user has left meanwhile.

    ok, err = VH:ReportUser(nick, message)

| Parameter | Description |
|-----------|-------------|
| nick | nick of the user to report |
| message | report text, user details are added after it |

Returns: only true on success. False and nil when the user is not online or is a bot. False and "Wrong parameters" when an argument is not a string. False and "Error getting server" when the hub is not available. Any count other than 2 arguments raises a Lua error.

Users
==================

Information about online users, their connection and the user lists.

## VH:GetMyINFO

Returns the MyINFO of an online user or bot, as the hub sends it to other users.

    ok, myinfo = VH:GetMyINFO(nick)

| Parameter | Description |
|-----------|-------------|
| nick | string, nick of an online user or bot |

Returns: true and the MyINFO string on success. False and "User not found" when the nick is not online or has no MyINFO, false and "Wrong parameters" when nick is not a string. Any other number of arguments than one raises a Lua error.

## VH:GetUserClass

Returns the class of a user in the user list, bots included.

    ok, class = VH:GetUserClass(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the class number, -2 when the user is not online. False and "Wrong parameters" for wrong argument type. Raises a Lua error unless exactly one argument is given.

## VH:GetUserHost

Returns the host name of an online user. When `dns_lookup` is off and the name is not known yet, the first call starts a lookup in the background and returns an empty string, the hub never waits for it. The name is kept when it arrives, so later calls return it. Each IP address of a user is looked up only once.

    ok, host = VH:GetUserHost(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the host name, an empty string when the user is not online, is a bot, or no name is found. False and "Wrong parameters" for wrong argument type. Raises a Lua error unless exactly one argument is given.

## VH:GetUserIP

Returns the IP address of a user in the user list.

    ok, ip = VH:GetUserIP(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the IP address, 127.0.0.1 for bots, an empty string when the user is not online. False and "Wrong parameters" for wrong argument type. Raises a Lua error unless exactly one argument is given.

## VH:SetUserIP

Sets a new IP address for an online user, for example the real address behind a proxy. The host name is cleared and looked up again when `dns_lookup` is on, country and city are looked up again on next use, the geo zone is recalculated, the cached IP list is rebuilt, and when `send_user_ip` is on, `$UserIP` with the new address is sent to users from `user_ip_class`. Setting the same address only resets the location data.

    ok, err = VH:SetUserIP(nick, ip)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |
| ip | new IPv4 address |

Returns: true and nil on success. On failure false and an error text: "Call error" when the user is not online, is a bot, or the address is not a valid IPv4 address, "Empty parameter", "Wrong parameters". Raises a Lua error when fewer than 2 arguments are given.

## VH:SetMyINFOFlag

Sets one status flag of a user, the last byte of the speed field in MyINFO. Only the hub's stored value changes, nothing is sent: the hub writes the flags into the MyINFO it builds after VH_OnFirstMyINFO and VH_OnParsedMsgMyINFO, so call this from these events; the next MyINFO from the client sets the flags again from its own data. The user is searched in the connection list, so it also works during login, and the nick must match exactly, case included.

    ok, err = VH:SetMyINFOFlag(nick, flag)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |
| flag | one flag: 1 normal, 2 away, 4 server, 8 fireball, 16 TLS, 32 NAT |

Returns: true and nil on success, also when the flag is already set. On failure false and an error text: "Call error" when the flag is not one of the listed values or the user is not found, "Empty parameter" for an empty nick or a flag below 1, "Wrong parameters". Raises a Lua error when fewer than 2 arguments are given.

    function VH_OnParsedMsgMyINFO(nick, data)
        VH:SetMyINFOFlag(nick, 16)
        return 1
    end

## VH:UnsetMyINFOFlag

Clears one status flag of a user; works the same way as [VH:SetMyINFOFlag](#vhsetmyinfoflag).

    ok, err = VH:UnsetMyINFOFlag(nick, flag)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |
| flag | one flag: 1 normal, 2 away, 4 server, 8 fireball, 16 TLS, 32 NAT |

Returns: true and nil on success, also when the flag is already clear. On failure false and an error text: "Call error" when the flag is not one of the listed values or the user is not found, "Empty parameter" for an empty nick or a flag below 1, "Wrong parameters". Raises a Lua error when fewer than 2 arguments are given.

## VH:IsSecConn

Checks if an online user is connected to the hub with TLS, by the hub's own TLS or as reported by the TLS proxy.

    ok, tls = VH:IsSecConn(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and true when the connection uses TLS, true and false for a plain connection or when it is not known. False and nil when the user is not online or is a bot. False and an error text for "Wrong parameters" and "Error getting server". Raises a Lua error when no argument is given.

## VH:GetTLSVer

Returns the TLS version of a user's connection to the hub, from the hub's own TLS or as reported by the TLS proxy. The user is searched in the connection list, so it also works during login, and the nick must match exactly, case included.

    ok, version = VH:GetTLSVer(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the version, for example "1.2" or "1.3", "0.0" for a plain connection, an empty string when it is not known. False and nil when the user is not found. False and an error text for "Wrong parameters" and "Error getting server". Raises a Lua error when no argument is given.

## VH:IsUserOnline

Checks if a nick is in the user list, bots included (case insensitive).

    ok, online = VH:IsUserOnline(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and true when online, true and false when not. False and an error text for "Wrong parameters" and "Error getting server". Raises a Lua error unless exactly one argument is given.

## VH:GetUserSupports

Returns the `$Supports` features of an online user as the client sent them, separated by spaces.

    ok, supports = VH:GetUserSupports(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the text, empty when the client sent no `$Supports`. False and nil when the user is not online or is a bot. False and an error text for "Wrong parameters" and "Error getting server". Raises a Lua error when no argument is given.

## VH:InUserSupports

Checks if an online user's client sent a feature in `$Supports`. Known names, case sensitive: OpPlus, NoHello, NoGetINFO, DHT0, QuickList, BotINFO, ZPipe0 (ZPipe gives the same result), ChatOnly, MCTo, UserCommand, BotList, HubTopic, UserIP2, TTHSearch, Feed, TTHS, IN, BanMsg, TLS, FailOver, NickChange, ClientNick, ZLine, GetZBlock, ACTM, SaltPass, NickRule, SearchRule, HubURL, ExtJSON2, NATIP6 (only together with TLS and when listen_ip6 is set), PortTest, FDCX (only when disable_fdcx was off at login), CCPM (only together with TLS and when disable_ccpm was off at login), Avatar (only when disable_avatar was off at login).

    ok, found = VH:InUserSupports(nick, feature)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |
| feature | feature name from the list above |

Returns: true and true when the user supports the feature, true and false when not or when the name is not in the list. False and nil when the user is not online or is a bot. False and an error text for "Wrong parameters" and "Error getting server". Raises a Lua error when fewer than 2 arguments are given.

    local ok, found = VH:InUserSupports(nick, "TLS")

## VH:GetUserHubURL

Returns the hub address the user's client sent with `$MyHubURL`, in lower case and without protocol and path, for example `myhub.com:411`.

    ok, url = VH:GetUserHubURL(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the address, empty when the client did not send it. On failure false and an error text: "User not found" when the user is not online or is a bot, "Wrong parameters", "Error getting server". Raises a Lua error when no argument is given.

## VH:GetUserExtJSON

Returns the last `$ExtJSON` command of a user as the hub forwarded it, without pipe. It is stored only when `disable_extjson` is off.

    ok, json = VH:GetUserExtJSON(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the command, an empty string when the user sent none or is a bot. On failure false and an error text: "User not found", "Wrong parameters", "Error getting server". Raises a Lua error when no argument is given.

## VH:GetUserFDCX

Returns the FDCX mainnet wallet address (`fdcx1`) the user's client sent with `$FDCX`, in lower case. Users who logged in with FDCX keep sending changes until they reconnect, also when `disable_fdcx` is turned on later.

    ok, address = VH:GetUserFDCX(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the address, empty when the client sent none, removed it, or sent an address of the FDCX testnet. False and nil when the user is not online or is a bot. False and an error text for "Wrong parameters" and "Error getting server". Raises a Lua error when no argument is given.

    local ok, address = VH:GetUserFDCX(nick)

    if ok and address ~= "" then
        VH:SendToUser("<Hub> Thanks, you can get FDCX tips at " .. address, nick)
    end

## VH:GetUserAvatar

Returns the TTH of the avatar picture the user's client sent with `$Avatar`, 39 Base32 characters in upper case. The hub keeps only this hash, the picture itself goes between clients. Users who logged in with Avatar keep sending changes until they reconnect, also when `disable_avatar` is turned on later.

    ok, tth = VH:GetUserAvatar(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the TTH, empty when the client sent none or removed it. False and nil when the user is not online or is a bot. False and an error text for "Wrong parameters" and "Error getting server". Raises a Lua error when no argument is given.

    local ok, tth = VH:GetUserAvatar(nick)

    if ok and tth == "" then
        VH:SendToUser("<Hub> Set an avatar picture in your client, others see it next to your nick", nick)
    end

## VH:GetUserVersion

Returns the version text the user's client sent with `$Version`.

    ok, version = VH:GetUserVersion(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and the version, empty when the client did not send it. False and nil when the user is not online or is a bot. False and an error text for "Wrong parameters" and "Error getting server". Raises a Lua error when no argument is given.

## VH:AddChatUser

Adds an online user to the public chat list, so the user gets main chat messages; this is the list the user commands `+chat` and `+nochat` change, no message is sent to the user. The list is not saved; at login operators and, when `chat_default_on` is on, all users are added, unless the registration hides chat.

    ok, err = VH:AddChatUser(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and nil on success. On failure false and an error text: "User not found" when the user is not online or is a bot, "User already in list", "Wrong parameters", "Error getting server". Raises a Lua error when no argument is given.

## VH:DelChatUser

Removes an online user from the public chat list, so the user gets no main chat messages; this is the list the user commands `+chat` and `+nochat` change, no message is sent to the user. The list is not saved.

    ok, err = VH:DelChatUser(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and nil on success. On failure false and an error text: "User not found" when the user is not online or is a bot, "User not in list", "Wrong parameters", "Error getting server". Raises a Lua error when no argument is given.

## VH:IsChatUser

Checks if an online user is in the public chat list.

    ok, err = VH:IsChatUser(nick)

| Parameter | Description |
|-----------|-------------|
| nick | user nick |

Returns: true and nil when the user is in the list, false and nil when not. False and an error text: "User not found" when the user is not online or is a bot, "Wrong parameters", "Error getting server". Raises a Lua error when no argument is given.

## VH:GetNickList

Returns the nick list of all users in the user list, bots included, in protocol form without the ending pipe: `$NickList nick1$$nick2$$`.

    ok, list = VH:GetNickList()

No parameters.

Returns: true and the list string. False and "Error getting server" when the hub is not available. Any argument raises a Lua error.

## VH:GetOPList

Returns the operator list in protocol form without the ending pipe: `$OpList nick1$$nick2$$`.

    ok, list = VH:GetOPList()

No parameters.

Returns: true and the list string. False and "Error getting server" when the hub is not available. Any argument raises a Lua error.

## VH:GetUsersCount

Returns the number of users that passed the login checks. Bots are not counted.

    ok, count = VH:GetUsersCount()

No parameters.

Returns: always true and the number of users. The number is 0 when the hub is not available.

## VH:GetTotalShareSize

Returns the total share of all online users in bytes. Shares of users with hidden share are not counted.

    ok, share = VH:GetTotalShareSize()

No parameters.

Returns: always true and the total share as number. The number is 0 when the hub is not available.

## VH:Disconnect

Closes the connection of an online user without sending any message. The close reason is plugin.

    ok, err = VH:Disconnect(nick, [delay])

| Parameter | Description |
|-----------|-------------|
| nick | string, nick of an online user with a real connection, bots do not work |
| delay | optional, number, milliseconds to wait for data still in the user's buffers to be sent, nothing new is sent meanwhile, the connection closes at once when nothing is waiting, 0 or less closes at once, default 0 |

Returns: true and nil on success. False and "Wrong parameters" when nick is not a string or delay is given but is not a number, false and "Call error" when the user is not found or is a bot. Without arguments the call raises a Lua error.

## VH:CloseConnection

Same as [VH:Disconnect](#vhdisconnect).

## VH:DisconnectByName

Same as [VH:Disconnect](#vhdisconnect).

Registration
==================

Registered users in the reglist table.

## VH:AddRegUser

Registers a nick in the database with the given class. With a password, it is saved with the `default_password_encryption` method; without one, the user must set it with `+passwd` at next login. When the user is online, the class takes effect at once: the hub sends a private and a main chat message from hub security, the same texts as the `!regnew` command, adds the user to the operator chat list from `opchat_class`, and from `oplist_class` to the operator list with a short `$OpList` to all. With a password the message is "You have been registered with class N and following password: P", without one "You have been registered with class N. Please set your password by using following command: +passwd <password>". A pinger (class -1) gets no message, because it can not set a password. A script can not register class 10, only the `!regnew` command can.

    ok, err = VH:AddRegUser(nick, password, class, [op])

| Parameter | Description |
|-----------|-------------|
| nick | nick to register, must not be empty |
| password | password, an empty string means the user sets it with `+passwd` |
| class | class: -1, 1 to 5 |
| op | optional, nick of an online user saved as the one who registered; when left out, empty or not online, the `hub_security` nick is saved |

Returns: true and nil when the nick is registered. False and "Call error" when the nick is already registered, is the `hub_security` or `opchat_name` nick, or saving fails. False and "Wrong parameters" for wrong argument types or empty nick, false and "Invalid class number" for a class that is not listed above. Raises a Lua error when fewer than 3 arguments are given.

    VH:AddRegUser("John", "secret", 1, "Admin")

## VH:DelRegUser

Deletes a registration from the database; class 10 can not be deleted. When the user is online, the change takes effect at once: the hub sends a private and a main chat message "You have been unregistered.", removes the user from the operator chat list and, if there, from the operator list with `$Quit` and new MyINFO to all and `$UserIP` to operators (when `send_user_ip` is on), sets class 0 and counts a hidden share back into the total share.

    ok = VH:DelRegUser(nick)

| Parameter | Description |
|-----------|-------------|
| nick | registered nick, must not be empty |

Returns: true and nil when the nick was registered and is deleted, false and nil when it is not registered or has class 10. False and "Wrong parameters" for wrong argument type or empty nick. Raises a Lua error when no argument is given.

## VH:SetRegClass

Changes the class of a registered nick and saves it to the database. When the user is online and the class is saved, the class takes effect at once: the hub sends a private and a main chat message "Your class has been changed to N.", adds or removes the user in the operator chat list by `opchat_class`, and in the operator list by `oplist_class` (short `$OpList` to all when added; `$Quit`, new MyINFO to all and `$UserIP` to operators when removed). The registration settings for hidden and shown operator key are respected. A script can not set class 10, only the `!regclass` command can.

    ok, err = VH:SetRegClass(nick, class)

| Parameter | Description |
|-----------|-------------|
| nick | registered nick, must not be empty |
| class | new class: -1, 1 to 5 |

Returns: true and nil when the class is saved. False and "Call error" when the nick is not registered, already has this class, or saving fails, then an online user keeps the old class. False and "Wrong parameters" for wrong argument types or empty nick, false and "Invalid class number" for a class that is not listed above. Raises a Lua error when fewer than 2 arguments are given.

Location
==================

Country, city and network of users and addresses from the MaxMind databases.

## VH:GetUserCC

Returns the country code of an online user, for example "DE". The value is looked up once in the MaxMind databases and kept on the connection. Local addresses give "L1", private addresses give "P1".

    ok, cc = VH:GetUserCC(nick)

| Parameter | Description |
|-----------|-------------|
| nick | string, nick of an online user with a real connection |

Returns: true and the country code on success. False and nil when the country is not found. False and "User not found" when the user is not online or is a bot, false and "Wrong parameters" when nick is not a string. Without arguments the call raises a Lua error.

    local ok, cc = VH:GetUserCC(nick)

    if ok then
    	-- cc is the country code
    elseif not cc then
    	-- user is online, country is not known
    end

## VH:GetUserCN

Returns the country name of an online user, in the language of the mmdb_names_lang setting with English as fallback. The value is looked up once in the MaxMind databases and kept on the connection. Local addresses give "Local Network", private addresses give "Private Network".

    ok, cn = VH:GetUserCN(nick)

| Parameter | Description |
|-----------|-------------|
| nick | string, nick of an online user with a real connection |

Returns: true and the country name on success. False and nil when the country is not found. False and "User not found" when the user is not online or is a bot, false and "Wrong parameters" when nick is not a string. Without arguments the call raises a Lua error.

## VH:GetUserCity

Returns the city name of an online user, in the language of the mmdb_names_lang setting with English as fallback. The value is looked up once in the MaxMind databases and kept on the connection. Local addresses give "Local Network", private addresses give "Private Network".

    ok, city = VH:GetUserCity(nick)

| Parameter | Description |
|-----------|-------------|
| nick | string, nick of an online user with a real connection |

Returns: true and the city name on success. False and nil when the city is not found, also when the address is found without a city. False and "User not found" when the user is not online or is a bot, false and "Wrong parameters" when nick is not a string. Without arguments the call raises a Lua error.

## VH:GetIPCC

Returns the country code of an IPv4 address. When a connection with this address exists, its stored location is used, which also sets it on that connection for later. Else the country database is asked, results can come from the MaxMind cache. Local addresses give "L1", private addresses give "P1".

    ok, cc = VH:GetIPCC(ip)

| Parameter | Description |
|-----------|-------------|
| ip | string, IPv4 address |

Returns: true and the country code on success. False and nil when the address is not a valid IPv4 address or the country is not found, with or without a connection. False and "Wrong parameters" when ip is not a string. Without arguments the call raises a Lua error.

## VH:GetIPCN

Returns the country name of an IPv4 address, in the language of the mmdb_names_lang setting with English as fallback. When a connection with this address exists, its stored location is used, which also sets it on that connection for later. Else the country database is asked, results can come from the MaxMind cache. Local addresses give "Local Network", private addresses give "Private Network".

    ok, cn = VH:GetIPCN(ip)

| Parameter | Description |
|-----------|-------------|
| ip | string, IPv4 address |

Returns: true and the country name on success. False and nil when the address is not a valid IPv4 address or the country is not found, with or without a connection. False and "Wrong parameters" when ip is not a string. Without arguments the call raises a Lua error.

## VH:GetIPCity

Returns the city name of an IPv4 address, in the language of the mmdb_names_lang setting with English as fallback. Without db, the stored location of a connection with this address is used when one exists, which also sets it on that connection for later, else the loaded city database is asked and results can come from the MaxMind cache. With db, that database file is always asked, the connection and the cache are not used. Local addresses give "Local Network", private addresses give "Private Network".

    ok, city = VH:GetIPCity(ip, [db])

| Parameter | Description |
|-----------|-------------|
| ip | string, IPv4 address |
| db | optional, string, path to a custom MaxMind city database file, default is the loaded city database |

Returns: true and the city name on success. False and nil when the address is not a valid IPv4 address or the city is not found, also when the address is found without a city. False and "Wrong parameters" when ip or a given db is not a string. Without arguments the call raises a Lua error.

## VH:GetIPASN

Returns the autonomous system of an IPv4 address as "AS" with number and organization, for example "AS15169 Google LLC". The ASN database or the given database file is asked, results can come from the MaxMind cache. Local addresses give "Local Network", private addresses give "Private Network".

    ok, asn = VH:GetIPASN(ip, [db])

| Parameter | Description |
|-----------|-------------|
| ip | string, IPv4 address |
| db | optional, string, path to a custom MaxMind ASN database file, default is the loaded ASN database |

Returns: true and the ASN text on success. False and nil when the address is not a valid IPv4 address, is not found or no ASN database is loaded, false and "Wrong parameters" when ip or a given db is not a string. Without arguments the call raises a Lua error.

## VH:GetUserGeoIP

Looks up the full location of an online user's IP address in the city database or the given database file and returns it as a table. The cache is not used for this lookup, only filled by it.

    ok, geo = VH:GetUserGeoIP(nick, [db])

| Parameter | Description |
|-----------|-------------|
| nick | string, nick of an online user with a real connection |
| db | optional, string, path to a custom MaxMind city database file, default is the loaded city database |

The table has these keys, a string value that is not found is nil:

| Key | Description |
|-----|-------------|
| host | IP address that was looked up |
| range_low | first address of the network |
| range_high | last address of the network |
| country_code | country code, "L1" local, "P1" private, "E1" invalid |
| country_code_xxx | same value as country_code |
| country | country name, in mmdb_names_lang with English as fallback |
| region_code | code of the first subdivision |
| region | name of the first subdivision |
| time_zone | time zone, for example "Europe/Berlin" |
| continent_code | continent code, for example "EU" |
| continent | English continent name made from continent_code |
| city | city name, in mmdb_names_lang with English as fallback |
| postal_code | postal code |
| latitude | number, 0 when not found |
| longitude | number, 0 when not found |
| metro_code | number, 0 when not found |
| area_code | number, always 0 |

Returns: true and the table when anything was found, local and private addresses included. False and the table when nothing was found or no city database is loaded. False and nil when the user is not found or is a bot, false and "Wrong parameters" when nick or a given db is not a string. Without arguments the call raises a Lua error.

    local ok, geo = VH:GetUserGeoIP(nick)
    if ok then VH:SendToUser("<Bot> You are in " .. (geo.city or "unknown city"), nick) end

## VH:GetHostGeoIP

Same lookup as [VH:GetUserGeoIP](#vhgetusergeoip), but for an IPv4 address given directly. Host names are not resolved.

    ok, geo = VH:GetHostGeoIP(ip, [db])

| Parameter | Description |
|-----------|-------------|
| ip | string, IPv4 address |
| db | optional, string, path to a custom MaxMind city database file, default is the loaded city database |

The table has the same keys as in [VH:GetUserGeoIP](#vhgetusergeoip).

Returns: true and the table when anything was found, local and private addresses included. False and the table when nothing was found, no city database is loaded or the address is not a valid IPv4 address (then country_code is "E1"). False and "Wrong parameters" when ip or a given db is not a string. Without arguments the call raises a Lua error.

Bots
==================

Bots of scripts and the bot list of the hub.

## VH:RegBot

Adds a new bot to the hub and shows it to all users. The hub builds the bot's MyINFO from the given values, sends it to all users, sends a short `$OpList` when the class is at least `oplist_class`, a short `$BotList` to users with BotList support and, when `send_user_ip` is on, `$UserIP` with 127.0.0.1 to users from `user_ip_class`; all of it goes the same way as other MyINFO changes (delayed when `delayed_myinfo` is on). The bot belongs to the calling script and is listed by VH:GetBots. Only this script can change it with VH:EditBot or remove it with VH:UnRegBot. When the script is stopped, with `!luaunload`, `!luareload` or when the Lua plugin is unloaded, its bots leave the hub, so a reloaded script can add them again.

    ok, err = VH:RegBot(nick, class, desc, speed, email, share)

| Parameter | Description |
|-----------|-------------|
| nick | bot nick, must not be empty, must not contain space, `$`, `\|`, `<`, `>`, CR or LF, must not be the `hub_security` or `opchat_name` nick |
| class | bot class, number or numeric string: 0 to 5 or 10, an empty string means 0 |
| desc | description |
| speed | connection text, used as given, add the status byte yourself if you want one, for example `"DSL\1"` |
| email | email |
| share | share size in bytes, 64 bit, number or numeric string, an empty string means 0, a number is written to MyINFO as whole number |

Returns: true and nil on success. On failure false and an error text: "Wrong parameters" for wrong argument types, "Bot nick can not be empty", "Bot nick contains bad characters", "Bot nick is reserved", "Bot already exists" when any bot has this nick (case insensitive), "Invalid class number", "Error registering bot" when the hub can not add it (for example an online user has this nick), or "Error getting server", "Error getting plugin", "Error getting Lua". Raises a Lua error when fewer than 6 arguments are given.

    VH:RegBot("Mario", 3, "Hello users", "DSL\1", "bot@myhub.com", 0)

## VH:AddRobot

Same as [VH:RegBot](#vhregbot).

## VH:UnRegBot

Removes a bot of the calling script from the hub. `$Quit` with the bot nick is sent to all users (delayed when `delayed_myinfo` is on) and the bot is removed from the script's bot list.

    ok, err = VH:UnRegBot(nick)

| Parameter | Description |
|-----------|-------------|
| nick | bot nick, exactly as given to VH:RegBot, case included |

Returns: true and nil on success. On failure false and an error text: "Wrong parameters", "Bot nick can not be empty", "Bot nick contains bad characters", "Bot nick is reserved" for the `hub_security` and `opchat_name` nicks, "Bot not found" when the calling script has no bot with this nick, also when another script has one, "Error getting bot", or "Error getting server", "Error getting plugin", "Error getting Lua". Raises a Lua error when no argument is given.

## VH:DelRobot

Same as [VH:UnRegBot](#vhunregbot).

## VH:EditBot

Changes class and MyINFO of a bot of the calling script; the nick can not be changed. When the class crosses `oplist_class` upwards, a short `$OpList` is sent to all; when it goes below, the bot gets `$Quit` to all, a short `$BotList` to users with BotList support and, when `send_user_ip` is on, `$UserIP` with 127.0.0.1 to users from `user_ip_class`. Then the new MyINFO is sent to all users and given to users who log in later; everything goes the same way as other MyINFO changes (delayed when `delayed_myinfo` is on).

    ok, err = VH:EditBot(nick, class, desc, speed, email, share)

| Parameter | Description |
|-----------|-------------|
| nick | nick of the bot to change, exactly as given to VH:RegBot, case included |
| class | new class, number or numeric string: 0 to 5 or 10, an empty string means 0 |
| desc | new description |
| speed | new connection text, used as given |
| email | new email |
| share | new share size in bytes, 64 bit, number or numeric string, an empty string means 0 |

Returns: true and nil on success. On failure false and an error text: "Wrong parameters", "Bot nick can not be empty", "Bot nick contains bad characters", "Bot nick is reserved", "Bot not found" when the calling script has no bot with this nick, also when another script has one, "Error getting bot", "Invalid class number", or "Error getting server", "Error getting Lua". Raises a Lua error when fewer than 6 arguments are given.

## VH:IsBot

Checks if a bot with this nick is in the hub's bot list (case insensitive): bots of all scripts and plugins, hub security and operator chat. When `opchat_name` is empty, the operator chat is disabled and is not in the list.

    ok, err = VH:IsBot(nick)

| Parameter | Description |
|-----------|-------------|
| nick | nick to check |

Returns: true and nil when the bot exists, false and nil when it does not or nick is empty. False and "Wrong parameters" when nick is not a string, false and "Error getting server". Raises a Lua error when no argument is given.

## VH:GetLuaBots

Returns the bots that loaded Lua scripts registered with VH:RegBot. All scripts are included, and the bots are numbered one after another, starting at 1. Each item is a table with the fields sScriptname (script name), sNick (bot nick), sMyINFO (full $MyINFO of the bot), iShare (share) and iClass (class).

    bots = VH:GetLuaBots()

No parameters.

Returns: only the table, without a boolean first. The table is empty when no script has a bot.

    for _, bot in ipairs(VH:GetLuaBots()) do
    	-- bot.sNick, bot.sScriptname, bot.iClass
    end

## VH:GetBots

Same as [VH:GetLuaBots](#vhgetluabots).

## VH:GetBotList

Returns the nicks of all bots, from the hub, plugins and scripts, in protocol form without the ending pipe: `$BotList nick1$$nick2$$`.

    ok, list = VH:GetBotList()

No parameters.

Returns: true and the list string. False and "Error getting server" when the hub is not available. Any argument raises a Lua error.

Kicks and bans
==================

Kicks, bans in the banlist table and temporary bans in memory.

## VH:Ban

Adds a ban of the given value, the same way as the `!ban*` commands do. Type 0 bans nick and IP of an online user, all other types are not bound to an online user: the first argument is the banned value itself. The ban is saved to the banlist table, or it updates a ban that already has the same key. Then every online user that the ban matches is dropped, with the same rules as the ban check at login: users from `ban_bypass_class` up stay, a share ban drops only users up to class 1 with a share above 0, a prefix ban drops only unregistered users. Each dropped user gets "You are banned from this hub:" with the ban details from hub security and is closed after one second, with the kick redirect when it is enabled. When `notify_kicks_to_all` is not -1, users from that class get the "was banned" message in main chat. There is no class check of the operator, and VH_OnNewBan is not called.

    ok, err = VH:Ban(value, op, reason, time, type)

| Parameter | Description |
|-----------|-------------|
| value | banned value, must not be empty, see the table below |
| op | operator nick saved with the ban, it does not have to be online |
| reason | ban reason, empty saves "No reason specified" and the message to all is sent without reason |
| time | ban length in seconds, counted from now, 0 is a permanent ban |
| type | ban type, see the table below, same number as `type` in [VH_OnNewBan](API-Lua-Events#vh_onnewban) and as the ban_type column of the banlist table |

| Type | Ban | Value |
|------|-----|-------|
| 0 | nick and IP | nick of an online user, its nick and IP are banned |
| 1 | IP | IP address, for example 1.2.3.4, must be valid |
| 2 | nick | nick |
| 3 | IP range | range as 1.2.3.4-5.6.7.8, 1.2.3.4..5.6.7.8 or 1.2.3.0/24, same as `!banrange` |
| 4 | host level 1 | host name, the last part is banned, for example .com of user.isp.com |
| 5 | host level 2 | host name, the last two parts are banned, for example .isp.com |
| 6 | host level 3 | host name, the last three parts are banned, for example .user.isp.com |
| 7 | share | share size in bytes, digits only |
| 8 | nick prefix | start of nick, for example [ISP] |
| 9 | reverse host | host name, the first part is banned, for example user of user.isp.com |

Returns: only true on success. False and "Wrong parameters" when an argument has the wrong type, the type is not one of the values above, the value is empty, the user of type 0 is not online, the IP address is not valid, the share is not a number, the range can not be read, or a host has too few parts for the host level. Any count other than 5 arguments raises a Lua error.

    VH:Ban("1.2.3.0/24", "Admin", "Spam from this network", 3600 * 24, 3)

## VH:KickUser

Kicks a user in the name of an operator, the same way as the hub kick command. The operator must be in the user list (a bot is allowed). The usual kick rules apply: the operator needs the kick right and a class at least classdif_kick above the user, an operator cannot kick their own nick, user protection is checked, and VH_OnOperatorKicks can block the kick. When the reason contains the kick ban pattern (for example "_BAN_2d"), the user is banned for that time if the operator has the rights for it. Otherwise the user gets the short kick ban of tban_kick seconds. The user gets the reason in a private message and is disconnected. When the kick is refused, an operator with a connection gets the reason, for example "You have no rights to kick user", in main chat from the hub security bot.

    ok, err = VH:KickUser(op, nick, reason, [note_op], [note_usr], [hide])

| Parameter | Description |
|-----------|-------------|
| op | nick of the kicking operator |
| nick | nick of the user to kick |
| reason | kick reason, can contain the ban time pattern |
| note_op | optional, operator note saved with the ban, default none |
| note_usr | optional, user note saved with the ban, default none |
| hide | optional, 1 hides the "was kicked and banned" message to all users that notify_kicks_to_all sends, default 0 |

Returns: true and nil when both the operator and the user are found. This is also returned when the kick itself is refused by rights, protection or a plugin. False and "Call error" when the operator or the user is not found. False and "Wrong parameters" when op or nick is empty or an argument has the wrong type. Fewer than 3 arguments raise a Lua error.

## VH:KickRedirUser

Same as [VH:KickUser](#vhkickuser), but the user is redirected to another address when the connection closes. The redirect is sent as $ForceMove right before the close. When the kick is refused, for example by rights, protection or a plugin, the user stays online without redirect. There is no hide argument.

    ok, err = VH:KickRedirUser(op, nick, reason, address, [note_op], [note_usr])

| Parameter | Description |
|-----------|-------------|
| op | nick of the kicking operator, must be in the user list |
| nick | nick of the user to kick, must be online |
| reason | kick reason, can contain the ban time pattern |
| address | address the user is redirected to |
| note_op | optional, operator note saved with the ban, default none |
| note_usr | optional, user note saved with the ban, default none |

Returns: true and nil when the user is kicked. False and "Call error" when the kick is refused. False and nil when the operator or the user is not found. False and "Wrong parameters" when op, nick or address is empty or an argument has the wrong type. False and "Error getting server" when the hub is not available. Fewer than 4 arguments raise a Lua error.

## VH:PassTempBan

Adds a temporary IP ban for a wrong password, the same kind the hub adds itself. The ban lasts `pwd_tmpban` seconds multiplied by the given number, has the `wrongpass_message` text as reason or "Incorrect password" when that is empty, is kept in memory only and replaces an earlier temporary ban of this IP.

    ok, err = VH:PassTempBan(ip, multiplier)

| Parameter | Description |
|-----------|-------------|
| ip | IPv4 address |
| multiplier | positive whole number, the ban time is `pwd_tmpban` times this |

Returns: true and nil on success. On failure false and an error text: "Wrong parameters" for wrong argument types, an address that is not a valid IPv4 address, or a multiplier of 0, "Error getting server". Raises a Lua error when fewer than 2 arguments are given.

## VH:DelNickTempBan

Removes a temporary nick ban from the hub's temporary ban list in memory. These bans are not in the banlist table. They come from VH:AddNickTempBan or from the hub itself, for example after wrong passwords, reconnects, flood or clones. The nick is matched without case.

    ok, err = VH:DelNickTempBan(nick)

| Parameter | Description |
|-----------|-------------|
| nick | nick to remove from the temporary ban list |

Returns: true and nil when the ban was found and removed. False and nil when there is no such temporary ban. False and "Wrong parameters" when nick is not a string. Calling it without arguments raises a Lua error.

## VH:DelIPTempBan

Removes a temporary IP ban from the hub's temporary ban list in memory. Like temporary nick bans, these bans are not in the banlist table.

    ok, err = VH:DelIPTempBan(ip)

| Parameter | Description |
|-----------|-------------|
| ip | IPv4 address in dotted form |

Returns: true and nil when the ban was found and removed. False and nil when there is no such temporary ban or the address is not valid. False and "Wrong parameters" when ip is not a string. Calling it without arguments raises a Lua error.

Hub
==================

Commands, configuration, topic and other hub values.

## VH:ParseCommand

Runs a hub command as if the given online user had typed it. The command must start with one of the cmd_start_op characters (for users of class 3 and up) or one of the cmd_start_user characters. VH_OnHubCommand is called first, then VH_OnOperatorCommand or VH_OnUserCommand, and any of them can block the command. The command runs with the rights of that user, and its replies go to that user. An unknown command gets "Unknown hub command" unless unknown_cmd_chat is on.

    ok, err = VH:ParseCommand(nick, command, pm)

| Parameter | Description |
|-----------|-------------|
| nick | nick of the online user who runs the command |
| command | full command with its prefix, for example "!help" |
| pm | 1 when the command counts as sent in private message, 0 for main chat, passed to VH_OnHubCommand |

Returns: only true when the user is online, also when the text is not a command. False and nil when the user is not found or is a bot. False and "Wrong parameters" when an argument has the wrong type. Any count other than 3 arguments raises a Lua error.

## VH:ScriptCommand

Sends a command with data to all loaded Lua scripts and to all plugins that handle script commands. The calling script gets it too. Each receiver gets the event VH_OnScriptCommand(command, data, plugin, script), where plugin is "lua" and script is the name of the calling script. By default the command is queued and delivered on the next hub timer, at most about one second later. With instant, it is delivered before this call returns. The hub also uses this event itself, for example "_hub_security_change" and "_opchat_name_change", with an empty plugin and script name.

    ok, err = VH:ScriptCommand(command, data, [instant])

| Parameter | Description |
|-----------|-------------|
| command | command name the receivers check |
| data | data for the command |
| instant | optional, 1 delivers at once instead of on the next timer, default 0 |

Returns: true and nil on success. False and "Call error" when 1000 commands are already queued. False and "Wrong parameters" when an argument has the wrong type. False and "Error getting Lua" when the script is not found. Fewer than 2 arguments raise a Lua error.

    VH:ScriptCommand("reload_list", "all")

    function VH_OnScriptCommand(cmd, data, plug, script)
    	if cmd == "reload_list" then
    		-- script is the name of the script that sent it
    	end
    end

## VH:SetConfig

Sets a configuration variable and saves it to the setuplist table. For the main hub configuration (config_name, default "config"), the value is changed in the running hub at once. Some variables, like hub_security, opchat_name, ports, IP zones and TLS files, are checked and applied live. VH_OnSetConfig is called with the hub security bot as user and can block the change. For any other configuration name, for example "pi_lua" or the name used by a script, the value is written to setuplist after VH_OnSetConfig allows it.

    ok, err = VH:SetConfig(config, variable, value)

| Parameter | Description |
|-----------|-------------|
| config | configuration name, "config" for the hub, or the name of a plugin or script configuration |
| variable | variable name |
| value | new value as string, converted to the type of the variable |

Returns: true and nil when the value is set. False and "Call error" when the variable is unknown in the main configuration, when the value is refused by a check, or when VH_OnSetConfig blocks it. False and "Wrong parameters" when an argument is not a string or number. Fewer than 3 arguments raise a Lua error.

    VH:SetConfig("config", "max_users_total", "500")

## VH:GetConfig

Reads a configuration variable. For the main hub configuration (config_name, default "config"), it returns the value the running hub uses. For any other configuration name, it reads the value from the setuplist table.

    ok, value = VH:GetConfig(config, variable)

| Parameter | Description |
|-----------|-------------|
| config | configuration name, "config" for the hub, or the name of a plugin or script configuration |
| variable | variable name |

Returns: true and the value as string on success. False and "Error calling GetConfig API" when the variable does not exist. False and "Wrong parameters" when an argument is not a string. Fewer than 2 arguments raise a Lua error.

## VH:GetTopic

Returns the current hub topic, the value of hub_topic.

    topic = VH:GetTopic()

No parameters.

Returns: only the topic string, without a boolean first. False and "Error getting server" when the hub is not available.

## VH:SetTopic

Sets the hub topic. The topic is first saved as hub_topic in the main configuration through the same path as [VH:SetConfig](#vhsetconfig), so VH_OnSetConfig is called and can refuse it. When it is saved, the hub sends `$HubName <hub_name> - <topic>` to all users in the user list at once, or only `$HubName <hub_name>` when the topic is empty.

    ok, err = VH:SetTopic(topic)

| Parameter | Description |
|-----------|-------------|
| topic | new hub topic, can be empty |

Returns: true and nil when the topic is saved and sent. False and "Call error" when the change is refused, then nothing is sent and VH:GetTopic returns the old topic. False and "Wrong parameters" when topic is not a string. False and "Error getting server" or "Error getting Lua" when the hub or the script is not available. Calling it without arguments raises a Lua error.

## VH:GetHubIp

Returns the address the hub listens on, the `listen_ip` setting (default 0.0.0.0), not a public address.

    ok, addr = VH:GetHubIp()

No parameters.

Returns: true and the address on success, false and "Error getting server" on failure.

## VH:GetHubSecAlias

Returns the nick of the hub security bot, the `hub_security` setting.

    ok, nick = VH:GetHubSecAlias()

No parameters.

Returns: true and the nick on success, false and "Error getting server" on failure.

## VH:GetVHCfgDir

Returns the path of the hub configuration folder. This folder holds the scripts and their files.

    ok, path = VH:GetVHCfgDir()

No parameters.

Returns: true and the path. Any argument raises a Lua error.

## VH:GetUpTime

Returns how long the hub has been running.

    ok, uptime = VH:GetUpTime([unit])

| Parameter | Description |
|-----------|-------------|
| unit | optional, number, 2 returns milliseconds, any other number returns seconds, default seconds |

Returns: true and the uptime as number on success. False and "Wrong parameters" when unit is given but is not a number. More than one argument raises a Lua error.

## VH:GetServFreq

Returns the main loop frequency of the hub, the mean number of loop steps per second over the last 90 seconds.

    ok, freq = VH:GetServFreq()

No parameters.

Returns: true and the frequency as a string, for example "98.7654". Arguments are ignored.

## VH:StopHub

Stops the main loop of the hub with the given exit code. No message is sent to users.

    ok, err = VH:StopHub(code, [delay])

| Parameter | Description |
|-----------|-------------|
| code | number, exit code of the hub process, same codes as the commands !quit (0) and !restart (1) |
| delay | optional, number, seconds until the stop, 0 stops after the current main loop step, -1 cancels a scheduled stop, default 0 |

Returns: true and nil on success. False and "Wrong parameters" when code is not a number or delay is given but is not a number. Without arguments the call raises a Lua error.

    VH:StopHub(1, 60) -- restart in one minute

## VH:GetTempRights

Not implemented. Every call raises the Lua error "VH:GetTempRights not implemented yet".

    VH:GetTempRights()

No parameters.

Returns: nothing, the call always raises a Lua error.

## VH:SetTempRights

Not implemented. Every call raises the Lua error "VH:SetTempRights not implemented yet".

    VH:SetTempRights()

No parameters.

Returns: nothing, the call always raises a Lua error.

SQL
==================

Queries on the hub database.

## VH:SQLQuery

Runs an SQL query on the hub's main database connection and keeps its result for [VH:SQLFetch](#vhsqlfetch). Writes queued on the background database thread to tables that the query mentions by name are done first, so the query sees them. The hub waits at most 3 seconds for them, and then runs the query anyway. A query that mentions none of those tables does not wait, unless a queued write has a form where the hub can not tell its table, then every query waits. When the connection was lost, the hub tries to reconnect before the query. All Lua scripts share one query object. Every call frees the result kept before, also when that result belongs to another script. When a successful query changes the banlist table, the ban cache is reloaded, so the login check sees an added or removed ban at once. That is any query that mentions "banlist" (without case) and does not start with SELECT, SHOW, DESC or EXPLAIN. The reload runs in the background when the cache is already loaded, and only when use_banlist_cache is on.

    ok, rows = VH:SQLQuery(query)

| Parameter | Description |
|-----------|-------------|
| query | SQL query, the script must escape values in it |

Returns: true and the number of rows in the result. The number is 0 for queries without a result, like INSERT, UPDATE or DELETE, and also when the query fails, because a failed query still returns true. False and "Query is not ready" when the Lua plugin has no query object. False and "Wrong parameters" when query is not a string. False and "Error getting server" or "Error getting Lua" when the hub or the plugin is not available. Calling it without arguments raises a Lua error.

    local ok, rows = VH:SQLQuery("select `nick`, `class` from `reglist` where `class` >= 3")

    for i = 0, rows - 1 do
    	local res, nick, class = VH:SQLFetch(i)
    	-- use nick and class
    end

    VH:SQLFree()

## VH:SQLFetch

Returns one row of the result kept by the last [VH:SQLQuery](#vhsqlquery). Rows are counted from 0, and any row can be read in any order. The columns come as separate return values after true, in the order of the query. Every value is a string, also numbers. An SQL NULL value is nil. A value that contains a zero byte is cut at that byte.

    ok, col1, col2, ... = VH:SQLFetch(row)

| Parameter | Description |
|-----------|-------------|
| row | row number, from 0 to rows minus 1 |

Returns: true followed by one value for each column on success. False and "No result" when there is no kept result, for example after [VH:SQLFree](#vhsqlfree) or after a query without a result. False and "Error fetching row" when the row does not exist. False and "Too many columns" when Lua has no room for all columns. False and "Wrong parameters" when row is not a number. False and "Query is not ready", "Error getting server" or "Error getting Lua" as for SQLQuery. Calling it without arguments raises a Lua error.

## VH:SQLFree

Frees the result kept by the last [VH:SQLQuery](#vhsqlquery). After this, [VH:SQLFetch](#vhsqlfetch) returns false and "No result" until the next query. The next SQLQuery frees the old result as well, but a script should free a large result when it is done with it.

    ok, err = VH:SQLFree()

No parameters.

Returns: true and nil on success. False and "Query is not ready" when the Lua plugin has no query object. False and "Error getting server" or "Error getting Lua" when the hub or the plugin is not available.

## VH:SQLWrite

Queues an SQL query without result, like INSERT, UPDATE or DELETE, on the hub's background database thread and returns at once, so a slow database does not hold up the hub. Queued writes run one by one in the order they were queued, and [VH:SQLQuery](#vhsqlquery) that mentions the written table waits for them first, so a read after a write sees it. The table is found in queries that start with INSERT INTO, INSERT IGNORE INTO, REPLACE INTO, UPDATE, UPDATE IGNORE, DELETE FROM or TRUNCATE, other forms make every following SQLQuery wait until they are done. The script does not get the result or an error of the query. Failed queries are counted and written to the hub log with the last error, at most once a minute. A query is sent again only when the database connection was gone before it was sent. Before the main loop of the hub runs or while the hub stops, the query runs at once on the main connection instead. A query that changes the banlist table, found same way as for SQLQuery, also runs at once on the main connection, so the ban cache is reloaded after it. Use SQLQuery for queries that need a result, and for `select last_insert_id()` after an insert, because that value belongs to the connection that did the insert.

    ok, err = VH:SQLWrite(query)

| Parameter | Description |
|-----------|-------------|
| query | SQL query, the script must escape values in it |

Returns: true and nil when the query is queued or done. False and "Queue is full" when the database thread has too many queued queries, then the query is dropped, which happens only while the database is very slow or down. False and "Empty parameter" when query is empty. False and "Wrong parameters" when query is not a string. False and "Error getting server" when the hub is not available. Calling it without arguments raises a Lua error.

    VH:SQLWrite("update `my_stats` set `logins` = `logins` + 1, `last` = " .. os.time() .. " where `id` = 1")

HTTP
==================

HTTP and HTTPS requests in the background.

## VH:HTTPGet

Starts an HTTP or HTTPS GET request in the background and returns at once. The hub never waits for the request. When it is done, the hub calls the reply function of the script on the main thread. The function is given by its name as string, and it must be a global function at the time of the reply. Up to 2 redirects (301, 302, 303, 307 and 308) are followed, and then the last reply is returned. A redirect to other host or port does not get the headers Authorization, Proxy-Authorization and Cookie of the script. The whole reply body is kept in memory, at most 64 MB, and chunked replies are decoded. Reply headers can be at most 64 KB. One attempt can take at most 10 minutes from connect to the end of the reply, also when data keeps coming, so a very slow server cannot hold a request forever. Host names resolve to IPv4 only. The hub adds the headers Host, Accept, User-Agent, Content-Type (text/plain), Content-Length and Connection: close, unless the script gives a header with the same name. A request made before the main loop runs, for example in Main() at hub start, starts on the first hub timer.

    ok, id = VH:HTTPGet(url, function, [headers], [timeout], [retry])

| Parameter | Description |
|-----------|-------------|
| url | full address starting with http:// or https://, a port is allowed, for example https://example.com:8443/path?x=1 |
| function | name of the global reply function, as string |
| headers | optional, extra request headers. A table of name and value pairs, for example {["Authorization"] = "Bearer abc"}: only string names with string or number values are used, line breaks are removed, other items are skipped. Or a ready string of header lines, each ending with "\r\n", without empty line. Default none |
| timeout | optional, seconds without data, for connecting and for each send and receive, not for the whole request. 0 or less means 5, default 5 |
| retry | optional, number of extra attempts, at most 5, default 0. A request is tried again after timeout (-1), other network error (-8) and HTTP status 408, 429, 500, 502, 503 and 504, the same cases as curl --retry. The hub waits 1 second before the first extra attempt and doubles the wait each time. The reply function is called once, with the last result |

Returns: true and the request id (an integer, the same id the reply function gets) when the request is started. False and an error text when it cannot start: "Invalid URL: ..." for an address that is not http or https, has no host, or contains space or control characters, "Invalid headers" for a header string with line break that does not end a line or with empty line, "Plugin is not loaded" when called from UnLoad while Lua plugin itself is being unloaded, "Unable to start HTTP request" or "Server not found". False and "Wrong parameters" when an argument has the wrong type, for example headers that are neither table nor string. False and "Error getting Lua" when the script is not found. Fewer than 2 arguments raise a Lua error.

The reply function gets these arguments:

    function name(id, code, body, head, err)

| Argument | Description |
|----------|-------------|
| id | request id that the request call returned |
| code | HTTP status code of the last reply, for example 200 or 404, or a negative error code when there is no reply |
| body | reply body as string, binary safe, empty on error |
| head | reply headers without the status line, each line ending with "\r\n", empty on error |
| err | error text when code is negative, nil otherwise |

A status like 404 or 500 is not an error: err is nil and body has the error page. The negative error codes are:

| Code | Meaning |
|------|---------|
| -1 | timeout, no connection or no data within timeout, or the attempt took longer than 10 minutes |
| -2 | connection refused, nothing listens on that port |
| -3 | host name not found |
| -4 | TLS handshake failed |
| -5 | connection closed before the end of the reply, the reply is not valid or too big, or a redirect has a bad address |
| -6 | download cannot be written to file |
| -7 | cancelled because the hub is stopping |
| -8 | other network error, for example connection reset |
| -9 | source address from listen_ip cannot be used, for example it is not an address of this machine |
| -10 | redirect is not followed: from HTTPS to HTTP, or request data would go to other host |

A reply is dropped, and the function is not called, when the script was unloaded or reloaded meanwhile, when the Lua plugin was unloaded, or when no global function with that name exists at reply time. An error inside the reply function is reported like any other script error.

    function OnStatus(id, code, body, head, err)
    	if err then
    		VH:SendToOpChat("Status check " .. id .. " failed: " .. code .. " " .. err)
    	elseif code == 200 then
    		VH:SendToOpChat("Status: " .. body)
    	end
    end

    local ok, id = VH:HTTPGet("https://example.com/status.txt", "OnStatus", {["Accept"] = "text/plain"}, 10)

## VH:HTTPPost

Starts an HTTP or HTTPS POST request in the background, like [VH:HTTPGet](#vhhttpget), with data as request body. Content-Type is application/x-www-form-urlencoded unless the script gives its own. A 307 or 308 redirect repeats the POST with its data. A 301, 302 or 303 redirect becomes a GET without data. The reply function and its arguments are the same as for HTTPGet.

    ok, id = VH:HTTPPost(url, data, function, [headers], [timeout], [retry])

| Parameter | Description |
|-----------|-------------|
| url | full address starting with http:// or https:// |
| data | request body, binary safe, can be empty |
| function | name of the global reply function, as string |
| headers | optional, extra request headers as table or string, same as for HTTPGet, default none |
| timeout | optional, seconds without data, 0 or less means 5, default 5 |
| retry | optional, number of extra attempts, same as for HTTPGet, but only when the connection failed, so data is never sent twice, default 0 |

Returns: true and the request id when the request is started. False and an error text when it cannot start, same as HTTPGet. Fewer than 3 arguments raise a Lua error.

    VH:HTTPPost("https://example.com/api", "nick=" .. nick, "OnPosted", {["Content-Type"] = "application/x-www-form-urlencoded"})

## VH:HTTPDownload

Downloads a file with an HTTP or HTTPS GET request in the background, like [VH:HTTPGet](#vhhttpget), and saves the body to a file. A relative file name is taken from the hub configuration folder, and an absolute path is used as it is. The body is written to the file name with ".part" added, and the hub renames it to the real name only when the whole body arrived. An incomplete file is removed. Only a 2xx reply is saved, so an error page never replaces the file. The 64 MB limit of HTTPGet does not apply to a saved body, the 10 minute limit per attempt does. Before the request starts, the hub checks that it can write the .part file. The reply function is the same as for HTTPGet, but body is the full path of the saved file after a 2xx reply, and empty otherwise.

    ok, id = VH:HTTPDownload(url, file, function, [headers], [timeout], [retry])

| Parameter | Description |
|-----------|-------------|
| url | full address starting with http:// or https:// |
| file | file to save, relative to the configuration folder or absolute |
| function | name of the global reply function, as string |
| headers | optional, extra request headers as table or string, same as for HTTPGet, default none |
| timeout | optional, seconds without data, 0 or less means 5, default 5 |
| retry | optional, number of extra attempts, same as for HTTPGet, default 0 |

Returns: true and the request id when the request is started. False and "No file name" when file is empty. False and "Unable to write file: ..." when the .part file cannot be created. Other errors are the same as for HTTPGet. Fewer than 3 arguments raise a Lua error.

    function OnSaved(id, code, path, head, err)
    	if (code == 200) and (path ~= "") then
    		-- path is the full path of the saved file
    	end
    end

    VH:HTTPDownload("https://example.com/list.txt", "scripts/list.txt", "OnSaved")

## VH:HTTPVersion

Returns the version of the HTTP client of the running hub. It is one whole number that is raised when the client gets a new ability, so a script can check whether HTTPGet, HTTPPost and HTTPDownload support something before using it. Version 1 is the first one, with everything described above.

    ok, version = VH:HTTPVersion()

Returns: true and the version number. Hubs without this call have no HTTP client version, so check that the call exists first:

    local version = 0

    if VH.HTTPVersion then
    	local _, ver = VH:HTTPVersion()
    	version = ver
    end
