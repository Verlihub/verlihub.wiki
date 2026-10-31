Temporary rights and restrictions of users, as they are in Verlihub 2.0.0.0. Operators take rights from users, like main chat or download, or give them rights above their class, like kick or registration, for some time.

How it works
==================

  * Rights are set for a nick, also when user is offline. They are kept in database table `temp_rights`, one row per nick, with end time of each right and operator who set it last.
  * Online user gets the change at once, offline user on next login.
  * Every right has its own end time. After that time, the user has the normal right of their class again.
  * Setting same right again keeps the longer time, so shorter time does not shorten it. Remove right first, then set it again.
  * Expired rows are removed from database on hub start.
  * Users with class admin and higher are never restricted.

Commands
==================

All commands need operator. You can set rights only for users whose class plus `classdif_rights`, by default 0, is not higher than your class, offline nick that is not registered counts as guest. Time is optional, default 7 days, see [time units](Command-List#time-units). Each command has `!un` form that ends it at once, for example `!ungag <nick>`.

## Restrictions

| Command | Takes from user |
|---------|-----------------|
|!gag &lt;nick&gt; [time]|Main chat, same as `!nochat` with nick|
|!nopm &lt;nick&gt; [time]|Private messages and $MCTo messages|
|!nochats &lt;nick&gt; [time]|Main chat and private messages|
|!nodl &lt;nick&gt; [time]|Download, connection requests to other users. Same as `!noctm`|
|!nosearch &lt;nick&gt; [time]|Search|

## Rights

| Command | Gives to user | Matters for |
|---------|---------------|-------------|
|!maykick &lt;nick&gt; [time]|Kick, drop and gag with `+kick`, `+drop`, `+vipgag`, `+vipungag` and client kick. Same as `!kvip`|VIPs, operators always can|
|!mayreg &lt;nick&gt; [time]|Registration commands|Operators below `min_class_register`|
|!mayopchat &lt;nick&gt; [time]|Operator chat, user joins it on next login|Users below `opchat_class`|
|!noshare &lt;nick&gt; [time]|Log in with share below minimum share of class, maximum share still applies|Users up to operator|

## Information and cleanup

| Command | Description |
|---------|-------------|
|!noinfo &lt;nick&gt;|Rights of online user with time left. Same as `!mayinfo`|
|!temprights|All rows of `temp_rights` table|
|!cleantemprights|Remove all rights and restrictions|

`!cleanallban` also removes chat and private message gags when `clean_gags_cleanbans` is enabled.

Example:

    !gag Mario 2h
    !nodl Mario 1d
    !noinfo Mario
    !ungag Mario

Other limits
==================

These also take search or download from users, but they are not in `temp_rights` table:

  * `min_class_use_hub`, `min_class_use_hub_passive` and `min_share_use_hub*`, see [Classes and rights](Variable-List#classes-and-rights).
  * Client rule `-u`, minimum version to search and download, see [Clients](Clients).
  * `+vipgag` by VIP gags main chat for `tban_kick` seconds.

Settings
==================

| Variable | Description |
|----------|-------------|
|classdif_rights|Class difference needed to set rights and restrictions, see [Commands](#commands)|
|use_penlist_cache|Keeps nicks that have rows in `temp_rights` in memory, so login of other users needs no database query|
|clean_gags_cleanbans|`!cleanallban` also removes gags|

Lua calls `VH:GetTempRights` and `VH:SetTempRights` exist, but they are not implemented.
