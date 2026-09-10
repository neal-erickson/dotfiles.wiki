# First Things

- Install iTerm2
  - This usually triggers XCode command line tools also...
- Install [Homebrew](https://brew.sh/) 
  -`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

# Terminal

- Install [oh-my-zsh](https://ohmyz.sh/)
- Reference: https://zsh.sourceforge.io/Intro/intro_3.html
- ssh-agent for Git setup (https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent)
  - `ssh-add -K ~/.ssh/id_rsa`
  - Note: change the path to where your id_rsa key is located.
  - `ssh-add -A` (not needed if only one key used)
  - Create (or edit if it exists) the following ~/.ssh/config file:
```
Host *
  UseKeychain yes
  AddKeysToAgent yes
  IdentityFile ~/.ssh/id_rsa
```

### Terminal emulators

- iTerm2: Classic OSX option, kind of clunky
- alacritty: Godfather of modern minimal terminal emulators
- kitty: Feature-rich, slower alacritty
- ghostty: Newer mix of both, perhaps?

# Misc Packages
- `tree` from Ubuntu: very handy for showing a file tree (`brew install tree`)
- `htop`: Very fancy interactive `top` replacement (`brew install htop`)
- `bat`: `cat` with syntax highlighting and line numbers (`brew install bat`)

# Docker (M1)

Without a Docker Desktop license, can install Rancher Desktop (https://docs.rancherdesktop.io/)
- Kubernetes cluster not necessary
- Will add its docker & docker-compose shims to PATH automatically

# Miscellaneous Applications

- Window manager: ShortCat - replacement for Rectangle (replacement for Spectacle)
- [CheatSheet](https://www.mediaatelier.com/CheatSheet/) for displaying shortcuts

# Work-related Applications

- Postman 2
- Docker Desktop
- VSCode
- Redis Insight

# OS X Settings
- Finder: Preferences: 
  - Show all filename extensions
  - Add 'nerickson' to sidebar
  - Add '~/dev' to sidebar
- General settings: 
  - Always show scrollbars
- Mouse
  - "Un-natural" scroll
  - Secondary click: `click on right side`
  - 5 pips tracking speed
- Hot corners:
  - bottom-right, mission control
  - group similar windows 
- Sound 
  - Choose `Show in menu bar`
- Screenshots location
  - Command + Shift + 5, click "Options", change location ([tutorial](https://www.maketecheasier.com/change-screenshot-save-folder-mac/))
- Using Windows keyboard:
  - ` Change "Modifier Keys" to switch Option and Command to make it match the laptop keyboard (see [here](http://osxdaily.com/2018/01/31/use-windows-pc-keyboard-mac-remap-option-command-keys/))
- Always show hidden files:
  - Run: `defaults write com.apple.finder AppleShowAllFiles true; killall Finder`
- Disable smart quotes:
  - Disable in System Preferences -> Keyboard -> Text
- Keyboard: Text Replacements
  - Add in ascii art https://github.com/dysfunc/ascii-emoji
- Swap Capslock to Esc for Vim happiness:
  - Settings -> Keyboard -> Keyboard Shortcuts -> Modifier Keys -> map Capslock to Esc

# Keyboard Text Replacements

Sources:
- https://asciimoji.com/
- https://emojicombos.com/ASCII-Emoticons

| Replace | With |
| --- | --- |
| zzbear | `ʕ•ᴥ•ʔ`
| zzconfused | ¿ⓧ_ⓧﮌ
| zzcrying | ಥ﹏ಥ
| zzdance | ᕕ(⌐■_■)ᕗ ♪♬
| zzdepress | (︶︹︶)
| zzderp | (ﾉ☉ヮ⚆)ﾉ ⌒*:･ﾟ✧
| zzdisappoint | ಠ_ಠ
| zzeyeroll | (◔_◔)
| zzfight | (ง •̀_•́)ง
| zzflat | ._.
| zzgimme | ༼ つ ◕_◕ ༽つ
| zzglory | ヽ(´ー｀)ノ
| zzjudge | {ಠʖಠ}
| zznuclear | ☢
| zzomg | ◕_◕
| zzpoint | (☞ﾟヮﾟ)☞
| zzrageflip | (ノಠ益ಠ)ノ彡┻━┻
| zzriot | ୧༼ಠ益ಠ༽୨
| zzsad | ( ͡°ʖ̯ ͡°)
| zzshark | ( ˇ෴ˇ )
| zzshades | (っ▀¯▀)つ
| zzshrug |  ¯\_(ツ)_/¯
| zzsing | (っ•́｡•́)♪♬
| zzsword | o()xxxx[{::::::::::::::::::>
| zztableflip | (╯°□°）╯︵ ┻━┻
| zztired | ( ͡ಠ ʖ̯ ͡ಠ)
| zzunflip | ┬──┬ ノ(ò_óノ)
| zzwizard | (∩｀-´)⊃━☆ﾟ.*･｡ﾟ
| zzworried | (´･_･`)
| zzwtf | (⊙＿⊙')
| zzyolo | Yᵒᵘ Oᶰˡʸ Lᶤᵛᵉ Oᶰᶜᵉ
| zzzombie | [¬º-°]¬
 