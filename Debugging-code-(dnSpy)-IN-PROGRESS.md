# Goal
- Be able to debug code execution (ie - able to set breakpoint that will stop once game hits code point, and be able see values of parameters and variables
- alternatively, be able to log values either in console or text files

# What is established so far
- dnSpy has ability to run game in debug/attach debugger - https://github.com/0xd4d/dnSpy/wiki/Debugging-Unity-Games
- Unity version 2018 4.5f as checkend in .exe properties
- able to compile debug-enabled versions of mono, following instructions from https://github.com/0xd4d/dnSpy-Unity-mono . Note: done on VS 2019/win 10, so it needed retargetting, at least I hope it works

# Next steps
- dnSpy is not able to start the game. Debug output loads all the modules, goes to loading mono dll and then freezes
- not able to do attach debugged to existing game despite running along instructions. Process does not appear in the list of running games. Possibly PhoenixPoint.exe has some other behvaiour that is not i default UnityPlayer?
- Possibly it's a problem with different version or architecture? Naming indicates game is 64 bit, but who knows