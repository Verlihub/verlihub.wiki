Client rules allow, limit or ban DC clients by their tag, as they are in Verlihub 2.0.0.0.

Client tag
==================

Client sends tag at end of its description in MyINFO, for example:

    <++ V:0.871,M:A,H:1/0/2,S:3,L:100>

| Part | Meaning |
|------|---------|
|`++`|Client ID, text between `<` and first space|
|`V:0.871`|Client version|
|`M:A`|Mode: A = active, P = passive, 5 = SOCKS5|
|`H:1/0/2`|Open hubs: as guest, as registered, as operator|
|`S:3`|Open slots|
|`L:100`|Upload limit, optional|

Version is read as decimal number, dots after the first one are removed, so `V:1.3.1` counts as `1.31`.

Client rules
==================

Hub finds enabled rule with same client ID. Client without rule is unknown client.

| Command | Description |
|---------|-------------|
|!lstclient|List client rules|
|!addclient &lt;"name"&gt; &lt;parameters&gt;|Add rule, name is unique name of the rule|
|!modclient &lt;"name"&gt; &lt;parameters&gt;|Modify rule|
|!delclient &lt;"name"&gt;|Remove rule|
|!hclient|Help for parameters|

All commands need admin.

| Parameter | Default | Description |
|-----------|---------|-------------|
|-t &lt;"id"&gt;||Client ID from tag, needed for `!addclient`|
|-v &lt;version&gt;|`-1`|Minimum allowed version, -1 for no limit|
|-V &lt;version&gt;|`-1`|Maximum allowed version, -1 for no limit|
|-u &lt;version&gt;|`-1`|Minimum version to search and download, -1 for no limit. Older client can log in, but can not search or download|
|-b &lt;1/0&gt;|`0`|1 = client is banned with any version|
|-e &lt;1/0&gt;|`1`|0 = rule is disabled and ignored|

Rules are kept in database table `client_list`, `!reload` reads changes made directly in the table.

Examples
==================

Allow DC++ from version 0.868:

    !modclient DC++ -v 0.868

Ban client with ID `BadDC`:

    !addclient "Bad client" -t BadDC -b 1

Let old FlylinkDC++ in, but without search and download:

    !modclient FlylinkDC++ -u 1000

Default rules
==================

New hub has rules without limits for well known clients, for example DC++, FearDC, StrongDC++, ApexDC++, FlylinkDC++, AirDC++, EiskaltDC++ and others. See them with `!lstclient`.

Tag checks
==================

When user logs in or sends new MyINFO, tag is checked in this order:

  1. Client with rule `-b 1` is refused.
  2. SOCKS5 mode is refused when `tag_allow_sock5` is 0, passive mode when `tag_allow_passive` is 0.
  3. Unknown client is refused when `tag_allow_unknown` is 0.
  4. Number of open hubs, `tag_max_hubs`, `tag_min_hubs`, `tag_min_hubs_usr`, `tag_min_hubs_reg` and `tag_min_hubs_op`, counted by `tag_sum_hubs`.
  5. Slots of connection type, see [Connections](Connections).
  6. Slots per hub, `tag_min_hs_ratio` and `tag_max_hs_ratio`.
  7. Upload limits of connection type.
  8. Version, by `-v` and `-V` of rule, for unknown client by `tag_min_version` and `tag_max_version`.
  9. Version below `-u` of rule takes search and download from user.

User without tag is refused when `tag_allow_none` is 0. Users with class `tag_min_class_ignore` or higher, by default operators, and pingers are not checked.

All tag variables, also `show_tags` and description options, are in [Tags and description](Variable-List#tags-and-description).
