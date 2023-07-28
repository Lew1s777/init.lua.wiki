Installation Guide
---

Manually Install

---

Dependency

- ``neovim`` of course(I'm currently using ``aur/[neovim-nightly](https://aur.archlinux.org/packages/neovim-nightly)``)(plugin ```dropbar.nvim``` requires neovim version >= 0.10.0dev , which is the latest experimental version)

- This config require ``pynvim``,install it with (your system shoud have ``python3`` configured before using this command)
```
pip install pynvim
```
or use ``[extra/python-pynvim](https://github.com/neovim/pynvim)``
- optional require archlinuxcn/``vim-fcitx`` for better input method switching
- optional require aur/``joshuto-git`` for file manager
- optional requrie extra/``lazygit``

- ``aur/[neovim-vim-compat](https://aur.archlinux.org/packages/neovim-vim-compat)`` for link & xxd hex support

- ``pacvim-git`` optionally,game that teaches you vim commands.

---

Install

- save your old config(if you have)
```
mv $HOME/.config/nvim $HOME/.config/nvim-old
```

- clone this repo
```
git clone --depth=1 https://github.com/Lew1s777/init.lua $HOME/.config/nvim
cd init.lua
```

- start your neovim to auto install nvim plugins(make sure you have accsess to github)
```
nvim
```
