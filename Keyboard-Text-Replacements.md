In OSX, configured in the Settings -> Keyboard -> Text Replacements menu. By hand, unfortunately.

Sources:
- https://asciimoji.com/
- https://emojicombos.com/ASCII-Emoticons
- https://en.wikipedia.org/wiki/List_of_emoticons

### Replacements

| Replace | With | Notes |
| --- | --- | --- |
| zzbear | `ʕ•ᴥ•ʔ`
| zzconfused | ¿ⓧ_ⓧﮌ
| zzcrying | ಥ﹏ಥ
| *zzdance | ᕕ(⌐■_■)ᕗ ♪♬
| *zzdepress | (︶︹︶)
| *zzderp | (ﾉ☉ヮ⚆)ﾉ | Had to remove glitter at end
| zzdisappoint | ಠ_ಠ
| *zzeyeroll | (◔_◔)
| *zzfight | (ง •̀_•́)ง
| *zzflat | ._.
| *zzgimme | ༼ つ ◕_◕ ༽つ
| zzglory | ヽ(´ー｀)ノ
| zzjudge | {ಠʖಠ}
| zzloading | ███▒▒▒▒▒▒▒
| *zznuclear | ☢
| *zzomg | ◕_◕
| *zzpoint | (☞ﾟヮﾟ)☞
| *zzrageflip | (ノಠ益ಠ)ノ彡┻━┻
| *zzriot | ୧༼ಠ益ಠ༽୨
| *zzsad | ( ͡°ʖ̯ ͡°)
| zzshades | (っ▀¯▀)つ
| zzshrug | ¯\_(ツ)_/¯ | always renders wrong
| zzsing | (っ•́｡•́)♪♬
| *zzsword | o()xxxx[{::::::::::::::::::>
| zztableflip | (╯°□°）╯︵ ┻━┻
| zztired | ( ͡ಠ ʖ̯ ͡ಠ)
| *zzunflip | ┬──┬ ノ(ò_óノ)
| zzworried | (´･_･`)
| *zzwizard | ╰( ͡° ͜ʖ ͡° )つ──☆*:・ﾟ | looks weird in editor, renders fine
| *zzwtf | (⊙＿⊙')
| *zzyolo | Yᵒᵘ Oᶰˡʸ Lᶤᵛᵉ Oᶰᶜᵉ
| zzzombie | [¬º-°]¬


***

### Setting up a shortcut

The UI positioning for System Settings changed in newer macOS versions like macOS Tahoe, which breaks fragile GUI scripting (like click button).
The best way to do this in the Shortcuts app is to completely skip AppleScript and use macOS's native System Preferences URL Scheme instead. This directly targets the Text Replacements menu without relying on simulation clicks. [1, 2] 

The Best Fix: Use the Natively Built-in "Open URL" Action

   1. Open the Shortcuts app.
   2. Edit your shortcut (or create a new one by clicking +).
   3. In the right-hand actions panel, search for Open URLs. Drag that action into the main workspace.
   4. Paste the following deep-link URL exactly into the URL field:
   x-apple.systempreferences:com.apple.Keyboard-Settings.extension?TextReplacements
   5. Assign your keyboard shortcut in the Shortcut Details sidebar panel. [1] 

------------------------------
Alternative: Fixed AppleScript for the Shortcuts App

If you still prefer using a Run AppleScript action block inside the Shortcuts app, use this modernized shell-command approach, which will safely launch the sheet on macOS Tahoe: [1] 

on run {input, parameters}
    do shell script "open \"x-apple.systempreferences:com.apple.Keyboard-Settings.extension?TextReplacements\""
    return input
end run

Let me know if the deep-link URL cleanly triggers the menu for you, or if you run into any permission alerts from the Shortcuts app!

[1] [[https://stackoverflow.com](https://stackoverflow.com/questions/78907541/native-macos-text-replacement-adding-records)](https://stackoverflow.com/questions/78907541/native-macos-text-replacement-adding-records)
[2] [[https://gist.github.com](https://gist.github.com/rmcdongit/f66ff91e0dad78d4d6346a75ded4b751)](https://gist.github.com/rmcdongit/f66ff91e0dad78d4d6346a75ded4b751)