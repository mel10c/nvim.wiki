## Appearance related plugins

### [which-key](https://github.com/folke/which-key.nvim)

<img src="image/whichkey.png" alt="whichkey" width="500">


- **Purpose**: A plugin that helps with remembering the mappings in nvim
- **Usage**: Helps with `Telescope`, `Lsp` mappings mostly, also have register and mark support
- **Config**: [plugins.whichkey](https://github.com/mel10c/nvim/blob/master/lua/plugins/which-key.lua)

### Colorschemes

<img src="image/onenord.png" alt="onenord" width="500">

- **Purpose**: A wonderful contrasting while still nordic colorscheme.
- **Usage**: Makes a good looking UI. Support many plugins (which-key, packer, cmp ... etc.)
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L21-L26)
- Plugins:
    * [nightfox.nvim](https://github.com/EdenEast/nightfox.nvim) - Its `nordfox` option is the one of the best nord theme with good treesiter support
    * [onenord.nvim](https://github.com/mel10c/onenord.nvim) - This plugin is my personalized config based on this wonderful [colorscheme](https://github.com/rmehri01/onenord.nvim)


### [nvim-web-devicons](https://github.com/kyazdani42/nvim-web-devicons)

<img src="image/devicon.png" alt="devicon" width="500">

- **Purpose**: A UI enhancement plugin
- **Usage**: Add icons to a lot of UI plugins (nvim-tree, telescope, galaxyline, ... etc)
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L169-L188)


### [galaxyline.nvim](https://github.com/glepnir/galaxyline.nvim)

<img src="image/statusline_square.jpeg" alt="statusline_square" width="500">

<img src="image/statusline_round.jpeg" alt="statusline_round" width="500">

- **Purpose**: Get access to status info in a pretty way.
- **Usage**: For knowing mode, file directory, file name, lsp diagnosis, GitHub status, 
- **Config**: [plugins.statusline](https://github.com/mel10c/nvim/blob/master/lua/plugins/statusline.lua), [plugins.statusline_square](https://github.com/mel10c/nvim/blob/master/lua/plugins/statusline_square.lua)


### [bufferline.nvim](https://github.com/akinsho/bufferline.nvim)

<img src="image/bufferLine.png" alt="bufferLine" width="500">

- **Purpose**: A good looking UI for tabs in nvim
- **Usage**: Can display tabs, use `,` (I [mapped](https://github.com/mel10c/nvim/blob/master/lua/mappings.lua#L87-L92)) to navigate or delete.
- **Config**: [plugins.bufferline](https://github.com/mel10c/nvim/blob/master/lua/plugins/bufferline.lua)

### [indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim)

<img src="image/indentline.png" alt="indentline" width="500">

- **Purpose**: Make the indents easier to read
- **Usage**: For all files types that has indents
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L28-L48)


### [dashboard-nvim](https://github.com/glepnir/dashboard-nvim)

<img src="image/dashboard.png" alt="dashboard" width="500">

- **Purpose**: A better looking and convenient startup page.
- **Usage**: Provide shortcuts for packer sync, packer status, lsp stats, and other telescope shortcuts.
- **Config**: [plugins.dashboard](https://github.com/mel10c/nvim/blob/master/lua/plugins/dashboard.lua)


### [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)

<img src="image/gitsigns.gif" alt="gitsigns" width="500">

- **Purpose**: Make git status more visible in buffers
- **Usage**: Lazyloads for all git files.
- **Config**: [plugins.gitsigns](https://github.com/mel10c/nvim/blob/master/lua/plugins/gitsigns.lua)


### [nvim-tree.lua](https://github.com/kyazdani42/nvim-tree.lua)

<img src="image/nvimtree.png" alt="nvimtree" width="500">

- **Purpose**: Easy navigation for file explore, also has a pretty UI
- **Usage**: File navigation outside of the current directory.
- **Config**: [plugins.NvimTree](https://github.com/mel10c/nvim/blob/master/lua/plugins/NvimTree.lua)

### [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

<img src="image/telescope.png" alt="telescope" width="500">

- **Purpose**: REALLY GOOD file navigation UI tool.
- **Usage**: Navigate between between old files, files under directory, buffers, word grep ... and many more.
- **Config**: [plugins.telescope](https://github.com/mel10c/nvim/blob/master/lua/plugins/telescope.lua)
- Add on plugins: [nvim-telescope/telescope-fzf-native.nvim](https://github.com/nvim-telescope/telescope-fzf-native.nvim)


### [vim-neoclip](https://github.com/AckslD/nvim-neoclip.lua)

<img src="image/neoclip.png" alt="neoclip" width="500">

- **Purpose**: Good clipboard manager inside nvim
- **Usage**: Use telescope as the UI to select clipboard history.
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L190-L223)


### [symbols-outline](https://github.com/simrat39/symbols-outline.nvim)

<img src="image/symbolOutLine.png" alt="symbolOutLine" width="500">

- **Purpose**: Good for code referencing, especially for large files.
- **Usage**: Lazyloads by commend: `SymbolsOutline`, display at right side.
- **Config**: No extra config needed, uses `vim.g` varaibel called `symbols_outline` as defaults.


### [nvim-colorizer](https://github.com/norcalli/nvim-colorizer.lua)

<img src="image/colorizer.png" alt="colorizer" width="500">

- **Purpose**: Convenient color display inside buffer
- **Usage**: Lazyloads by command: `ColorizerToggle`
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L58-L77)


### [vim-table-mode](https://github.com/dhruvasagar/vim-table-mode)

<img src="image/tableMode.gif" alt="tableMode" width="500">

> ‼️ A vim plugin, NOT WRITTEN IN LUA

- **Purpose**: Easy and clean helper for table in markdown files.
- **Usage**: Lazyloads by shortcut `<leader>tm` in markdown or pandoc files
- **Config**: No config (its a vim plugin, not written for nvim, in VimL, not Lua)


### [vimtex](https://github.com/lervag/vimtex)

<img src="image/vimtex.png" alt="vimtex" width="500">

> ‼️ A vim plugin, NOT WRITTEN IN LUA

- **Purpose**: A good helper plugin for writing latex (can compile in real time)
- **Usage**: Lazyloads in tex file only. `<leader>x` are shortcuts to compile the file
- **Config**: [plugins.misc](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L150-L159), config are global variables


### [todo-comments](https://github.com/folke/todo-comments.nvim)

<img src="image/todo.png" alt="todo" width="500">

- **Purpose**: Good display UI for todo comments reminder
- **Usage**: Uses telescope's UI, lazyloads by command `TodoTelescope`
- **Config**: [plugins.todo](https://github.com/mel10c/nvim/blob/master/lua/plugins/todo.lua)
