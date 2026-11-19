Events are global functions in a script. When something happens, the hub calls the function with the right name in every loaded script that has it. A script needs to define only the events it uses.

Every parameter is a Lua string. That includes numbers, for example ports, classes and times, so use `tonumber()` when you need a number. Protocol messages are passed without the ending pipe.

## Global values

When a script is loaded, the plugin puts these values into the `VH` table, next to the methods.

| Name | Description |
|------|-------------|
| VH.HubSec | Nick of the hub security bot, config `hub_security`. When the hub has changed the bot nick, with `!set`, `VH:SetConfig` or any other config change, it sends the script command `_hub_security_change`. On the next timer, right before [VH_OnScriptCommand](#vh_onscriptcommand) gets it, `VH.HubSec` is set to the new nick in all loaded scripts. A change that is refused, by a script or plugin in [VH_OnSetConfig](#vh_onsetconfig) or by the hub, does not change it. |
| VH.OpChat | Nick of the operator chat bot, config `opchat_name`, empty when the operator chat is disabled. It is updated the same way as `VH.HubSec`, with the script command `_opchat_name_change`. |
| VH.HubVer | Version of the hub, for example `2.0.0.0`. |
| VH.PlugVer | Version of the Lua plugin, for example `1.9.0.0`. |
| VH.ConfName | Name of the hub configuration in the database, by default `config`. |
| VH.ScriptName | Full path of the script file: the scripts directory plus file name when the script is loaded at start, or the path used with `!luaload`. |

A script that replaces the global `VH` with something that is not a table gets no updates.

## Return values

This works the same way for every event. The text under each event says what discarding does there.

The event discards the message or action when the script returns:

- `false`, or
- the number `0` (a string that converts to 0, like `"0"`, counts too, and a number between -1 and 1, because the fraction is cut), or
- a table whose value at index 2 is `false` or `0`, or
- a table whose value at index 3 is `false` or `0`.

Any other return does not discard: `true`, `nil`, no return at all, a non-zero number, or any other value. If the function has an error, the error is reported and the event does not discard. Each error is sent as a private message from the operator chat bot to users from class `err_class` (set with `!luaerr`) up to class 10 when `log_level` is not 0, and it is written to the error log.

A table return can do more than discard:

    return { data, keep, stay }

| Index | Description |
|-------|-------------|
| 1 | String sent to the connection of the event, as it is and at once. No pipe is added, so end each protocol command with a pipe. It is sent even when the event discards. An empty string sends nothing. |
| 2 | `false` or `0` discards, as above. |
| 3 | `false` or `0` closes the connection of the event at once and discards. |

The values must have the number keys 1, 2 and 3; nil values are skipped, so `{ nil, false }` only discards. Index 1 and index 3 are used only when the event has a connection. Each event says which connection that is.

**Several scripts with the same event.** Every loaded script that has the function is called, in list order: scripts loaded at start in alphabetical order of file name, and scripts loaded later at the end of the list. All of them are called, even when an earlier script discards, and all of them get the same arguments. The event discards when at least one script discards. A script that is loaded or unloaded during an event is not called for that event. Other plugins are called for the same event too, and the hub discards when any of them discards.

## Main

Called once after the script is loaded, when the hub starts, or after `!luaload` and `!luareload`. The main chunk of the script, the code outside of functions, runs first. From this moment the script also gets events.

    function Main(file)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| file | Full path of the script file, same as `VH.ScriptName`. |

Return: not used.

## UnLoad

Called before the script is stopped: with `!luaunload` and `!luareload`, and for all scripts when the Lua plugin is unloaded, which also happens when the hub stops.

    function UnLoad()
        return true
    end

No parameters.

Return: not used.

## VH_OnNewConn

Called for every new connection right after the hub accepted it, before TLS detection, TLS handshake, host name lookup and `$Lock`, so a refused client learns nothing about the hub. For connections through an external TLS proxy, it runs after the proxy reports the real address.

    function VH_OnNewConn(ip, port, serv_ip, serv_port)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| ip | IP address of the client. |
| port | Port of the client, number as string. |
| serv_ip | Hub address that the client connected to. |
| serv_port | Hub port that the client connected to, number as string. |

Return: 0 discards: the hub closes the connection without sending anything of its own, and [VH_OnCloseConn](#vh_oncloseconn) is still called for it. Data from table index 1 is sent before the close, for example a reply of other protocol. Table index 3 closes the connection at once, without that data. Anything else lets the client in, then data from table index 1 goes out together with `$Lock`.

## VH_OnTLSHandshake

Called for a new TLS connection when the TLS handshake is done, after [VH_OnNewConn](#vh_onnewconn) and before `$Lock`. Plain connections do not get it. For connections through an external TLS proxy, it runs right after VH_OnNewConn when the proxy reports a TLS connection.

    function VH_OnTLSHandshake(ip, version)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| ip | IP address of the client. |
| version | TLS version, for example "1.3". |

Return: same as [VH_OnNewConn](#vh_onnewconn), 0 discards and the connection closes, data from table index 1 is sent before the close, encrypted. Anything else lets the client in.

## VH_OnCloseConn

Called when a connection closes, for every connection that went through [VH_OnNewConn](#vh_onnewconn), including the ones that a plugin or script refused there.

    function VH_OnCloseConn(ip, nick)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| ip | IP address of the client. |
| nick | Nick of the user. Only given when the client already sent `$ValidateNick`, nil otherwise. |

Return: not used.

## VH_OnCloseConnEx

Called right after [VH_OnCloseConn](#vh_oncloseconn), with the reason why the connection closes.

    function VH_OnCloseConnEx(ip, reason, nick)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| ip | IP address of the client. |
| reason | Close reason, number as string, see the table below. |
| nick | Nick of the user. Only given when the client already sent `$ValidateNick`, nil otherwise. |

| Reason | Meaning |
|--------|---------|
| 0 | Default, reason not known |
| 1 | Invalid user: bad nick, banned nick or IP and similar |
| 2 | Kicked |
| 3 | Redirected by an operator |
| 4 | User quit |
| 5 | Hub load is too high |
| 6 | Timeout |
| 7 | No action for too long |
| 8 | User limit |
| 9 | Share limit |
| 10 | No tag |
| 11 | Invalid tag |
| 12 | Wrong password |
| 13 | Error in login sequence |
| 14 | Syntax error in a message |
| 15 | Invalid key |
| 16 | Reconnect too fast |
| 17 | Clone |
| 18 | Same user connects twice |
| 19 | Bad nick: already used, too short and similar |
| 20 | No redirect |
| 21 | Closed by a plugin or script |

Return: not used.

## VH_OnParsedMsgChat

Called when a user sends a main chat message, after all checks of the hub: chat delay, gag, `mainchat_class`, same message flood, length and kick messages. Hub commands are not chat, they go to [VH_OnHubCommand](#vh_onhubcommand) and do not reach this event.

    function VH_OnParsedMsgChat(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the sender. |
| data | Chat text, without the `<nick> ` part in front. |

Return: 0 discards: the message is not sent to anyone. Anything else lets the hub send it to main chat. Table index 1 and 3 act on the sender.

## VH_OnParsedMsgPM

Called when a user sends a private message with `$To:`. For a PM to a bot (hub security, operator chat or a script bot), it is called before the bot gets the message. For a PM to a real user, it is called after all checks of the hub: gag, `private_class`, class difference, same message flood and length.

    function VH_OnParsedMsgPM(nick, data, to)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the sender. |
| data | Text of the message. |
| to | Nick of the receiver. |

Return: 0 discards: the message is not sent, and a bot does not get it, so hub commands in a PM to hub security are not run and the operator chat does not get the message. Anything else lets the hub deliver it. Table index 1 and 3 act on the sender.

## VH_OnParsedMsgMCTo

Called when a user sends a private main chat message with `$MCTo:`, after the same checks as for a private message.

    function VH_OnParsedMsgMCTo(nick, data, to)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the sender. |
| data | Text of the message. |
| to | Nick of the receiver. |

Return: 0 discards: the message is not sent. Anything else lets the hub send it: as it is to a client that supports `MCTo`, otherwise as a main chat message. Table index 1 and 3 act on the sender.

## VH_OnParsedMsgSearch

Called when a user searches with `$Search`, `$SA` or `$SP`, after the search checks of the hub, like rights, interval and flood.

    function VH_OnParsedMsgSearch(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| data | Search message. `$Search` is given as it is. A TTH search with `$SA <tth> <ip>:<port>` is given as `$Search <ip>:<port> F?T?0?9?TTH:<tth>`, and `$SP <tth> <nick>` as `$Search Hub:<nick> F?T?0?9?TTH:<tth>`. |

Return: 0 discards: the search is not sent to anyone. Anything else lets the hub send it. Table index 1 and 3 act on the user.

## VH_OnParsedMsgConnectToMe

Called when a user sends `$ConnectToMe` to connect to another user, after the hub checks the other user, rights, share, class difference and port. Requests for direct private chat go to [VH_OnParsedMsgCCPM](#vh_onparsedmsgccpm) instead.

    function VH_OnParsedMsgConnectToMe(nick, other, ip, port)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the sender. |
| other | Nick of the user to connect to. |
| ip | IP address in the message. |
| port | Port in the message, as it is sent, so it can end with protocol flags like `S`, `N` or `R`, and for NAT requests also contain the extra nick. |

Return: 0 discards: the request is not sent to the other user. Anything else lets the hub check the IP address and send it. Table index 1 and 3 act on the sender.

## VH_OnParsedMsgRevConnectToMe

Called when a passive user sends `$RevConnectToMe` to another user, after the same kind of checks as for `$ConnectToMe`. Requests for direct private chat go to [VH_OnParsedMsgCCPM](#vh_onparsedmsgccpm) instead.

    function VH_OnParsedMsgRevConnectToMe(nick, other)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the sender. |
| other | Nick of the user that is asked to connect. |

Return: 0 discards: the request is not sent. Anything else lets the hub send it. Table index 1 and 3 act on the sender.

## VH_OnParsedMsgCCPM

Called when a user asks for direct private chat with another user, with `P` in `$ConnectToMe` or `$RevConnectToMe`, after the hub checks the other user, private chat rights of both, flood and form. Answers of the other client are requests too. These requests do not reach [VH_OnParsedMsgConnectToMe](#vh_onparsedmsgconnecttome) and [VH_OnParsedMsgRevConnectToMe](#vh_onparsedmsgrevconnecttome). See [What is $CCPM?](Verlihub-FAQ's#what-is-ccpm).

    function VH_OnParsedMsgCCPM(nick, other, ip, port, passive)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the sender. |
| other | Nick of the other user. |
| ip | IP address in `$ConnectToMe`, empty for `$RevConnectToMe`. |
| port | Port number in `$ConnectToMe`, without protocol flags, empty for `$RevConnectToMe`. |
| passive | `"1"` when sender is passive: `$RevConnectToMe` or NAT form of `$ConnectToMe`, `"0"` otherwise. |

Return: 0 discards: the request is not sent, sender gets `$CCPM <other> denied` and sends its private messages through the hub. Anything else lets the hub send it. Table index 1 and 3 act on the sender.

## VH_OnParsedMsgSR

Called when a passive search result `$SR` is sent through the hub, after the hub found the receiver online.

    function VH_OnParsedMsgSR(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user that sends the result. |
| data | The whole `$SR` message, including the receiver nick at its end. |

Return: 0 discards: the result is not sent to the receiver. Anything else lets the hub send it, within the `max_passive_sr` limit. Table index 1 and 3 act on the sender.

## VH_OnParsedMsgMyINFO

Called for every `$MyINFO` of a user, after the checks of the hub: tag, share and user limits. For the first `$MyINFO` it is called after [VH_OnFirstMyINFO](#vh_onfirstmyinfo).

    function VH_OnParsedMsgMyINFO(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| data | The whole `$MyINFO` message. |

Return: 0 discards: the hub ignores this `$MyINFO`, it is not saved and not sent to others. When it is the first one, the login does not go on, so the user is dropped later by the `$MyINFO` timeout. Anything else lets the hub process it. Table index 1 and 3 act on the user.

## VH_OnFirstMyINFO

Called for the first `$MyINFO` of a user during login, after the tag and share checks and the share ban check.

    function VH_OnFirstMyINFO(nick, desc, speed, email, share)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| desc | Description, including the tag. |
| speed | Connection speed, with the status flag byte at its end. |
| email | E-mail address. |
| share | Share size in bytes, number as string. |

Return: 0 discards: the hub closes the connection after 1 second, with close reason 2 and without a message. Anything else lets the login go on. Table index 1 and 3 act on the user.

## VH_OnParsedMsgValidateNick

Called when a client sends `$ValidateNick`, after the hub checked the nick and created the user.

    function VH_OnParsedMsgValidateNick(data, ip)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| data | The whole message, `$ValidateNick <nick>`. |
| ip | IP address of the client. |

Return: 0 discards: the hub closes the connection at once with close reason 21. Anything else lets the login go on. Table index 1 and 3 act on the client.

## VH_OnParsedMsgAny

Called for every message from a client that already sent `$ValidateNick`, before the hub handles it. This includes empty keep-alive messages.

    function VH_OnParsedMsgAny(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| data | The whole message, empty for a keep-alive. |

Return: 0 discards: the hub ignores the message, without a reply. Anything else lets the hub handle it. Table index 1 and 3 act on the user.

## VH_OnParsedMsgAnyEx

Called for every message from a client that has not sent `$ValidateNick` yet, before the hub handles it. The `$ValidateNick` message itself comes here too.

    function VH_OnParsedMsgAnyEx(ip, data, port, serv_port)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| ip | IP address of the client. |
| data | The whole message. |
| port | Port of the client, number as string. |
| serv_port | Hub port that the client connected to, number as string. |

Return: 0 discards: the hub closes the connection at once with close reason 21. Anything else lets the hub handle the message. Table index 1 and 3 act on the client.

## VH_OnParsedMsgSupports

Called when a client sends `$Supports`, before the hub sends its own `$Supports` reply.

    function VH_OnParsedMsgSupports(ip, data, back)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| ip | IP address of the client. |
| data | The whole `$Supports` message of the client. |
| back | Features that the hub puts into its `$Supports` reply, separated by spaces. |

Return: 0 discards: the hub does not send its `$Supports` reply, the login goes on. Anything else lets the hub send it. Table index 1 and 3 act on the client.

## VH_OnParsedMsgMyHubURL

Called when a client sends `$MyHubURL`, the hub address it uses to connect.

    function VH_OnParsedMsgMyHubURL(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| data | The whole `$MyHubURL` message. |

Return: 0 discards: the hub closes the connection at once with close reason 21. Anything else lets the login go on. Table index 1 and 3 act on the user.

## VH_OnParsedMsgExtJSON

Called when a user sends `$ExtJSON`, if `disable_extjson` is off and the hub load allows it.

    function VH_OnParsedMsgExtJSON(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| data | The whole `$ExtJSON` message. |

Return: 0 discards: the message is not saved and not sent to other users. Anything else lets the hub save it and send it to users that support ExtJSON, when it differs from the last one. Table index 1 and 3 act on the user.

## VH_OnParsedMsgBotINFO

Called when a pinger sends `$BotINFO`.

    function VH_OnParsedMsgBotINFO(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the pinger. |
| data | The whole `$BotINFO` message. |

Return: 0 discards: the hub closes the connection at once with close reason 21. Anything else lets the hub answer with the hub information. Table index 1 and 3 act on the pinger.

## VH_OnParsedMsgVersion

Called when a client sends `$Version` during login.

    function VH_OnParsedMsgVersion(ip, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| ip | IP address of the client. |
| data | The whole `$Version` message. |

Return: 0 discards: the hub closes the connection at once with close reason 21. Anything else lets the login go on. Table index 1 and 3 act on the client.

## VH_OnParsedMsgMyPass

Called when a client sends `$MyPass`, before the hub checks or sets the password. This is the password at login and also the reply when the hub asks for a new password. The password itself is not given.

    function VH_OnParsedMsgMyPass(nick)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |

Return: 0 discards: the hub closes the connection at once with close reason 21. Anything else lets the hub check the password. Table index 1 and 3 act on the user.

## VH_OnUnknownMsg

Called when a client sends a message that the hub does not know. Empty keep-alive messages do not come here.

    function VH_OnUnknownMsg(who, data, inlist, ip)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| who | Nick of the user when `inlist` is `"1"`, IP address of the client when `inlist` is `"0"`. |
| data | The whole message. |
| inlist | `"1"` when the user is logged in and in the user list, `"0"` otherwise. |
| ip | IP address of the user. Only given when `inlist` is `"1"`, nil otherwise. |

Return: not used, the hub ignores unknown messages anyway.

## VH_OnOperatorCommand

Called when a user with class 3 or more sends a command that starts with a character of `cmd_start_op` (by default `!`), in main chat or in a private message to hub security. It is called only when [VH_OnHubCommand](#vh_onhubcommand) did not discard it. The commands of the Lua plugin itself, like `!luaload`, are run by the plugin and do not come here.

    function VH_OnOperatorCommand(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the operator. |
| data | The whole command, with its first character. |

Return: 0 discards: the hub does not run the command and sends nothing, so the script should answer the user itself. Anything else lets the hub run it as an operator or user command. Table index 1 and 3 act on the operator.

## VH_OnUserCommand

Called when a user sends a command that starts with a character of `cmd_start_user` (by default `+`), in main chat or in a private message to hub security. Operators get here too with these commands. It is called only when [VH_OnHubCommand](#vh_onhubcommand) did not discard it.

    function VH_OnUserCommand(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| data | The whole command, with its first character. |

Return: 0 discards: the hub does not run the command and sends nothing, so the script should answer the user itself. Anything else lets the hub run it. Table index 1 and 3 act on the user.

## VH_OnHubCommand

Called for every hub command, before [VH_OnOperatorCommand](#vh_onoperatorcommand) and [VH_OnUserCommand](#vh_onusercommand). It is also called for the commands of the Lua plugin itself.

    function VH_OnHubCommand(nick, data, op, pm)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| data | The whole command, with its first character. |
| op | `"1"` for an operator command (class 3 or more and a `cmd_start_op` character), `"0"` for a user command. |
| pm | `"1"` when the command came in a private message to hub security, or from `VH:ParseCommand` with pm set, `"0"` for main chat. |

Return: 0 discards: the hub does not run the command, does not call `VH_OnOperatorCommand` or `VH_OnUserCommand`, and sends nothing. Anything else lets the hub go on. Table index 1 and 3 act on the user.

## VH_OnOperatorKicks

Called when an operator kicks a user with a kick command, a kick message in main chat, or with `VH:KickUser`. It runs after the hub checked that the user is online and that the operator may kick the user. The protocol command `$Kick` does not come here.

    function VH_OnOperatorKicks(op, nick, reason)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| op | Nick of the operator. |
| nick | Nick of the user to kick. |
| reason | Kick reason, can be empty. |

Return: 0 discards: the user is not kicked, and the operator gets "Your action was blocked by a plugin.". Anything else lets the hub kick the user. Table index 1 and 3 act on the operator, if the operator is a real user.

## VH_OnOperatorDrops

Called when an operator drops a user with the `!drop` command, after the same checks as for a kick.

    function VH_OnOperatorDrops(op, nick, reason)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| op | Nick of the operator. |
| nick | Nick of the user to drop. |
| reason | Reason, can be empty. |

Return: 0 discards: the user is not dropped, and the operator gets "Your action was blocked by a plugin.". Anything else lets the hub drop the user. Table index 1 and 3 act on the operator.

## VH_OnValidateTag

Called for every `$MyINFO` of a user, after the tag check of the hub passed. When the hub does not check the tag of this user, for example because of `tag_min_class_ignore`, it is still called.

    function VH_OnValidateTag(nick, tag)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| tag | The whole tag from the description, for example `<++ V:0.868,M:A,H:1/0/0,S:3>`, empty when there is none. |

Return: 0 discards: the hub closes the connection after 1 second with close reason 11, without a message. Anything else lets the hub go on with the `$MyINFO`. Table index 1 and 3 act on the user.

## VH_OnUserInList

Called during login, right after the user is added to the user list, before the hub shows the user to others and sends the hub name.

    function VH_OnUserInList(nick, ip)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| ip | IP address of the user. |

Return: 0 discards: the hub closes the connection at once with close reason 21. Anything else lets the login go on. Table index 1 and 3 act on the user.

## VH_OnUserLogin

Called when the login of a user is done, after the hub sent the topic, user information and welcome message to the user.

    function VH_OnUserLogin(nick, ip)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| ip | IP address of the user. |

Return: 0 discards: the hub closes the connection at once with close reason 21. Anything else keeps the user. Table index 1 and 3 act on the user.

## VH_OnUserLogout

Called when a user that finished login is removed from the user list, before the hub sends `$Quit` to others.

    function VH_OnUserLogout(nick, ip)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| ip | IP address of the user. |

Return: not used.

## VH_OnCloneCountLow

Called during login at the first `$MyINFO`, when clone detection is on (`clone_detect_count` is not 0) and the user class is not above `max_class_check_clone`. It is called for each online user with the same IP address and the same `$MyINFO` (the nick and the `M:` and `H:` values of the tag are not compared), as long as the number of found clones is below `clone_detect_count`.

    function VH_OnCloneCountLow(nick, clone, count)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the new user. |
| clone | Nick of the online user that has the same information. |
| count | Number of clones found so far, number as string. |

Return: 0 discards: the user is handled as a clone. The hub reports it to the operator chat when `clone_detect_report` is on, adds the temporary bans set with `clone_det_tban_time` and `clone_ip_tban_time`, and closes the connection after 1 second with "You are already in the hub using another nick" and close reason 17. Anything else lets the hub look further. Table index 1 and 3 act on the new user.

## VH_OnTimer

Called by the main timer of the hub, every `adv_timer_serv_period` seconds (by default every second). Script commands that wait for delivery are sent right before it, see [VH_OnScriptCommand](#vh_onscriptcommand).

    function VH_OnTimer(msec)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| msec | Current time of the hub in milliseconds since 1970-01-01, number as string. |

Return: not used.

## VH_OnNewReg

Called before a new user is registered: by an operator with `!regnew`, or by the user with `+regme`.

    function VH_OnNewReg(nick, class, op)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick to register. |
| class | Class to register with, number as string. With `+regme` it is `autoreg_class`. |
| op | Nick of the operator. With `+regme` it is the nick of the user. |

Return: 0 discards: the user is not registered. With `!regnew` the operator gets "Your action was blocked by a plugin.", with `+regme` the hub sends nothing, so the script should answer. Anything else lets the hub register the user. Table index 1 and 3 act on the user who runs the command.

## VH_OnDelReg

Called before a registered user is deleted: by an operator with `!regdelete`, or by the user with `+unregme` when `autounreg_class` allows it.

    function VH_OnDelReg(nick, class, op)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick to delete. |
| class | Current class of the registered user, number as string. |
| op | Nick of the operator. With `+unregme` it is the nick of the user. |

Return: 0 discards: the user stays registered. With `!regdelete` the operator gets "Your action was blocked by a plugin.", with `+unregme` the hub sends nothing. Anything else lets the hub delete the registration. Table index 1 and 3 act on the user who runs the command.

## VH_OnBadPass

Called when a registered user sends a wrong password.

    function VH_OnBadPass(nick, ip)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user. |
| ip | IP address of the user. |

Return: 0 discards: the hub does not add the temporary IP ban for `pwd_tmpban` seconds. Anything else lets the hub add it. In both cases the login fails: the user gets "You've been temporarily banned due to incorrect password." and `$BadPass`, and the connection closes after 1 second with close reason 12. Table index 1 and 3 act on the user.

## VH_OnNewBan

Called before an operator adds a ban with a ban command, like `!ban`, `!banip` or `!bannick`. Kicks with ban and `VH:Ban` do not come here.

    function VH_OnNewBan(ip, nick, host, share, range_min, range_max, type, date_end, reason, op)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| ip | Banned IP address, empty when not used. For host and range bans it is the value given to the command. |
| nick | Banned nick, empty when not used. |
| host | Banned host, empty when not used. |
| share | Banned share size in bytes, number as string, empty when not used. |
| range_min | First IP address of a range ban, empty when not used. |
| range_max | Last IP address of a range ban, empty when not used. |
| type | Ban type, number as string: 0 nick and IP, 1 IP, 2 nick, 3 IP range, 4 host level 1, 5 host level 2, 6 host level 3, 7 share, 8 nick prefix, 9 reverse host level 1. |
| date_end | End of the ban in seconds since 1970-01-01, number as string, `"0"` for a permanent ban. |
| reason | Ban reason. |
| op | Nick of the operator. |

Return: 0 discards: no ban is added, and the operator gets "Your action was blocked by a plugin.". Anything else lets the hub add the ban and drop all online users it matches, see [VH:Ban](API-Lua-Methods#vhban) for the rules. Table index 1 and 3 act on the operator.

The type is the same number that the hub saves in the ban_type column and that [VH:Ban](API-Lua-Methods#vhban) takes.

## VH_OnUnBan

Called before an operator removes a ban with an unban command, like `!unban`.

    function VH_OnUnBan(value, op, reason)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| value | The value given to the command: nick, IP address or other value, depending on the command. |
| op | Nick of the operator. |
| reason | Reason, `No reason specified` when none is given. |

Return: 0 discards: no ban is removed, and the operator gets "Your action was blocked by a plugin.". Anything else lets the hub remove the matching bans. Table index 1 and 3 act on the operator.

## VH_OnSetConfig

Called before a config variable is changed: with `!set`, the topic command, `VH:SetConfig`, or any other change made by the hub or a plugin, like `!lualog`.

    function VH_OnSetConfig(nick, conf, var, val_new, val_old, type)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the user who changes it. When no user changes it, like with `VH:SetConfig`, it is the hub security nick. |
| conf | Config name, for example the main config `config` or a plugin config like `pi_lua`. |
| var | Variable name. |
| val_new | New value, already converted to the type of the variable, so for example a boolean comes as `1` or `0`. |
| val_old | Old value, empty when the variable does not exist yet. |
| type | Type of the variable, number as string: 1 bool, 2 char, 3 int, 4 unsigned int, 5 long, 6 unsigned long, 7 C string, 8 time, 9 long long, 10 unsigned long long, 12 string, 13 double. `"-1"` when the variable does not exist. Variables of other configs than the main config are strings (12). |

Return: 0 discards. For a main config variable the old value stays and nothing is saved. For an unknown main config variable nothing is saved anyway, 0 only keeps the hub from logging the error. For other configs the value is not saved. Anything else lets the hub save the value. Table index 1 and 3 act on the user who changes it. Also see `VH.HubSec` and `VH.OpChat` in [Global values](#global-values).

## VH_OnUpdateClass

Called before an operator changes the class of a registered user with `!regclass`.

    function VH_OnUpdateClass(nick, old_class, new_class, op)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the registered user. |
| old_class | Current class, number as string. |
| new_class | New class, number as string. |
| op | Nick of the operator. |

Return: 0 discards: the class does not change, and the operator gets "Your action was blocked by a plugin.". Anything else lets the hub change it. Table index 1 and 3 act on the operator.

## VH_OnScriptCommand

Called when a script sends a command to all scripts with `VH:ScriptCommand`. The command is delivered on the next timer, right before [VH_OnTimer](#vh_ontimer), or at once when the instant argument is set. Every script gets it, also the one that sent it.

    function VH_OnScriptCommand(cmd, data, plugin, script)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| cmd | Command name given by the sender. |
| data | Data given by the sender. |
| plugin | Plugin of the sender, `lua` for Lua scripts. |
| script | Full path of the script that sent it. |

Return: not used.

## VH_OnCtmToHub

Called when `detect_ctmtohub` is on and a client sends `$MyNick` and `$Lock` to the hub, as if the hub were another client. This happens when a client connects to the hub because of a fake connection request. It is not called for connections to `listen_ip6`, those are only counted in DDoS detection.

    function VH_OnCtmToHub(nick, ip, port, serv_port, ref)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick from `$MyNick`. |
| ip | IP address of the client. |
| port | Port of the client, number as string. |
| serv_port | Hub port that the client connected to, number as string. |
| ref | Hub address from `Ref=` in the lock, in lower case without the protocol part, empty when there is none. |

Return: 0 discards: the connection is not added to the list for DDoS detection and the hub does not send `$Error CTM2HUB`. Anything else lets the hub do both. In both cases the connection closes after 500 milliseconds with close reason 20. Table index 1 and 3 act on the client.

## VH_OnOpChatMessage

Called after a message was sent to the operator chat: by a user who writes to the operator chat bot, or by the hub, for example user reports and database or DDoS notices. Messages sent with `VH:SendToOpChat` and operator chat commands that start with `+` do not come here.

    function VH_OnOpChatMessage(nick, data)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the sender, or the operator chat nick for hub messages. |
| data | Text of the message. |

Return: not used, the message is already sent.

## VH_OnPublicBotMessage

Called after the hub sent a main chat message from hub security or a bot to users: for example the welcome message, kick notices, triggers and the hub stop notice. Messages sent by scripts do not come here.

    function VH_OnPublicBotMessage(nick, data, min_class, max_class)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| nick | Nick of the sender. |
| data | Text of the message. |
| min_class | Lowest class that got the message, number as string. |
| max_class | Highest class that got the message, number as string. |

Return: not used, the message is already sent.

## VH_OnUnLoad

Called when the hub stops, before the plugins are unloaded, and also when the hub crashes. [UnLoad](#unload) of each script runs after it when the hub stops normally.

    function VH_OnUnLoad(code)
        return true
    end

| Parameter | Description |
|-----------|-------------|
| code | `"0"` when the hub stops normally, `"9"` when it ends because of a crash or a signal. |

Return: not used.
