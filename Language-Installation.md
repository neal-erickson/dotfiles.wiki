# Node

- Install [nvm](https://github.com/nvm-sh/nvm)
  - Don't use `homebrew` follow installation script
- Install whatever versions needed via `nvm install <version>` (first installed becomes default)

# Go

- Install golang: `brew install go`
- Add path to `.bashrc` or `.zshrc`: `export GOPATH=~/dev/go`
- Create Go home directory: `mkdir -p $GOPATH $GOPATH/src $GOPATH/pkg $GOPATH/bin`

# Java

- Install `jenv` for multiple Java versions
  - `brew install jenv`
  - Add following to `.zshrc`:
```
export PATH="$HOME/.jenv/bin:$PATH"
eval "$(jenv init -)"
```
- Maven
  - Homebrew installation: `brew install maven`
  - Make sure maven install location in path, e.g.: `/opt/homebrew/Cellar/maven/3.8.6`