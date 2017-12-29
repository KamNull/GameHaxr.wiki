**What is WebGameHaxr?**  
A memory-based and automation hacking "engine" specifically optimized for browser games, allowing you to easily make your own scripts with UIs using JavaScript and HTML by exposing the WebGameHaxr C# .NET classes directly to the browser.

**I have an issue, how can I contact you?**  
A Discord server for WebGameHaxr will be eventually created, however for now:  
You can contact me on Discord or email:
`Kamil#6903` or `kamil@programmer.net`  
Please note that it should be for WebGameHaxr questions, like how to do _this_ in WebGameHaxr.

**Can WebGameHaxr be used for desktop games?**  
Yes.  
However, you will lose support for browser specific functions, such as direct key and mouse input, screenshot game and so on.  
Note that there may be alternative methods to do these for the desktop game you want using the full-featured APIs, such as Cheat Engine Lua and AutoHotKey. (`lua`, `ahk`)

**Does WebGameHaxr work for multiplayer/online games?**  
Only if the data you are modifying is stored on the client (not stored on the server).  
However, there could be a way to indirectly change the value using other exploits, depending on the game & security.  
Please keep away from using hacks to ruin other players' experiences.

**What other APIs does WebGameHaxr give me?**  
From JavaScript, you can fully access Cheat Engine Lua and AutoHotKey.  
Access as classes: `lua`, `ahk`  
In the future, I would like to implement the Discord Bot API.  

**Do I need to be a developer to use WebGameHaxr?**  
No. Developers can upload their trainers, scripts, or libraries to the WebGameHaxr store for users to download.  

**Can WebGameHaxr scripts or trainers be malicious?**  
They are safe if you are downloading them from the official WebGameHaxr stored.  
Anything uploaded there is thoroughly checked to be safe.

If you are not downloading it from the WebGameHaxr store, it could be unsafe.  
Only download them from a source you trust.

**How do I install WebGameHaxr?**  
Go [here](https://github.com/KamNull/WebGameHaxr/) for the download button.

**How do I install Flash Player for WebGameHaxr?**  
Install Flash Player PPAPI. (for Chromium and Opera)  
Go [here](https://get.adobe.com/flashplayer/otherversions/) and select option `PPAPI` for step 2.

**How do I uninstall WebGameHaxr?**  
Delete the parent folder containing WebGameHaxr and all of its components.  
If you also want to uninstall PPAPI Flash Player, you can find a guide online.

**Will WebGameHaxr be released for other operating systems?**  
There will be no thoughts of releasing to other operating systems for a long time.  
If ever one released, it would most likely be for Mac or rooted Android, but will lack a lot of the Windows features.

***

## Developer Specific
**How can I contribute to WebGameHaxr?**  
You can write a function/class in C# .NET and ask me to add it into WebGameHaxr.  
Otherwise, you can request a new feature you'd like to see.

**Can I compile my trainer into a .exe?**  
Yes, you will need to ask me. It's free and quick.  
However, I am currently not taking requests until further in development.

**What are libraries?**  
They are usually a class that add a lot of game-specific functions into your script, so you can hack more with less code in that game.  