Plugins extend the hub core, as they are in Verlihub 2.0.0.0. Plugins are built together with the hub unless they are turned off with CMake options `-DWITH_PLUGINS=OFF` or `-DWITH_LUA=OFF`, see [Installation](Installation#cmake-options). Plugins can also be built outside of Verlihub source, see [Installation](Installation#build-plugins-outside-of-verlihub-source).

Available plugins
==================

| Plugin | File | Description |
|--------|------|-------------|
|Plugman|`libplug_pi.so`|Plugin manager, keeps list of plugins in database and loads them|
|Lua|`liblua_pi.so`|Runs scripts written in [Lua](https://www.lua.org), versions 5.2 to 5.5|

On Windows plugin files end with `.dll` instead of `.so`. Plugin files are installed in plugin folder, by default `<prefix>/lib`, see CMake option `-DPLUGIN_INSTALL_DIR`.

Deprecated plugins chatroom, floodprot, forbid, iplog, isp, messenger, perl, pisg, python, replacer and stats were removed in version 2.0.0.0, because they were not fully compatible with the core. Anyone who is interested can make them compatible and working again, last commit that contains their code is [0f33cdd](https://github.com/Verlihub/verlihub/tree/0f33cddf160ba658abdf2a2f884b0448863f9979).

Loading plugins
==================

When the hub starts, it loads every plugin file in `plugins` folder of configuration folder. Files there are symbolic links to installed plugins, on Windows copies of them.

  * `verlihub --install` puts Plugman there, so Plugman is always loaded.
  * `verlihub --autoload` adds or removes other plugins there, see [Utilities](Verlihub-Utilities#autoload).

Plugman loads more plugins from its database table `pi_plug`, the ones registered with autoload `1` are loaded when Plugman starts.

So Lua plugin is loaded either by link in `plugins` folder:

    verlihub --autoload --on

or by Plugman:

    !addplug lua -p "/usr/local/lib/liblua_pi.so" -a 1

Use only one of the two ways for same plugin.

Commands
==================

All commands start with any character from `cmd_start_op`, this page writes them with `!`. Full list is on [Command List](Command-List#plugins).

Master can load plugins and scripts from any path. Below master, plugin file must be in `plugins` folder of configuration folder or in plugin folder and end with `.so` (`.dll` on Windows), script must be in `scripts` folder of configuration folder and end with `.lua`. This applies to `!plugin`, path of `!addplug` and `!modplug`, `!luaload`, and `!luareload` of script that is not loaded.

## Loaded plugins

Class from `plugin_mod_class`, by default admin.

| Command | Description |
|---------|-------------|
|!pluglist|Loaded plugins|
|!plugcalls|Plugin callbacks|
|!plugin &lt;path&gt;|Load plugin from file|
|!plugout &lt;name&gt;|Unload plugin by name, as shown by `!pluglist`|
|!plugreload &lt;name&gt;|Reload plugin by name|

Plugman can not be unloaded or reloaded, all other plugins are loaded through it.

## Plugman

`!lstplug` and `!hplug` need operator, other commands class from `plugin_mod_class`, by default admin.

| Command | Description |
|---------|-------------|
|!lstplug|Plugins registered in Plugman, with their state|
|!hplug|Help for Plugman commands|
|!addplug &lt;name&gt; &lt;parameters&gt;|Register plugin|
|!modplug &lt;name&gt; &lt;parameters&gt;|Modify registered plugin|
|!delplug &lt;name&gt;|Remove registered plugin from the list, it does not unload it|
|!onplug &lt;name&gt;|Load registered plugin|
|!offplug &lt;name&gt;|Unload registered plugin|
|!replug &lt;name&gt;|Reload registered plugin|

| Parameter | Meaning |
|-----------|---------|
|-p &lt;"path"&gt;|Path to plugin file, full path is best, needed for `!addplug`|
|-d &lt;"description"&gt;|Description|
|-a &lt;1/0&gt;|Load when Plugman starts|

Name is short name of the plugin, at most 10 characters.

Lua
==================

Scripts are files ending with `.lua` in `scripts` folder of configuration folder. When Lua plugin starts, it loads all of them in alphabetical order.

Class of Lua commands from `plugin_mod_class`, by default admin.

| Command | Description |
|---------|-------------|
|!lualist|Loaded scripts with ID and memory|
|!luafiles|Script files in scripts folder with number|
|!luaload &lt;script&gt;|Load script by file name in scripts folder, by path, or by number from `!luafiles`|
|!luaunload &lt;script&gt;|Stop script by file name, path, or ID from `!lualist`|
|!luareload &lt;script&gt;|Reload script by file name, path, or ID from `!lualist`|
|!luainfo|Lua plugin information|
|!luaversion|Lua library version|
|!lualog [level]|Show or set `log_level` of Lua plugin|
|!luaerr [class]|Show or set `err_class` of Lua plugin|

Settings of Lua plugin are in configuration file `pi_lua`, see [Variable List](Variable-List). Scripts use the [Lua methods](API-Lua-Methods) and [Lua events](API-Lua-Events). Ready scripts are in [Verlihub scripts repository](https://github.com/verlihub/scripts).
