How to build and install Verlihub 2.0.0.0 from source on Linux, BSD and Windows. Same steps are in `Install.md` of the source.

Get the source
==================

Clone the repository, or download an archive from the [releases page](https://github.com/Verlihub/verlihub/releases) and extract it:

    git clone https://github.com/Verlihub/verlihub.git

Dependencies
==================

## Required

| Dependency | Version | Note |
|------------|---------|------|
|GCC or Clang|GCC 7.0, Clang 5.0|C++17 is required|
|CMake|3.16||
|Make|||
|MySQL or MariaDB client library|MySQL 5.7.1||
|OpenSSL|1.1.0||
|LibICU|55.0||
|ZLib|||
|PCRE2|||
|GetText|||
|Asprintf||not needed with `-DUSE_CUSTOM_AUTOSPRINTF=ON`|
|MaxMindDB|||
|LibIntl|||
|Crypt||not on Windows|
|Threads|||
|DL|||
|ExecInfo||only on BSD and Alpine|
|SysInfo||only on BSD|

## Optional

| Dependency | Version | Note |
|------------|---------|------|
|Lua|5.2 to 5.5|for Lua plugin|

## Debian and Ubuntu

    sudo apt install g++ make cmake libpcre2-dev libssl-dev libcrypt-dev zlib1g-dev default-libmysqlclient-dev libmaxminddb-dev libicu-dev gettext libasprintf-dev

Database server, when it runs on same machine:

    sudo apt install default-mysql-server

Lua, any version from 5.2 to 5.5:

    sudo apt install liblua5.4-dev

## Fedora, RedHat and CentOS

Package names are not tested yet. On RedHat and CentOS enable EPEL repository first for libmaxminddb-devel.

    sudo dnf install gcc-c++ make cmake pcre2-devel openssl-devel libxcrypt-devel zlib-devel mariadb-connector-c-devel libmaxminddb-devel libicu-devel gettext-devel

Lua:

    sudo dnf install lua-devel

## ArchLinux

Package names are not tested yet.

    sudo pacman -S --needed gcc make cmake pcre2 openssl libxcrypt zlib mariadb-libs libmaxminddb icu gettext

Lua:

    sudo pacman -S --needed lua

## Windows

Windows support is work in progress. It is tested with MinGW-w64 GCC from [MSYS2](https://www.msys2.org) using UCRT64 environment. MINGW64 environment of MSYS2 is deprecated, other MinGW-w64 toolchains should work too, but they are not tested yet.

Run in "MSYS2 UCRT64" shell:

    pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-make mingw-w64-ucrt-x86_64-pkgconf mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-libmariadbclient mingw-w64-ucrt-x86_64-openssl mingw-w64-ucrt-x86_64-icu mingw-w64-ucrt-x86_64-zlib mingw-w64-ucrt-x86_64-pcre2 mingw-w64-ucrt-x86_64-gettext-runtime mingw-w64-ucrt-x86_64-gettext-tools mingw-w64-ucrt-x86_64-dlfcn mingw-w64-ucrt-x86_64-libmaxminddb

Lua:

    pacman -S --needed mingw-w64-ucrt-x86_64-lua

MSYS2 has no MariaDB server, only client library. Install MariaDB server for Windows from [mariadb.org](https://mariadb.org/download). During installation set root password and keep "Install as service" enabled, so server starts with Windows. Database and user for Verlihub are created by `verlihub --install` using root password, see [Install new hub](#install-new-hub).

Build and install
==================

## Linux and BSD

    cd verlihub
    mkdir build
    cd build
    cmake ..
    make
    make install

Run `make install` as super user, then run `ldconfig` as super user after every install. Without it hub can fail with "cannot open shared object file" or keep using libraries of an older install, which can crash it.

## Windows

Run in "MSYS2 UCRT64" shell:

    cd verlihub
    mkdir build
    cd build
    cmake -G "MinGW Makefiles" -DCMAKE_INSTALL_PREFIX="C:/verlihub" ..
    mingw32-make
    mingw32-make install

  * Installation prefix must be full path, it is built into Verlihub to find its files at runtime, relative path will not work.
  * Use forward slashes, avoid spaces and "Program Files" which also requires administrator rights.
  * Default installation prefix of CMake on Windows is not suitable, always set it.
  * Verlihub needs MSYS2 libraries at runtime, they are found automatically in "MSYS2 UCRT64" shell. To run it outside of that shell, add `C:/msys64/ucrt64/bin` to PATH environment variable.

Install new hub
==================

    verlihub --install

  * Installation asks for database information and creates database account and database when they don't exist, using administrator credentials of database server.
  * Then it creates configuration folder with dbconfig file, default files, database tables, master account and basic hub settings.
  * Run it as super user on Linux to choose system wide configuration folder like `/etc/verlihub`.
  * Log of table creation is written to `install_log` file in configuration folder.
  * In MSYS2 terminal passwords are shown while typing, in Windows console they are hidden.
  * On MySQL server, when administrator credentials are asked, installation also allows database account to read memory usage of server for `!sysinfo` command. MariaDB server needs no extra permission.

For existing database account on MySQL server, run as database administrator, with your account name and host:

    GRANT SELECT ON performance_schema.memory_summary_global_by_event_name TO 'verlihub'@'localhost';

How to run and manage the hub is on the [Utilities](Verlihub-Utilities) page.

CMake options
==================

| Option | Default | Description |
|--------|---------|-------------|
|`-DCMAKE_INSTALL_PREFIX=<path>`|`/usr/local`|Install prefix|
|`-DLIB_INSTALL_DIR=<dir>`|`lib`|Library folder inside install prefix, for example `lib64`|
|`-DPLUGIN_INSTALL_DIR=<dir>`|library folder|Plugin folder inside install prefix, for example `lib64/vh_plugins`|
|`-DUSE_TLS=OFF`|`ON`|Build without TLS support|
|`-DINSTALL_CMAKE_FILES=OFF`|`ON`, on Windows `OFF`|Don't install FindVerlihub.cmake into CMake root, it is the only file installed outside of install prefix|
|`-DUSE_EPOLL=OFF`|`ON`|Use poll instead of epoll connection chooser, on Windows select instead of bundled wepoll|
|`-DLOCALE_CONVERT=ON`|`OFF`, on Alpine `ON`|Convert translations to codepage of their language at build time, needed only when gettext of system can not convert them at runtime, like musl libc on Alpine|
|`-DUSE_CUSTOM_AUTOSPRINTF=ON`|`OFF`|Use built in autosprintf instead of libasprintf, when system library is missing or does not work|
|`-DDEFINE_DEBUG=ON`|`OFF`|Debug build with debug symbols, for debugger and valgrind|
|`-DWITH_PLUGINS=OFF`|`ON`|Build without any plugins|
|`-DWITH_LUA=OFF`|`ON`|Build without Lua plugin|

Translations
==================

  * Translation files in `po` folder are UTF-8. [Transifex](https://explore.transifex.com/feardc/verlihub) reads templates from GitHub and sends translations back, see `po/transifex.yml`.
  * Hub converts translations to charset of its locale at runtime, for example CP1251 with `locale = ru_RU.CP1251` in dbconfig, or UTF-8 with `ru_RU.UTF-8`.
  * Commands like `verlihub --help` and `--install` use language of system or user environment, for example `LANG`. On Windows console their output is UTF-8.
  * Locale must contain charset after dot. When it is not installed on system, hub still translates messages using other installed locale like `en_US.UTF-8`, only character classification stays default.
  * After changing texts in source, update templates with `make pot`, on Windows `mingw32-make pot`.

Build plugins outside of Verlihub source
==================

Verlihub installs its headers, `config.h` and CMake package configuration, so plugin can be built in its own folder:

    find_package(Verlihub 2.0 REQUIRED)
    add_library(my_pi MODULE my_plugin.cpp)
    target_link_libraries(my_pi Verlihub::verlihub)

`Verlihub::verlihub` gives library, headers and defines that Verlihub headers depend on, plugin must be built with same compiler. When Verlihub is installed in own prefix, give it to CMake of plugin with `-DCMAKE_PREFIX_PATH=<install prefix>`.

Hub loads only plugins built with same plugin interface version as its own, `VH_PLUGIN_API_VERSION` in `cpluginbase.h`. Plugin built for other version is refused with a line in error log, build it again after update of Verlihub.
