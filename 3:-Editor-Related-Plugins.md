## Editor related plugins

### [nvim-autopairs](https://github.com/windwp/nvim-autopairs)

<img src="image/autopair.gif" alt="autopair" width="500">

- **Purpose**: Helpful for auto completing braces in writing.
- **Usage**: In all files.
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L79-L90)


### [vim-surround](https://github.com/tpope/vim-surround)

<img src="image/surround.gif" alt="surround" width="500">

> ‼️ A vim plugin, NOT WRITTEN IN LUA

- **Purpose**: Fast changing of braces and other symbols
- **Usage**: With commands `cs+` braces to change, `ds+` braces to delete, select than `S` to add. Read more in its GitHub repo.
- **Config**: No config (its a vim plugin, not written for nvim, in VimL, not Lua)


### [bullets.vim](https://github.com/dkarter/bullets.vim)

<img src="image/bullets.png" alt="bullets" width="500">

> ‼️ A vim plugin, NOT WRITTEN IN LUA

- **Purpose**: Fast add bullet points in markdown files.
- **Usage**: Lazyload for markdown or pandoc files
- **Config**: No config (its a vim plugin, not written for nvim, in VimL, not Lua)


### [Comment.nvim](https://github.com/numToStr/Comment.nvim)

<img src="image/comment.gif" alt="comment" width="500">

- **Purpose**: Easy comment and uncomments, audo match format to current file type
- **Usage**: All file when commenting.
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L50-L56)


### [vim-matchup](https://github.com/andymass/vim-matchup)

> ‼️ A vim plugin, NOT WRITTEN IN LUA

<img src="image/matchup.gif" alt="matchup" width="500">

- **Purpose**: Make matching easy to see and navigate/
- **Usage**: Hover on the pair, it would highlight another pair (color depends of colorscheme). Use `%` to jump.
- **Config**: No config (its a vim plugin, not written for nvim, in VimL, not Lua)


### [vim-easy-align](https://github.com/junegunn/vim-easy-align)

> ‼️ A vim plugin, NOT WRITTEN IN LUA

<img src="image/easyAlign.gif" alt="easyAlign" width="500">

- **Purpose**: Make alignment easier
- **Usage**: Lazyloaded (only loads if `EasyAlign` is entered as a commend)
- **Config**: No config (its a vim plugin, not written for nvim, in VimL, not Lua)


### [dressing.nvim](https://github.com/stevearc/dressing.nvim)

<img src="image/dressing.gif" alt="dressing" width="500">

- **Purpose**: A good UI for native lsp actions. Takes advantage of nvim 0.6 updates on UI.
- **Usage**: For rename(refactor), quick actions (using Telescope UI)
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L161-L167)
