The WinLua project is pleased to announce WinLua installers Release 1 (1.0218.a). The WinLua installers are available for Lua 5.1 and 5.3 in both 32 and 64 bit editions and supports side by side installation with some caveates (see below). 

### What is included:
- Lua as created by Lua.org. The Lua version is reflected in the WinLua installation. 
- LuaFileSystem (lfs) version 1.7.0 from the Kepler Project.
- Initial release of the fetch-luarocks tool.

The installer adds the Lua executables to your path, thus making it available from the command line. Lfs is installed with the Lua executable so is not dependent on PATH making it portable in all your scripts[1]. If you would like to use a different version of lfs, simply remove lfs.dll from the installation directory [2].

### Caveates:

* Release 1 will almost certainly be incompatible with Release 2. That means uninstallation and re-installation of Lua. This has not presented a problem on my two test systems, but I am sure to eat those words.
* The installation order affects the path. The PATH variable can be easily adjusted via standard windows tools. However, if you don't want to change your path, install the version you will use from the command line *FIRST*. A path tool is in the roadmap.
* fetch-luarocks tool is a new script and is not well tested. I haven't been able to get a custom action to run it from the installer. If you'd like to test it, try this:

```
cd <install dir>\tools
lua fetch-luarocks.lua -u
```
[1] I'm sure you could muck the package.path variable and break this. 

[2] Please create an issue if you require instructions.