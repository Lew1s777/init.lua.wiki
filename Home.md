Welcome to the ```init.lua``` wiki!

This is my personal neovim configuration.

```
                       _              ___             
 _ __   ___  _____   _(_)_ __ ___    / / |_   _  __ _ 
| '_ \ / _ \/ _ \ \ / / | '_ ` _ \  / /| | | | |/ _` |
| | | |  __/ (_) \ V /| | | | | | |/ / | | |_| | (_| |
|_| |_|\___|\___/ \_/ |_|_| |_| |_/_/  |_|\__,_|\__,_|  
```

---

#### installation

see [Installation Guide](https://github.com/Lew1s777/init.lua/wiki/Install)

---

#### usage

see [keybinds](https://github.com/Lew1s777/init.lua/wiki/keybind) and [commands](https://github.com/Lew1s777/init.lua/wiki/plugin-command)

---

#### plugin list

- plugin manager
  - [folke/lazy.nvim](https://github.com/folke/lazy.nvim) plugin manager
- visual
  - [treesitter](https://github.com/nvim-treesitter) highlight (also required by fun/cellular-animation)
    - [nvim-treesitter/playground](https://github.com/nvim-treesitter/playground) treesitter debug
    - [nvim-treesitter/nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) configurations and abstraction layer
    - [nvim-treesitter/nvim-treesitter-context](https://github.com/nvim-treesitter/nvim-treesitter-context) show code context
  - [Lew1s777/nvim-lines.lua](https://github.com/Lew1s777/nvim-lines.lua) statusline & tabline
  - [shellRaining/hlchunk.nvim](https://github.com/shellRaining/hlchunk.nvim) indent line
  - [Bekaboo/dropbar.nvim](https://github.com/Bekaboo/dropbar.nvim) (requrie neovimv0.10.0 & latest nerdfont) drop bar above
  - [petertriho/nvim-scrollbar](https://github.com/petertriho/nvim-scrollbar) scroll bar
  - [Lew1s777/nvim-notify](https://github.com/Lew1s777/nvim-notify) notify
  - [gelguy/wilder.nvim](https://github.com/gelguy/wilder.nvim) command bar
  - [yamatsum/nvim-cursorline](https://github.com/yamatsum/nvim-cursorline) cursorline
  - (disabled)[mhinz/vim-startify](https://github.com/mhinz/vim-startify) start screen
- dev
  - [neoclide/coc.nvim](https://github.com/neoclide/coc.nvim) conquer of completion
  - [SirVer/ultisnips](https://github.com/SirVer/ultisnips) snippets support
  - [ggandor/leap.nvim](https://github.com/ggandor/leap.nvim) leap
  - debug
    - (not finished)[puremourning/vimspector](https://github.com/puremourning/vimspector) debug
- input
  - [yaocccc/vim-fcitx2en](https://github.com/yaocccc/vim-fcitx2en) fcitx5 input switching
- call
  - [theniceboy/joshuto.nvim](https://github.com/theniceboy/joshuto.nvim) file manager
  - [kdheepak/lazygit.nvim](https://github.com/kdheepak/lazygit.nvim) git
  - (disabled)[github/copilot.vim](https://github.com/github/copilot.vim) ai support
  - [ibhagwan/fzf-lua](https://github.com/ibhagwan/fzf-lua) fzf support
- ft
  - markdown
    - [iamcco/markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim) markdown preview
    - [mzlogin/vim-markdown-toc](https://github.com/mzlogin/vim-markdown-toc) toc link generator
    - [dhruvasagar/vim-table-mode](https://github.com/dhruvasagar/vim-table-mode) table generator
- help
  - [folke/which-key.nvim](https://github.com/folke/which-key.nvim) keybind help
  - [yianwillis/vimcdoc](https://github.com/yianwillis/vimcdoc) additional doc
- fun
  - [Eandrju/cellular-automaton.nvim](https://github.com/Eandrju/cellular-automaton.nvim) fun
- startuptime
  - [dstein64/vim-startuptime](https://github.com/dstein64/vim-startuptime) nvim startuptime

---

#### GUI client

- [neovide](https://neovide.dev/index.html)

Provideing impressive animation.

---

#### tips

see [tips](https://github.com/Lew1s777/init.lua/wiki/Install#dependency)

---

#### troublem shooting

see [troublem shooting](https://github.com/Lew1s777/init.lua/wiki/Trouble-shooting)

---

#### todo


- switch to lua ✓
- switch to lazy.nvim ✓
  - vimspector ✗
- neovide support ✓
- document ✓
- maintain script ✗

---

#### antique vim-script config

if you are running nvim on some antique system like `Debian 11`(Unfortunately,that's what happening on my server),it may not support lua config.therefore you need to use vim-script to customize the text editor

click [here](https://github.com/Lew1s777/init.vim) to see my old vim-script based config
