**What is GameHaxr?**  
A memory-based and automation hacking "engine", allowing you to easily make your own scripts with UIs using JavaScript and HTML by exposing the GameHaxr C# .NET classes directly to the browser.

**I have an issue, how can I contact you?**  
[GameHaxr discord server](https://discord.gg/85KdcQK) or via email: `kamil@programmer.net`  
However, I'll usually respond faster through Discord.

**Does GameHaxr work for multiplayer/online games?**  
Only if the data you are modifying is stored on the client (not stored on the server).  
However, there could be a way to indirectly change the value using other exploits, depending on the game & security.  
Please keep away from using hacks to ruin other players' experiences.

**What other APIs does GameHaxr give me?**  
From JavaScript, you can fully access Cheat Engine Lua and AutoHotKey.  
Access as classes: `lua`, `ahk`  
Easy file access: `engineIO`  
For browser game hacking: `browser`  

**Do I need to be a developer to use GameHaxr?**  
No. Developers can upload their trainers, scripts, or libraries to the GameHaxr store for users to download.  

**Can GameHaxr scripts or trainers be malicious?**  
They are safe if you are downloading them from the official GameHaxr store.  
Anything uploaded there is thoroughly checked to be safe.

If you are not downloading it from the GameHaxr store, it could be unsafe.  
Only download them from a source you trust.

**How do I install GameHaxr?**  
Go [here](https://github.com/KamNull/GameHaxr/) for the download button.

**How do I install Flash Player for GameHaxr?**  
Install Flash Player PPAPI. (for Chromium and Opera)  
Go [here](https://get.adobe.com/flashplayer/otherversions/) and select option `PPAPI` for step 2.

**How do I uninstall GameHaxr?**  
Delete the parent folder containing GameHaxr and all of its components.  
If you also want to uninstall PPAPI Flash Player, you can find a guide online.

**Where is GameHaxr's browser cache?**  
The browser cache is stored in a folder "BrowserCache", which is inside the folder of GameHaxr's `.exe` file.  

The Flash Player cache is stored in the folder "Pepper data" (inside of `BrowserCache`).  

**Will GameHaxr be released for other operating systems?**  
There will be no thoughts of releasing to other operating systems for a very long time.  
If ever one released, it would most likely be for Mac or rooted Android, but will lack a lot of the Windows features.

***

## Developer Specific
**How can I contribute to GameHaxr?**  
You can write a function/class in C# .NET to use in JavaScript and ask me to add it into GameHaxr.  
Otherwise, you can request a new feature you'd like to see.

**Where can I see all the available classes and functions?**  
**Please note that in JavaScript, you use class and function names as camel-case (`camelCase`).**  
You can [visit GameHaxr's public class files here](https://github.com/KamNull/GameHaxr/tree/master/GameHaxr), which contains all the classes and functions + parameters that you can use in your hacks (in JavaScript).

**Can I compile my trainer into a .exe?**  
Yes, you will need to ask me. It's free and quick.  
However, I am currently not taking requests until a lot further in development.

**What are libraries?**  
They are usually a class that add a lot of game-specific functions into your script, so you can hack more with less code in that game.  