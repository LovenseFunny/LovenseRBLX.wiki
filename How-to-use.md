All you have to do is download / open the Lovense Connect app on iPhone or Android. If you have a toy connected, LovenseRBLX should detect it on execution. Now you're good to go!

> Usage Example
```lua
local Lovense = loadstring(game:HttpGet('https://raw.githubusercontent.com/LovenseFunny/LovenseRBLX/main/Lovense.lua'))()
Lovense.debugmode = false; -- Set to true for http response output in console
Lovense.AutoObtainHost = true; -- True by default. Can be omitted
-- Lovense.Host = "https://127-0-0-1.lovense.club:30010"; -- Only use this if you're having issues with auto obtain, otherwise remove

Lovense.Vibrate(10,5); -- Vibrates at 10 speed for 5 seconds
```