### Lua Server
First, if using Lua functions, you must open a local Cheat Engine Lua server, with a unique name for the script you're creating to avoid conflicts if you are running multiple hacks/trainers.

I will be using the name `WebGameHaxr_Script` while I'm developing the script. You can always change it using `engine.serverName`.

To open a Lua server, open Cheat Engine and press `CTRL + M` and `CTRL + L`, and then type `openLuaServer("NameHere")` and press execute. It will stay open until you close that instance of Cheat Engine.

***

### Ways To Develop Scripts
You can develop scripts using any JavaScript code editor.  
Or, even using the Developer Console, which shows you all the functions and properties WebGameHaxr has, and narrows them down as you type.

After you've written some code, you want to test it. The best way is to paste it into the Developer Console and press enter, or even for a line of code, which will have it execute immediately. You can hold `shift` to write multiple lines in the console.

***

### `init` Function
The `init` function is used for initializing everything before doing the main things. Most importantly, the `engine.serverName`.  
WebGameHaxr automatically runs this when it loads the script.
```javascript
function init() {
    // Always set the server name first
    engine.serverName = 'WebGameHaxr_Script';

    // Initialize everything
    // ...

    // Check if the Lua server is running with a simple check
    if(!lua.bool('1 == 1')) {
        engine.showMsg('It seems the Lua server is not running.');
        
        engine.stopScript();
        return;
    }

    // Now do the main stuff
    main();
}

function main() { /* ... */ }
```
