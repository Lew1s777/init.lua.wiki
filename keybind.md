Keybind
===

<details>
<summary>Things to know</summary>

- Here assumes that you understand the logic of using vim, such as switching between normal mode and insert mode

- This keybind is designed for colemak layout,if ur using qwerty layout,use ```lua/keymapd.lua```(which may be out of dated).

- Only basic keybinds are listed here.For my complex customization, see ```lua/keymap.lua```

- The keys shown here may not be up to date,Please refer to lua/keymap.lua if you have any questions.(The key with "Class -> Function" is the configuration of the plug-in, you can find the plug-in configuration file that provides the key according to the class).

- my leader key is <kbd>space</kbd>

- I added the corresponding vanilla keys to the table, so that you can use it as reminder even if you do not use my configuration.

- Auto complete function I am using is provided by coc.nvim,the vanilla keymap I give is the default vim build-in auto complete function.There are some differences between the two.

- Do not use <kbd>⌃Control</kbd><kbd>c</kbd>、<kbd>⌃Control</kbd><kbd>z</kbd> or <kbd>⌃Control</kbd><kbd>b</kbd>,they are already occupied by shell & tmux

- in vim,cut=delete

</details>

---
<details>
<summary>basic keymap</summary>

| keymap                                                         | function                              | vanilla keymap                                                                                            |
|----------------------------------------------------------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------|
| <kbd>⇧Shift</kbd><kbd>q</kbd>                                  | quit&save                             | <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd>                                                                      |
| <kbd>⌃Control</kbd><kbd>q</kbd>                                | quit                                  | <kbd>:</kbd><kbd>q</kbd>                                                                                  |
| <kbd>?</kbd>                                                   | replace                               | <kbd>:%s/old/new/gc</kbd>                                                                                 |
| <kbd>/</kbd>                                                   | search                                | <kbd>/</kbd>                                                                                              |
| <kbd>:</kbd>                                                   | command                               | <kbd>:</kbd>                                                                                              |
| <kbd>⇥Tab</kbd>                                                | dev->auto complete                    | <kbd>⌃Control</kbd><kbd>u</kbd>
| <kbd>⎋Esc</kbd>                                                | normal mode                           | <kbd>⎋Esc</kbd>                                                                                           |
| <kbd>d</kbd>                                                   | leap to line                          | <kbd>g</kbd>                                                                                              |
| <kbd>⇧Shift</kbd><kbd>d</kbd>                                  | leap to last line                     | <kbd>G</kbd>                                                                                              |
| <kbd>d</kbd><kbd>d</kbd>                                       | leap to first line                    | <kbd>g</kbd><kbd>g</kbd>                                                                                  |
| <kbd>z</kbd>                                                   | find forward                          | <kbd>f</kbd>                                                                                              |
| <kbd>⇧Shift</kbd><kbd>z</kbd>                                  | find backward                         | <kbd>F</kbd>                                                                                              |
| <kbd>c</kbd>                                                   | copy                                  | <kbd>y</kbd>                                                                                              |
| <kbd>⇧Shift</kbd><kbd>c</kbd>                                  | copy line                             | <kbd>Y</kbd>                                                                                              |
| <kbd>x</kbd>                                                   | cut                                   | <kbd>y</kbd>                                                                                              |
| <kbd>⇧Shift</kbd><kbd>x</kbd>                                  | cut line                              | <kbd>Y</kbd>                                                                                              |
| <kbd>v</kbd>                                                   | paste                                 | <kbd>p</kbd>                                                                                              |
| <kbd>t</kbd>                                                   | select(visual mode)                   | <kbd>v</kbd>                                                                                              |
| <kbd>⇧Shift</kbd><kbd>t</kbd>                                  | select(visual line mode)              | <kbd>⇧Shift</kbd><kbd>v</kbd>                                                                             |
| <kbd>⌃Control</kbd><kbd>t</kbd>                                | select(visual block mode)             | <kbd>⌃Control</kbd><kbd>v</kbd>                                                                           |
| <kbd>u</kbd>                                                   | undo                                  | <kbd>u</kbd>                                                                                              |
| <kbd>p</kbd> or <kbd>g</kbd>                                   | insert mode                           | <kbd>a</kbd> or <kbd>i</kbd>                                                                              |
| <kbd>⇧Shift</kbd><kbd>p</kbd> or <kbd>⇧Shift</kbd><kbd>g</kbd> | insert mode & go to start/end of line | <kbd>⇧Shift</kbd><kbd>a</kbd> or <kbd>⇧Shift</kbd><kbd>i</kbd>                                            |
| <kbd>w</kbd> or <kbd>i</kbd>                                   | movekey(↑up)                          | <kbd>gk</kbd>                                                                                             |
| <kbd>r</kbd> or <kbd>e</kbd>                                   | movekey(↓down)                        | <kbd>gj</kbd>                                                                                             |
| <kbd>a</kbd> or <kbd>n</kbd>                                   | movekey(←left)                        | <kbd>gh</kbd>                                                                                             |
| <kbd>s</kbd> or <kbd>o</kbd>                                   | movekey(→right)                       | <kbd>gl</kbd>                                                                                             |
| <kbd>⇧Shift</kbd><kbd>[movekey]</kbd>                          | move by 1word/7line                   | [see lua/keymap.lua]                                                                                      |
| <kbd>⌃Control</kbd><kbd>[movekey]</kbd>                        | move to limit                         | [see lua/keymap.lua]                                                                                      |
| <kbd>space</kbd><kbd>[movekey]</kbd>                           | focus split screen                    | <kbd>⌃Control</kbd><kbd>w</kbd><kbd>[movekey]</kbd>                                                       |
| <kbd>space</kbd><kbd>⇧Shift</kbd><kbd>[movekey]</kbd>          | split                                 | [see lua/keymap.lua]                                                                                      |
| <kbd>space</kbd><kbd>⌃Control</kbd><kbd>[movekey]</kbd>        | move cunline                          | <kbd>⌃Control</kbd><kbd>w</kbd><kbd>t</kbd><kbd>⌃Control</kbd><kbd>w</kbd><kbd>⇧Shift</kbd><kbd>h/k</kbd> |
| <kbd>⇧Shift</kbd><kbd>f</kbd>                                  | new file                              | <kbd>:tabe</kbd><kbd>↩Enter</kbd>                                                                         |
| <kbd>⌃Control</kbd><kbd>p</kbd>                                | previous file                         | <kbd>:-tabnext</kbd><kbd>↩Enter</kbd>
| <kbd>⌃Control</kbd><kbd>g</kbd>                                | next file                             | <kbd>:+tabnext</kbd><kbd>↩Enter</kbd>
| <kbd>-</kbd>                                                   | number--                              | <kbd>⌃Control</kbd><kbd>x</kbd>
| <kbd>-</kbd>                                                   | number++                              | <kbd>⌃Control</kbd><kbd>a</kbd>
| <kbd>space</kbd><kbd>c</kbd>                                   | reverse letter case                   | <kbd>~</kbd>
| <kbd>⇧Shift</kbd><kbd>h</kbd>                                  | start hex                             | <kbd>:%!xxd</kbd><kbd>↩Enter</kbd>                                                                        |
| <kbd>⌃Control</kbd><kbd>h</kbd>                                | stop hex                              | <kbd>:%!xxd -r</kbd><kbd>↩Enter</kbd>                                                                     |
| <kbd>f</kbd><kbd>=</kbd>                                       | spell check                           |

</details>

---

<details>
<summary>fold content</summary>

| keymap                   | function                          |
|--------------------------|-----------------------------------|
| <kbd>f</kbd><kbd>f</kbd> | create fold(for selected content) |
| <kbd>f</kbd><kbd>o</kbd> | open fold                         |
| <kbd>f</kbd><kbd>r</kbd> | open fold                         |
| <kbd>f</kbd><kbd>c</kbd> | close fold                        |
| <kbd>f</kbd><kbd>w</kbd> | close fold                        |

</details>

---

<details>
<summary>cursor move shortcut</summary>

<details>
<summary>1.hop</summary>

Perssing <kbd>'</kbd>,Then use the middle row of keys as a number key to enter the number of rows to move down, and then press <kbd>Space</kbd> to jump to the specified line below.start with <kbd>"</kbd>if you want to move cursor up

- Remember:
    - This feature ranges from 1 to 200
    - It works in ``Normal`` and ``Visual`` mode
    - relevant file ``nvim/lua/keymap/hop.lua``
</details>

<details>
<summary>2.leap.nvim</summary>

- Press <kbd>⎋Esc</kbd> to enter leap mode,then type char located the place you want to move to.
</details>

</details>

---

<details>
<summary>AI support</summary>

Login your Codium account with
```
:Codium Auth
```

Then you have access to this function!default keybinds here(In my rc,keys decorated with <kbd>Alt</kbd> are used for ai function) 
| keymap                     | function                    |
|----------------------------|-----------------------------|
| <kbd>Alt</kbd><kbd>a</kbd> | accept ai suggestion        |
| <kbd>Alt</kbd><kbd>n</kbd> | next suggestion             |
| <kbd>Alt</kbd><kbd>N</kbd> | previous suggestion         |
| <kbd>Alt</kbd><kbd>x</kbd> | clear suggestion            |
| <kbd>Alt</kbd><kbd>m</kbd> | manually trigger suggestion |

</details>

---
<details>
<summary>Miscs(Mainly plug-in shortcut keys)</summary>

| keymap                                   | function                  | vanilla keymap                                                                         |
|------------------------------------------|---------------------------|----------------------------------------------------------------------------------------|
| <kbd>f</kbd><kbd>space</kbd>             | call->joshuto filemanager | <kbd>:Joshuto</kbd><kbd>↩Enter</kbd>
| <kbd>⌃Control</kbd><kbd>f</kbd>          | call->fzf interface       | <kbd>:FzfLua</kbd><kbd>↩Enter</kbd>
| <kbd>space</kbd><kbd>t</kbd>             | dev->translate            | ``<Plug>(coc-translator-p)``                                                           |
| <kbd>space</kbd><kbd>r</kbd><kbd>r</kbd> | fun->rain                 | <kbd>:CellularAutomation</kbd><kbd>space</kbd><kbd>make_it_rain</kbd><kbd>↩Enter</kbd>
| <kbd>⇧Shift</kbd>``\`` (insert mode)     | markdown table            |                                                                                        |

</details>
