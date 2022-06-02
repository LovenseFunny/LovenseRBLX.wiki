UPDATE: The Lovense domain is automatically obtained now.

All you have to do is have Lovense Connect open on your iPhone or Android now. 

> Usage Example
```lua
local Lovense = loadstring(game:HttpGet('https://raw.githubusercontent.com/imLyssa/LovenseRBLX/main/Lovense.lua'))()
Lovense.debugmode = false; -- Set to true for debug output in console
Lovense.AutoObtainHost = true; -- True by default. Can be omitted
Lovense.Host = "https://127-0-0-1.lovense.club:30010"; -- Only use this if you're having issues with auto obtain, otherwise remove

Lovense.Vibrate(10,5); -- Vibrates at 10 speed for 5 seconds
Lovense.Rotate(10,5); -- Rotates at 10 speed for 5 seconds
```