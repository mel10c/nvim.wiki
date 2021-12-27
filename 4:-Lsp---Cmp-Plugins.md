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

<img src="image/cmp.png" alt="cmp" width="500">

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

<img src="image/cmp-path.png" alt="cmp-path" width="500">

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
