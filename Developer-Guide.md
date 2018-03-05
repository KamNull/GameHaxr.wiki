**GameHaxr is still in major development and will be changing frequently.**

This is a guide aimed at developers that will inform you about GameHaxr functions, properties and the general concepts when developing a trainer using it. Please note that **GameHaxr is a C# program, so if something can't be implemented in C#, there's not much I can do.** Due to this, we utilize tools such as [Cheat Engine Lua](http://wiki.cheatengine.org/index.php?title=Lua) and [AutoHotKey](https://autohotkey.com/docs/AutoHotkey.htm) because they provide powerful functionality.

GameHaxr lets developers create powerful trainers with out of the box powerful functions such as Cheat Engine Lua, AutoHotKey, file IO, browser manipulation, direct key + mouse input, and more. GameHaxr is based in a Chromium browser, so the trainer is built as a HTML page. The base language is JavaScript, however you'll probably be using other languages such as CE Lua and AutoHotKey.

The website is [http://gamehaxr.rf.gd](http://gamehaxr.rf.gd). If you want to ask questions, talk to the community, read announcements, etc. then the [GameHaxr discord server](https://discord.gg/85KdcQK) is the perfect place.

### Table of Contents

*  [Need to Know/Limitations](#need-to-knowlimitations)

*  [Examples](#examples)

### Need to Know/Limitations

* GameHaxr browsers are Chromium based.

* The GameHaxr classes to be used in your trainer can only be set at initialization.

* To use [Flash Player](https://get.adobe.com/flashplayer/otherversions/), the PPAPI version needs to be installed.

* Asynchronous functions in GameHaxr classes cannot block script execution (however, **asynchronous functions do not seem to be necessary**).

### Examples
There are currently no examples. They will be added here once they are available.