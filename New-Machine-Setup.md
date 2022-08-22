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

# Programming

- Install [nvm](https://github.com/nvm-sh/nvm)
  - Don't use `homebrew` follow installation script


# Miscellaneous Applications

- Rectangle - Handy free window manager (replacement for Spectacle)
- [CheatSheet](https://www.mediaatelier.com/CheatSheet/) for displaying shortcuts

# OS X Settings
- Finder: Preferences: 
  - Show all filename extensions
  - Add 'nerickson' to sidebar
  - Add '~/dev' to sidebar
- General settings: 
  - Always show scrollbars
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