A clean, and feature full nvim configuration template with nord colorscheme, written in lua. 
> Refer to the table of contents to the left to navigate.


# Folder structure

Instead of the usual `init.vim`, lua configurations uses the `init.lua`, which is located at the exact same directory (under `~/.config`).
Lua is a more structured and slimmer language compared to Vim Script. More detailed lua tutorial and explanation can be found here: [nvim-lua-guide](https://github.com/nanotee/nvim-lua-guide).

The folder structure for this configuration:

```text
📂 ~/.config/nvim
├── 📂 lua
│  ├── 🌑 mappings.lua
│  ├── 🌑 settings.lua
│  ├── 🌑 util.lua
│  └── 📂 plugins
│     └── ...                       # plugin configs
├── 📁 plugin
│     ├── 🌑 init.lua
│     └── 🌑 packer_compiled.lua
├── 📁 UltiSnips
│     └── ...                       # snipets
└── 🌑 init.lua
```

See more detailed help with [`:help 'runtimepath'`](https://neovim.io/doc/user/options.html#'runtimepath')


# Basic Editor settings

The [`init.lua`](https://github.com/mel10c/nvim/blob/master/init.lua) file is very very simple with a couple of lines of code, which is sourcing the `settings.lua`, `mappings.lua`, `util.lua` and requires a startup [plugin](https://github.com/lewis6991/impatient.nvim).

These 2 files are responsible for the basic editor settings of this configuration. (The part without plugins involved)

## Settings

The first file that the `init.lua` requires is this file: [`settings.lua`](https://github.com/mel10c/nvim/blob/master/lua/settings.lua)

This files contains all the `set` options normally found in Vim Script. There are 4 mains parts of the file:
1. **Colorscheme**: 
    - `onenord` theme under the [onenord](https://github.com/mel10c/onenord.nvim) plugin, explained later.
2. **Interface settings**
    - Contains all the `syntax`, `mouse`, `number` ... settings (view code for detail)
3. **Editor settings**
    - Contains all the `tabstop`, `smartcase`, `incsearch`, `spell`... settings (view code for detail)
4. **File range settings**
    - Contains all the `autochdir`, `hidden`, `timeoutlen` ... settings (view code for detail)

See help with lua syntax [here](https://github.com/nanotee/nvim-lua-guide#managing-vim-options)

## Mappings

The second file that `init.lua` requires is the "basic" mapping file: [`mappings.lua`](https://github.com/mel10c/nvim/blob/master/lua/mappings.lua)

Since this config also use the `whichkey` plugin, this mapping file only contains some of the "correction" mapping that helps to improve the vim experience. Please note that these "correction" is very personal, they are just the ones that fit with me.

Again, this file is separated to a couple of sections

- The first section is a **function** that helps to write the mappings in lua. I copied the function from this [blog](https://oroques.dev/notes/neovim-init/), pretty handy:
- The next section is about **navigation** fixes, since there are no comment in the code, below are mapping documentations

    | keys        | fix                | function                                                        |
    |-------------|--------------------|-----------------------------------------------------------------|
    | `<c-j>`     | `:m .+1<cr>==`     | move line down without messing up register                      |
    | `<c-k>`     | `:m .-2<cr>==`     | move line up without messing up register                        |
    | `J`         | `:m '>+1<cr>gv=gv` | move selection down without messing up register  in visual mode |
    | `K`         | `:m '>-2<cr>gv=gv` | move selection up without messing up register  in visual mode   |
    | `<c-u>`     | `<c-w>`            | delete a word in insert mode (more handly on keyboard)          |
    | `n`         | `nzz`              | move to next item and center                                    |
    | `N`         | `nzz`              | move to prev item and center                                    |
    | `<c-o>`     | `<c-o>zz`          | more to previous edit and center                                |
    | `<leader>o` | `<c-^>zz`          | move to previous buffer and center                              |

    * I also like to have `H` and `L` to move to the beginning or the end of the current line
    * However, `H`, `L` along with `j`, `k` were remapped to function with wrapped text
        + `j`, `k` to `gj`, `gk` if in wrapped line
        + `H`, `L` to `g^`, `g$` if in wrapped line
        + Conditional mapping is a little complex, check the code for details
- Then, the next section is about the window navigation for nvim
    * Used `Sl` and `Sj` to split left and down
    * `<leader>` + `hjkl` to navigate between splits
    * And the 4 arrow keys to resize the windows
- The next section is about enhancing editing

    | keys        | fix                                  | function                                                     |
    |-------------|--------------------------------------|--------------------------------------------------------------|
    | `y`         | y`]                                  | yank and go to end of selection in visual mode               |
    | `Y`         | `"+y`                                | yank to system clip baord in visual mode                     |
    | `p`         | `"_dP`                               | replace in visual mode without messing up register           |
    | `,p`        | `"_diwP`                             | repalce the word under cursor with last yank in normal mode  |
    | `<leader>p` | `"0p`                                | paste down last yank (`d` and `c` does not affect) in normal |
    | `<leader>d` | `"_d`                                | delete without messing up register                           |
    | `,f`        | `<Esc>/<++><CR>:nohlsearch<CR>"_c4l` | find next placeholder(`<++>`) and go there in insert mode    |
    | `;;`        | `%`                                  | find match (more handy on keyboard) in normal mode           |
    | `,`         | `,<c-g>u`                            | save secion, so don't undo too much in insert mode           |
    | `<leader>q` | `:q<cr>`                             | quit vim in normal mode                                      |
    | `<leader>w` | `:w<cr>`                             | write in normal mode                                         |
    | `<c-l>`     | <c-g>u<Esc>[s1z=`]a<c-g>u            | auto correct speeling (REALLY HANDY)                         |

- The next section is about mapping Emacs-style basic navigation in insert mode
    * Come handy with MacOS's system wide Emacs support
    * Use the control key (`<c->`) with `f, b, n, p` to navigate left, right, down, up
    * Use `<c-a>` and `<c-e>` to go to beginning and end of line
    * Use `<c-d>` to delete back
- Lastly, it some basic and short plugin mappings that does not need *Whichkey* reminders

# Plugins

To the plugins!

Before getting started, there are 2 helper functions that is very useful to get plugins started, they are stored in the [`util.lua`](https://github.com/mel10c/nvim/blob/master/lua/util.lua). Both were taken from the [nvchad's](https://github.com/NvChad/NvChad) config. These functions can help to improve the startup time for nvim.
1. lazy load (used in init.lua for the plugins)
2. Disabling some unused plugins (used in the init.lua for nvim)

---

The most important file that is responsible for all the plugins is the [`init.lua`](https://github.com/mel10c/dotfiles/blob/master/contents/.config/nvim/plugin/init.lua) file under the `plugin` folder. Note that this file is auto loaded.

Another important reference to keep in mind is the plugin folder located at [`nvim/lua/plugins`](https://github.com/mel10c/nvim/tree/master/lua/plugins). This folder contains individual configs for each plugin

## Packer

<img src="image/packer.gif" alt="packer" width="500">

This configuration uses [`Packer`](https://github.com/wbthomason/packer.nvim) as the plugin manager. It is a clean and easy one, with lots of community support.

- At the beginning of the `plugin/init.lua` file, it contains a auto install script for packer (commented out for now)
- It also requires the configurations for packer, with the function `packer` in the file [`plugins.misc`](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L107-L129) file
    * This function configs packer to use floating window for compile with sync, nice looking.
- After that, it startup with the function that takes in the `use` all of the other plugins in this configuration

## Basic system plugs

There are 4 plugins that are essential at startup to this configuration. These basic functional plugins does not have any additional configuration. All started in startup time except for `treesitter`, which auto loads in `BufRead`. Read more about autocmd in the help [doc](https://neovim.io/doc/user/autocmd.html).
1. [`nvim-lua/plenary.nvim`](https://github.com/nvim-lua/plenary.nvim) -- plugin to enhance lua abilities
2. [`wbthomason/packer.nvim`](https://github.com/wbthomason/packer.nvim) -- packer's plugin to manage itself
3. [`lewis6991/impatient.nvim`](https://github.com/lewis6991/impatient.nvim) -- plugin to improve nvim startup time
4. [`nvim-treesitter/nvim-treesitter`](https://github.com/nvim-treesitter/nvim-treesitter) -- plugin to enhance highlights (can do more)
    - This plugin is auto loaded in the `BufRead` event.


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



## LSP related plugins

### [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)

<img src="image/lspconfig.png" alt="lspconfig" width="500">

- **Purpose**: Easy config for native built in LSP (coc like functions)
- **Usage**: For all files that has lsp installed
- **Config**: [plugins.lspconfig](https://github.com/mel10c/nvim/blob/master/lua/plugins/lspconfig.lua)


### [nvim-lsp-installer](https://github.com/williamboman/nvim-lsp-installer)

<img src="image/lspinstall.png" alt="lspinstall" width="500">

- **Purpose**: A easy way to install and config lsp servers for required languages. Has a great UI as well.
- **Usage**: Use `LspInstall +` language name to install, 
- **Config**: configured in the same file as [lspconfig](https://github.com/mel10c/nvim/blob/master/lua/plugins/lspconfig.lua)


## Completion related plguins

### [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)

<img src="im/cmp.png" alt="cmp" width="500">

- **Purpose**: Autocompletion plugin framework
- **Usage**: Require other sources to work fully
- **Config**: [plugins.cmp](https://github.com/mel10c/nvim/blob/master/lua/plugins/cmp.lua)


#### [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp)

<img src="image/cmp-lsp.png" alt="cmp-lsp" width="500">

- Sources for lsp comletions


#### [cmp-nvim-lua](https://github.com/hrsh7th/cmp-nvim-lua)

<img src="image/cmp-api.png" alt="cmp-api" width="500">

- Source for Lua API inside of nvim


#### [cmp-buffer](https://github.com/hrsh7th/cmp-buffer)

<img src="image/cmp-buffer.png" alt="cmp-buffer" width="500">

- Source for buffer words completion, useful for names for jargon terms.


#### [cmp-path](https://github.com/hrsh7th/cmp-path)

<img src="image/cmp-pathth.png" alt="cmp-pathth" width="500">

- Source for files and folders directory completion.


#### [cmp-calc](https://github.com/hrsh7th/cmp-calc)

<img src="image/cmp-calc.png" alt="cmp-calc" width="500">

- Source for math calculation completion (operators in python format)


#### [cmp-look](https://github.com/octaltree/cmp-look)

<img src="image/cmp-look.png" alt="cmp-look" width="500">

- Source for spelling completion.

### ultisnips

- Wanted to switch to LuaSnip later
- As well as switching cmp-nvim-ultisnips to cmp_luasnip


