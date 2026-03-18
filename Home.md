# ScriptLoader scripts

## AFK notification

Shows a little message in chat for every 15s you've been afk.

<img width="297" height="84" alt="image" src="https://github.com/user-attachments/assets/04ee1714-224c-4670-9d55-18350b2bf002" />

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

## Detailed ilvl

Big ilvl numbers for big players

<img width="257" height="149" alt="image" src="https://github.com/user-attachments/assets/8a1f2d48-dea3-4c7d-ab73-e83af9b2246e" />

<details>
<summary>LUA script</summary>

```lua
PostHook("PaperDollFrame_SetItemLevel", function(statFrame)
  local bag, equipped, pvpScaled = GetAverageItemLevel();
  local decimalFormat = "%.2F";
  local ilvlString = string.format(decimalFormat, equipped) .. " / " .. string.format(decimalFormat, bag);
  PaperDollFrame_SetLabelAndText(statFrame, STAT_AVERAGE_ITEM_LEVEL, ilvlString, false, nil);
  CharacterStatsPane.ItemLevelFrame.Value:SetTextScale(1.5);
end);
return function()
  CharacterStatsPane.ItemLevelFrame.Value:SetTextScale(1);
end;
```

</details>

<details>
<summary>Import code</summary>

```
LgzuRTlmuu8VlcduO4Od2lRShK)121HdklsFmMB1B7Kft8F8QSNYN9Lew7AzWEzVOXKZ5356j858sotbDiNTejOvInwrRCsYz16g3UB1d0tA97XrBHE0SulLRmo9vmK2qyxboHYOzwXHrvn1QvXdeqbjj2NTcRqQRbPvSho6uH)FSTVhBCl7N6zUt8b(OvSgPSj0ahXZuJtwCfHgSUTdKR0MoGcMIUj9UvrxRYp8mY0QogKmewMEiyk(kexmojwrAQJNvCB4P)JF3P735049ZIPa2JYmvtj(b9DF4CXkZkRY2L)A268QnL5VuvKVlVy2LJTVlb5GxUQvEkK)9gyGAcnmhUHTGctpxub6P7a5i(GlDFQHMnEE69E)OQX)YG0OrDXnvYFb9xGxWjo)Zd
```

</details>

## Group say

Automatically picks the best channel based on group size when typing `/gr <message>`

<details>
<summary>LUA script</summary>

```lua
function getGroupChatCommand()
  if IsInGroup(LE_PARTY_CATEGORY_INSTANCE) then
    return "/i ";
  elseif IsInRaid(LE_PARTY_CATEGORY_HOME) then
    return "/ra ";
  elseif IsInGroup(LE_PARTY_CATEGORY_HOME) then
    return "/p ";
  else
    return "/s ";
  end 
end

function onChatInputChanged(input)
  local text = input:GetText();
  if text:sub(1, 4) == "/gr " then
    input:SetText(getGroupChatCommand()..text:sub(5));
  end
end

PostHookScript(ChatFrame1EditBox, "OnTextChanged", function(input) onChatInputChanged(input) end);
```

</details>

<details>
<summary>Import code</summary>

```
fkz0VPlmqC8)x4PsYIlMS9IgFWrykKFtncV4lL2bvSzAlPCK4EP)TVRcm93cZfsAP3D9ZDF)c0X0uAIIFsqtwy0nvwwn)tAsUUaJSVrLdsTYYkfWL0bh4qG(0jUQG4BJTmltU3YIQJuxYt(xy2M5Bt3LfmpnCX6T7YIwLKoFvqOVLbheQ2l5EmcOXGS9EuIltBtiowl6jULllga4Y1VDpyg(W0(T57pWv9)0gQK6BkrvGBXUTyB8v)tRCoxKQQbWxuLIcI0DOZdpQZ5hXzqCgSSzON6YnzHasXie)PxDAxjtQBENm(bl7jCUNnZncLgC9NIOLsshLb)eoA03aF23)gr0lHn6AyPw)rsUrwbe3LF1G)UmoSqcVOpJtH3ALRbD6YdJ0R7EnEh57AMRVuGs)6p
```

</details>