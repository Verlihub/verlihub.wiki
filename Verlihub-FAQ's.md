Frequently asked questions about Verlihub 2.0.0.0.

Which port should the hub use?
==================

DC clients use port 411 when address has no port. Normal user can not listen on ports below 1024, so installation offers 4111 for normal user and 411 for super user. Users then connect to `dchub://<host>:4111`.

Change port in the hub with `!set listen_port <port>`, more ports with `!set extra_listen_ports <port> <port>`, then restart the hub. From command line, also when hub is not running:

    verlihub --modport /path/to/config 411 4111

To keep the hub on 4111 and still accept 411, forward port 411 to 4111 in firewall.

How do I start and stop the hub?
==================

| Task | Command |
|------|---------|
|Start in background with watchdog|`verlihub --run [config]`|
|Stop|`verlihub --stop [config]` or `!quit` in the hub|
|Restart|`verlihub --restart [config]` or `!restart` in the hub|
|Check|`verlihub --status [config]`|
|Run in front, see log in console|`verlihub -d /path/to/config`, stop with Ctrl+C|

Old `vh` commands keep working, for example `vh -r`. See [Utilities](Verlihub-Utilities).

How do I run more hubs?
==================

Each hub needs its own configuration folder and its own database. Install each with `verlihub --install`, then manage them together with `verlihub -m`, see [Multiple hubs](Verlihub-Utilities#multiple-hubs).

How do I start the hub with system?
==================

Use systemd service file `scripts/verlihub.service` from the source, see [Start with system](Verlihub-Utilities#start-with-system).

How do users connect with TLS?
==================

Hub accepts plain and TLS connections on same ports, `tls_enable` is on by default. Users connect to `nmdcs://<host>:<port>`. When certificate `hub.crt` in configuration folder is missing or expired, hub creates new self signed one. Set `tls_only_mode` to accept only TLS connections. See [TLS](Variable-List#tls).

I forgot the master password, what now?
==================

Register new master account from command line, log in with it and set password of old account with `!regpass`:

    verlihub --adduser "[SU]Rescue" secret 10 /path/to/config

Remove the rescue account afterwards with `!regdel`.

Where are the logs?
==================

Hub started with `--run` writes to `log` and `err` files in configuration folder. Previous run is kept in `log.old` and `err.old`. More detail with `log_level`, see [Logging and lookups](Variable-List#logging-and-lookups).

Why does !sysinfo show "No rights" for MySQL memory?
==================

MySQL server tells its memory usage only in `performance_schema`, database account of the hub needs permission to read it. `verlihub --install` gives it when it creates the account with administrator credentials, older accounts don't have it. Run once as database administrator, with your account name and host from `dbconfig`:

    GRANT SELECT ON performance_schema.memory_summary_global_by_event_name TO 'verlihub'@'localhost';

Hub restart is not needed. MariaDB server needs no extra permission. When it shows "Not available", memory instruments of `performance_schema` are disabled on the server. See [Installation](Installation).

How do I upgrade from version 1.x?
==================

  * Build and install new version, see [Installation](Installation), then restart the hub. Hub updates its tables by itself on start.
  * `vh` and `vhm` are now links to `verlihub` and old commands keep working, shell scripts are removed.
  * Only Lua and Plugman plugins are left, see [Plugins](Plugins).
  * External TLS proxy is not needed anymore, hub has native TLS. When hub was behind local proxy with `listen_ip` set to `127.0.0.1`, first start sets it to `0.0.0.0` and empties `tls_listen_ip`, stop old proxy then. To keep using the proxy, set both back to `127.0.0.1`. Hub built without TLS support keeps the proxy setup as it is.
  * Read `ChangeLog.md` for all changes.

Git pull fails with "failed to encode" for Russian help files
==================

Older source had Russian help files in repository in wrong encoding. In clone of such version, `git` shows them as changed and refuses `git pull` and `git reset --hard` with:

    error: failed to encode 'share/config/ru/help_op' from UTF-8 to cp1251

Turn off encoding of these files for one update, then turn it on again, in source folder:

    echo 'share/config/ru/* -working-tree-encoding' >> .git/info/attributes
    git reset --hard
    git pull
    sed -i '/working-tree-encoding/d' .git/info/attributes
    rm share/config/ru/help_*
    git checkout -- share/config/ru

Afterwards `git status` shows no changes and Russian help files are in CP1251 again. Your own changes in source are dropped by these steps, save them first.

What is $PortTest?
==================

Client asks the hub if its ports can be reached from outside, and how others see its address. The hub needs no configuration for this, and `send_user_ip` can stay off, because the address comes with the answer. Client developers can add this in any NMDC client, full description is in [NMDC protocol](https://dc-protocols.github.io/NMDC.html#_porttest), extension `PortTest`.

Client and hub state `PortTest` in `$Supports`, the hub disconnects a client that sends the command without it. After login, client sends its TCP, TLS and UDP port:

    $PortTest 412 413 414|

The hub answers with address it sees, tries to connect to both TCP ports, sends a token to the UDP port three times, half a second apart, and tells the results:

    $PortTest ip 203.0.113.2|
    $PortTest 412 ok|
    $PortTest 413 fail|
    $PortTest 414 udp 0123456789abcdef0123456789abcdef|

UDP packet to the client has same token, so client itself sees if it arrived:

    $PortTest 0123456789abcdef0123456789abcdef|

When too many tests are running, or the same connection asks again within a minute, the hub answers `$PortTest busy|`; the client keeps its last result and asks again later.

Client that got everything through can use active mode on this hub, otherwise it uses passive mode on this hub.

The hub connects only to the address of the user who asked, closes each connection without sending anything, and runs one test per minute for one connection. `int_flood_ping_period`, `int_flood_ping_limit` and `proto_flood_ping_action` limit the command, see [Variable list](Variable-List).

What is $FDCX?
==================

Users tell their FDCX wallet address, so others can send them FDCX coins, for example tips, or a hub script can pay for registration. The hub passes addresses of users and can tell an address of its own, so users can tip the hub too; it has no wallet and never holds coins. Full description is in [NMDC protocol](https://dc-protocols.github.io/NMDC.html#_fdcx), extension `FDCX`. On ADC hubs clients use the `FX` and `KP` fields of `INF` instead, the hub needs nothing for that.

FDCX is on by default, `disable_fdcx` turns it off. Client and hub state `FDCX` in `$Supports`, a client states it only when it shares an address. Hub with FDCX off does not announce it, and `$FDCX` from a client that did not agree it with the hub is an unknown command.

Client sends its address with the keyprint of its own TLS certificate, it can do that before login ends and again whenever one of them changes. Nothing after the command removes the address:

    $FDCX fdcx1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq98qp4q SHA256/AJVNTMKKORJ3OSENVIGGVS6CLCYVA32SYRA4PRDFI5GBUVSDST7Q|
    $FDCX |

The hub checks that the address is a valid FDCX mainnet address (`fdcx1` with right checksum) and that the keyprint is `SHA256/` with 52 Base32 characters, stores the address in lower case and sends both with the nick to users who agreed FDCX. A right address of the FDCX testnet (`tfdcx1` or `rfdcx1`) is not passed on, the user gets a note in main chat and stays connected; a command of any other form closes the connection:

    $FDCX Nick fdcx1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq98qp4q SHA256/AJVNTMKKORJ3OSENVIGGVS6CLCYVA32SYRA4PRDFI5GBUVSDST7Q|
    $FDCX Nick|

A user who logs in gets addresses of all users online in one command, each entry ends with `$$`, like the `$UserIP` list:

    $FDCX Nick fdcx1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq98qp4q SHA256/AJVNTMKKORJ3OSENVIGGVS6CLCYVA32SYRA4PRDFI5GBUVSDST7Q$$Other fdcx1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq98qp4q SHA256/S3MWGLZWGVSMYMBSKIKATTZCVBJPEAZO5QEZ5VMWPQGQADHMMB5A$$|

Clients check an address with the client of that user before they pay, that client must show the certificate with the keyprint the hub passed on. When two users can not connect to each other, one asks the other to meet at the FDCX relay, the hub passes the request with nick of the sender to the user only when both agreed FDCX:

    $FDCXR Nick 0123456789abcdef0123456789abcdef|

Scripts read an address with `VH:GetUserFDCX`, see [Lua Methods](API-Lua-Methods). `int_flood_ping_period`, `int_flood_ping_limit` and `proto_flood_ping_action` limit both commands, and `$FDCXT` below, each counted separately, see [Variable list](Variable-List).

How do users tip the hub?
==================

Set `fdcx_address` to an FDCX mainnet address of the hub owner (starts with `fdcx1`, a testnet address is refused with a message). Users with FDCX get it after login, and at once when it changes, with the smallest tip in whole coins that the hub thanks for, from `fdcx_mention`:

    $FDCXH fdcx1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq98qp4q 5|
    $FDCXH |

The second line goes when the address is removed or is not a valid FDCX mainnet address. Clients offer "Send FDCX" for the hub itself then.

When the payment went out, the client of the payer sends its transaction id. The hub asks the FDCX explorer `https://explorer.feardc.net` about it on its own thread, again every 30 seconds while it waits for 3 confirmations (about 3 minutes), at most 10 minutes:

    $FDCXT 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef|

The security bot thanks the payer in main chat with a link to the payment, so every user sees it, also users of other clients. That happens only when the payment has 3 confirmations, so one replaced block can not take back a tip that was already thanked for, pays at least `fdcx_mention` coins to the address of the hub, is not older than an hour, and its memo names the nick that sent the notice. Clients like FearDC put that memo into every payment: `feardc:` and 16 bytes of SHA-256 over the hub name, a zero byte and the nick, so nobody can announce the payment of another user or a payment that never happened. Each payment is announced once. Otherwise the payer gets the reason in main chat.

The memo uses `hub_name` as the hub sends it in `$HubName`, a change of `hub_name` goes to all users at once. A script that sends another `$HubName` makes memos of clients differ from what the hub expects, then tips are not announced. `fdcx_mention` set to `0` turns announcements off, the hub never asks the explorer then.

The answer of the explorer is all that proves a payment, so the hub checks its certificate and name with the trusted certificates of the system, on Windows with the root store of Windows. An explorer the hub can not trust gives no announcements, the hub log tells why. Announced payments are kept for four hours in the file `fdcx_tips` of the config folder, so a restart does not announce one again. A payment that pays too little, goes elsewhere or names another user is refused at once, also before its block. At most 10 tips are checked at once, 2 of them from one user and 2 from one address, IPv6 counted by its /64. An address whose notice was no payment of its sender to this hub, for example an unknown or foreign transaction, is not checked again for 10 minutes.

What is $CCPM?
==================

Direct private chat between two clients over TLS, like CCPM of ADC hubs. Messages go straight from client to client, the hub only allows or refuses each channel. Full description is in [NMDC protocol](https://dc-protocols.github.io/NMDC.html#_ccpm), extension `CCPM`.

CCPM is on by default, `disable_ccpm` turns it off. Client and hub state `CCPM` in `$Supports`, the hub only together with `TLS`. A client asks for a channel with `P` right before `S` of the port in `$ConnectToMe`, or with word `P` after the nick in `$RevConnectToMe`:

    $ConnectToMe john 192.168.1.3:412PS|
    $RevConnectToMe peter john P|

Hub adds the sender's nick to each `$ConnectToMe` with `P` it passes on, so the other client knows who asked. Hub checks each request like a private message in both directions, because channel carries messages both ways: rights to use private chat, `private_class`, `classdif_pm`. Request counts in the same flood protection, `int_flood_to_*` and `proto_flood_to_action` from one user and `int_flood_all_to_*` from all users, and not as `$ConnectToMe` or `$RevConnectToMe`. Answer of the other client to each request within 60 seconds is not counted. Changes of `disable_ccpm` apply to next request at once. Client that sends request with `P` without agreed `CCPM`, or malformed request, is disconnected with a message. Download rules like minimum share or chat only mode do not apply. When the hub refuses, the user gets same message as for `$To` or `$RevConnectToMe`, for example when gagged or both users are passive, the client gets the reason and sends its private messages through the hub instead. Answer of the other client gets only the reason:

    $CCPM john off|
    $CCPM john unreachable|
    $CCPM john denied|

`off` means CCPM is turned off, other user is offline, a bot or sender itself, or has no CCPM or no fitting TLS, `unreachable` means both users are passive without NAT of both, `denied` means one of both users may not use private chat with the other, or flood protection stopped the request, or a script refused it in [VH_OnParsedMsgCCPM](API-Lua-Events#vh_onparsedmsgccpm). The hub never sees messages of a channel, clients use their own flood protection there.

What is $Avatar?
==================

Users show a picture next to their nick, and the hub shows its own picture, like in messengers. The hub passes only the hash of a user's picture, clients get the picture itself from each other. Full description is in [NMDC protocol](https://dc-protocols.github.io/NMDC.html#_avatar), extension `Avatar`.

Avatar is on by default, `disable_avatar` turns it off. Client and hub state `Avatar` in `$Supports`. Hub with Avatar off does not announce it, and `$Avatar` from a client that did not agree it with the hub is an unknown command.

Client sends the TTH of its picture, 39 Base32 characters in upper case, it can do that before login ends and again whenever the picture changes. Nothing after the command removes the avatar:

    $Avatar ZXOJ3CT5RY4WTQ3IPOGKXGHNRTVJ7FLX3SHMZ2Q|
    $Avatar |

The hub checks the form of the TTH and sends it with the nick to users who agreed Avatar. Each user entry ends with `$$`, also a single one, and nick alone means the user removed it:

    $Avatar Nick ZXOJ3CT5RY4WTQ3IPOGKXGHNRTVJ7FLX3SHMZ2Q$$|
    $Avatar Nick$$|

A user who logs in gets the hashes of all users online in one command, like the `$UserIP` list:

    $Avatar Nick ZXOJ3CT5RY4WTQ3IPOGKXGHNRTVJ7FLX3SHMZ2Q$$Other 2SZHDJ6LV5YRUMH4UUTLGNLNKAMJMCYSWOUH6EI$$|

The avatar of the hub is `hub_icon_url`, the same picture that hublist pingers get. The hub sends it without `$$` at login when it is an `http://` or `https://` address, and to all users with Avatar at once when it changes, empty removes it:

    $Avatar https://www.example.com/images/myicon.png|
    $Avatar |

`int_flood_ping_period`, `int_flood_ping_limit` and `proto_flood_ping_action` limit the command, see [Variable list](Variable-List).

Which characters can not be in a nick?
==================

No nick, also no registered one, may have space, `$`, `|`, `<`, `>` or a control character (bytes 1 to 31 and 127, for example tab, line breaks, escape and delete). Such characters let a nick look like another one, hide it from clients or break logs. The hub refuses the login with "Your nick contains forbidden characters.", clients with NickRule get the bytes in `$NickRule` before login and in `$BadNick` after a refusal. NMDC is one byte per character in the codepage of the hub, so bytes above 127 are letters and are allowed. `nick_chars` can limit nicks of unregistered users further, see [Users](Users).

The zero byte is no part of NMDC at all, in no command. The hub removes zero bytes at the end of a command, a zero byte inside a command closes the connection as a syntax error, and `nullchars_report` reports it to OpChat. Only `$Lock` is cut at its zero byte, because some clients send one in it.

Where do I get help?
==================

  * Support hub: `nmdcs://hub.verlihub.net:7777`
  * Issues: [GitHub](https://github.com/verlihub/verlihub/issues)
