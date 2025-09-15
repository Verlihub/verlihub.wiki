Verlihub allows to redirect incoming users or users already in the hub. Starting from Verlihhub 0.9.8e redirect system **has been changed**  so make sure to read correct section.

# Custom Redirect Commands
==================

Verlihub since version 0.9.8e let you create custom redirects. The big difference from old redirect system is that users can be redirected to different hub address depending on events happening in the hub. For example in some cases you would like to redirect banned users to an hub and redirect users, who cannot join the hub because it is full, to another one.

These are the commands available to use with custom redirects:

| Command                                                                                                                | Description                                                                                      |
|------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| `!lstredirect`                                                                                                         | List of available redirects                                                                      |
| `!addredirect <host:port> [ -e <enable/disable> ] [ -a <time start> ] [ -z <time end> ] [ -c <:cc:> ] [ -f <flags> ] [ -s <unsecure/secure/any> ] [ -g <share> ]` | Add a new redirect. See below for more information regarding these parameters                   |
| `!modredirect <host:port> [ -e <enable/disable> ] [ -a <time start> ] [ -z <time end> ] [ -c <:cc:> ] [ -f <flags> ] [ -s <unsecure/secure/any> ] [ -g <share> ]` | Change an existing redirect. See below for more information regarding these parameters          |
| `!delredirect <host:port>`                                                                                             | Remove a redirect                                                                                |
| `!hredirect`                                                                                                           | Show a help message and a list of available redirect flags                                       |

Here there is a explanation of command parameters:

# Redirect Options

| Option                  | Default | Description                                                                                                        |
|--------------------------|:-------:|--------------------------------------------------------------------------------------------------------------------|
| **`<host:port>`**        |    –    | The address of the hub with port to redirect the users (e.g., `myhub.no-ip.org:4511`). If the port is `411`, optional. |
| **`-e <enable/disable>`**|   `1`   | Enable or disable the redirect. Use `1` to enable, `0` to disable.                                                 |
| **`-a <hour>`**          |  `00`   | Define what time the redirect should be **enabled**. Format: `hh`.                                                 |
| **`-z <hour>`**          |  `00`   | Define what time the redirect should be **disabled**. Format: `hh`.                                                |
| **`-c <:cc:>`**          |    –    | Specify what country the redirect applies to.                                                                     |
| **`-f <flags>`**         |    –    | A flag bitset of hub events. Governs how Verlihub chooses the redirect.                                           |
| **`-s <no/secure/any>`** |    –    | Set connection type: `0` = unsecure (`dchub://`), `1` = secure (`nmdcs://`), `2` = any.                           |
| **`-g <share>`**         |   `0`   | The share size in GB.                                                                                             |

This is a table with the available flag values:

| Bit | Event Description |
| --- |---|
| 0 | For any reason |
| 1 | Ban and kick |
| 2 | Hub is full |
| 4 | Too low or too high share |
| 8 | Wrong or unknown tag |
| 16 | Wrong password |
| 32 | Invalid key |
| 64 | Hub is busy |
| 128 | Too fast reconnect |
| 256 | Bad nick, already used, too short, etc |
| 512 | Clone detection |
| 1024 | Same user connects twice |

To specify more events for a single redirect, you can use the bit of the event. For example, suppose you want to redirect all banned users (bit 1) and those who do not follow hub rules (bit 4) to address `foobar.myaddress.org`. The value for the flag option will be 5 (1+4):

```!addredirect foobar.myaddress.org -f 5```

If there is no redirect set for an event, Verlihub chooses the redirect with flag `0`. For example, suppose there are just two redirects, one to `myhub.no-ip.org:4511` with flag 2 and the other to `redirect.no-ip.org` with flag 0. If you kick a user, there is no redirect with event flag 1 (ban and kick), so Verlihub redirects them to `redirect.no-ip.org`.

If there is more than one redirect with the same flag, Verlihub chooses randomly.

The default redirects are hardcoded in `default_custom_redirects.sql` and cannot be deleted without modifying the file. Simply disable these using `!modredirect hub.verlihub.net:7777 -e 0`.

Old style redirects (Verlihub <= 0.9.8d RC2)
==================

You can set **up to 10 redirects** where Verlihub redirects every disconnected user. The choice is made randomly among all of them although the first slot is likely to be chosen more often then the others.

In order to enable extra redirect slots you must set the _redir\_host\_max_ variable accordingly. For example if you have set redirect from slot 0 to 3, you should set redir\_host\_max to 3 and **not** to 4 (this would enable the empty slot redir_host4 leaving open the possibility of dead user connections).

It is **important** that you set a redirect host for your hub although this is not imperative. Please be warned if you have a busy hub and you wish to disable redirects by setting the first redirect slot to your own hub address, keep in mind that the users you are trying to redirect have **already been rejected** by your hub. Leaving these users in a connection loop will not help your hub stability.

You can disable redirects using this command:

`!set redir_host_max -1`

To set up redirect use:

`!set redir_host# <address:port>`

where # indicated the redirect number (from 0 to 9) and <addrees> the address of the hub where you want to redirect users