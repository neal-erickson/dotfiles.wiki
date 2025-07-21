# nvim kickstart

Video demo: https://www.youtube.com/watch?v=stqUbv-5u2s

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
- https://lugh.ch/neovim-lessons-learned.html#imho-essential-extensions

Other nvim frameworks to evaluate:
- https://docs.astronvim.com/ (Less configuration, more oriented towards OOB)
- https://www.lazyvim.org/ (Less OOB than kickstart, popular, built on lazy.nvim)