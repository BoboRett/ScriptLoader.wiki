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