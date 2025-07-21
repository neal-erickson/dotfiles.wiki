# nvim kickstart

Existing config: `~/.config/nvim/init.vim` (backed up to `~/dev/misc/nvim-init.vim`

Was just this, deferring to my legacy `~/.vimrc`:
```
set runtimepath^=~/.vim runtimepath+=~/.vim/after
let &packpath = &runtimepath
source ~/.vimrc
```

Setting up nvim using the quickstart: https://github.com/nvim-lua/kickstart.nvim

Blogs about it:
- https://blog.epheme.re/software/nvim-kickstart.html
- https://samiulsblog.com/upgrading-neovim-config-kickstart-nvim