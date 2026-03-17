# ScriptLoader scripts

## AFK notification

Shows a little message in chat for every 15s you've been afk.

<img width="348" height="130" alt="image" src="https://github.com/user-attachments/assets/dafa9636-7e53-4356-8d0f-fc548c986687" />

<details>
<summary>LUA code</summary>

```lua
local timer = nil;
local afkdAt = nil;

function PrintAFKTime()
  print("\124cFFFFFF00You have been AFK for "..SecondsToTime(time() - afkdAt).."\124r");
end

function ResetTimer()
  if timer ~= nil then
    timer:Cancel();
    timer = nil;
  end
end

RunOnEvent("PLAYER_FLAGS_CHANGED", function()
  local isAFK = UnitIsAFK("player");
  if afkdAt == nil and isAFK then
    afkdAt = time();
    ResetTimer();
    timer = C_Timer.NewTicker(15, PrintAFKTime);
  elseif not isAFK then
    afkdAt = nil;
    ResetTimer();
  end
end);

return function()
    ResetTimer();
end
```

</details>

<details>
<summary>Import code</summary>

```
fk1xpTkmu8Vl8elzs2m6lAUpqMBtNlZLb(Gj301A5qSzS2fOmJjM(z3tl0jeNr4joN(7VfYyskjrY2dKK4zpAOsLwKl4mTqjjjCvgUOqXzfgQwShkn0)HhsuCRzr7yw(USyDN5Mf51sULadDDPqQrItrSHdWDud9GDwyW)hF5v8zUNrJErvBOVXocg6RaGaDMjxH6fefLaCLmRkv5Or3Wf9cV2dIICSvgmaLhKz99WgOc0wKLEhiYpLgZNn(gh8gQRBT91T(MjmjhkcT02Br30IZCs2Q7MA5tYPhbBexVm(LPB2oBz88KTtUpE18P3fmeZvR38(PTjfvUuJu)SuOFW(vyWHc2hqtY8w)uJ7TodL2JUFm6C50uBDss3E5SbCYw32OvW7Pc(o8CJVEy)7upqOOcSwd)95VDY3f3VydFF6(ErjORlL)S1odyedrtiF9
```

</details>