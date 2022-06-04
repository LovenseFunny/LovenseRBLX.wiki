LovenseRBLX is a Lovense API wrapper written in Roblox Lua!

Functions, variables, and their usage can be seen below.

```lua
-- [VARIABLES]

Lovense.debugmode = false -- Shows http output, false by default

Lovense.AutoObtainHost = true -- Obtains Lovense domain automatically, true by default

Lovense.Host = "" -- Not required & only for testing, set AutoObtainHost to false before setting this

-- [FUNCTIONS]

Lovense.GetToyInfo() -- Returns connected toy data

Lovense.GetHost() -- Returns your Lovense domain & port

Lovense.GetBattery() -- Returns the amount of battery left

Lovense.Vibrate(Speed, Length) -- Vibrates at a certain intensity / speed for the specified amount of seconds.

Lovense.Rotate(Speed, Length) -- Rotates at a certain intensity / speed for the specified amount of seconds.
```