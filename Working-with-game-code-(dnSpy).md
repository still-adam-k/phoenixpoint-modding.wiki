# Note - this is executed code, not source code

You will not be able to see original source code used to make the game. What ships with the game is compilied verison of code (to .net IL libraries), that is ready to be executed.
dnSpy allows you to decompile the binaries - figure out what source code would result in compiled code in your game.

Unity and c# are very friendly for modding, preserving all types, hierarchy, classes and variables names. **But it does not preserve all code constructs** (that would be optimised during compilation) **nor code comments, format or particular file structure**. Remember, the code you see is only approximation (but a fairly goo one).

# Viewing game's code using dnSpy

1. Donwload and unpack latest release of [DnSpy](https://github.com/0xd4d/dnSpy/releases)
2. Run by dnSpy.exe
3. File -> Open _PhoenixPointBackerBuild\PhoenixPointWin64_Data\Managed\Assembly-CSharp.dll_
4. You should see window like this. The Assembly-CSharp contains all the game specific executable code, divided by c# namespaces. You can navigate and expand each object to see it's definition and internal code.
![dnSpy main screen](https://i.ibb.co/VvFjz8P/dn-Spy-View.png)

dnSpy will also load other libraries that would be needed to load the game. That includes, Unity libraries, 3rd party dependencies as well as standard system assemblies.

# Searching the Assemblies

Open the search box from Edit -> Search Assemblies. This will allow you to search in loaded assemblies content. From the _Search For_ dropdown choose either _All of the above_ if you are searching for code type, class or method (most stuff is defined that way), or _Number/String_ if you are searching for hardcoded value (way less popular due to relying on resources, but can be useful)

# Editing and applying changes (in C#)

If you right click on decompiled block of code, dnSpy gives you options to edit the code using it's text/c# editor. 
Options to look for: Edit Method (C#), Edit Class (C#), AddClassMembers(C#), AddClass(C#)

When you finish editing, click Compile. At this stage changes are not yet applied to game's Assembly-CSharp.dll file

Once you made all the changes you want, click File->SaveModule. Separate window with file path to game file should appear