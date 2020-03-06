## Definitions
- Virtual Machine - LLVM is a [Process Virtual Machine](https://en.wikipedia.org/wiki/Virtual_machine). Process virtual machines are designed to execute computer programs in a platform-independent environment.
- Compiler - 
- Just In Time Compiler - 
- Intermediate/byte code - 

## Projects
- LLVM- Low Level Virtual Machine
- MINGW - Minimalist GNU for Windows. Mingw is a collection of compiler tools, header files and libraries that allow a developer to write C/C++ against the Microsoft Windows API without the Visual C++/Visual Studio tools.
- llvm-mingw - Martin Storsjo's project combines the llvm projects clang (C Language) front end with mingw creating a natural cross compiler toolchain for Windows binaries (or any other standard C library).
- WinLua Compiler (WLC) - A binary distribution of the llvm-mingw project with a fancy vanity-plate executable (wlc32.exe/wlc64.exe).

## Why llvm-mingw for WinLua
Lua by itself is less than 1 Mb in size. Lua is not necessarily a general scripting language when used alone, so is best used with the LuaRocks package manager. LuaRocks often needs to build C binaries so a C compiler is required to build some modules. Visual Studio - the Develop tool set created by Microsoft - includes Visual C++ and usually tips in at around 20 GB of disk space (so that's a ratio of 1:20480). The Visual Studio Tools for C++ toolchain - Microsoft's free download - is around 4 GB. **llvm-mingw is ~500 MB**.

Don't miss understand me, I use Visual Studio all the time at work. But why should I need to cart around and install **twenty gigabytes** of tools if I can use a 500 megabyte tool instead? Visual Studio takes **hours** to download and install. Winlua and the WLC tools takes **10 mintutes**. 

### llvm-mingw Directory Structure

### llvm-mingw Tools

#### platform triplets
