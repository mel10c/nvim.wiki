A clean, and feature full nvim configuration template with nord colorscheme, written in lua.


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

Refer to this [page](https://github.com/mel10c/nvim/wiki/1:-Editor-Settings)

# Plugins

To the plugins!

Before getting started, there are 2 helper functions that is very useful to get plugins started, they are stored in the [`util.lua`](https://github.com/mel10c/nvim/blob/master/lua/util.lua). Both were taken from the [nvchad's](https://github.com/NvChad/NvChad) config. These functions can help to improve the startup time for nvim.
1. lazy load (used in init.lua for the plugins)
2. Disabling some unused plugins (used in the init.lua for nvim)

---

The most important file that is responsible for all the plugins is the [`init.lua`](https://github.com/mel10c/nvim/blob/master/plugin/init.lua) file under the `plugin` folder. Note that this file is auto loaded.

Another important reference to keep in mind is the plugin folder located at [`nvim/lua/plugins`](https://github.com/mel10c/nvim/tree/master/lua/plugins). This folder contains individual configs for each plugin

## Packer

<img src="image/packer.gif" alt="packer" width="500">

This configuration uses [`Packer`](https://github.com/wbthomason/packer.nvim) as the plugin manager. It is a clean and easy one, with lots of community support.

- At the beginning of the `plugin/init.lua` file, it contains a auto install script for packer (commented out for now)
- It also requires the configurations for packer, with the function `packer` in the file [`plugins.misc`](https://github.com/mel10c/nvim/blob/master/lua/plugins/misc.lua#L112-L134) file
    * This function configs packer to use floating window for compile with sync, nice looking.
- After that, it startup with the function that takes in the `use` all of the other plugins in this configuration


## Basic system plugs

There are 4 plugins that are essential at startup to this configuration. These basic functional plugins does not have any additional configuration. All started in startup time except for `treesitter`, which auto loads in `BufRead`. Read more about autocmd in the help [doc](https://neovim.io/doc/user/autocmd.html).
1. [`wbthomason/packer.nvim`](https://github.com/wbthomason/packer.nvim) -- packer's plugin to manage itself
2. [`nvim-lua/plenary.nvim`](https://github.com/nvim-lua/plenary.nvim) -- plugin to enhance lua abilities
3. Startup improvement plugins
    - [`lewis6991/impatient.nvim`](https://github.com/lewis6991/impatient.nvim) -- plugin to improve nvim startup time
    - [`nathom/filetype.nvim`](https://github.com/nathom/filetype.nvim) -- another plugin to improve startup time
4. [`nvim-treesitter/nvim-treesitter`](https://github.com/nvim-treesitter/nvim-treesitter) -- plugin to enhance highlights (can do more)
    - This plugin is auto loaded in the `BufRead` event.


## LSP + Cmp Plugins

Refer to this [page](https://github.com/mel10c/nvim/wiki/2:-Lsp-&-Cmp-Plugins)

## Appearance Related Plugins

Refer to this [page](https://github.com/mel10c/nvim/wiki/3:-Appearance-Related-Plugins)


## Editor Related Plugins

Refer to this [page](https://github.com/mel10c/nvim/wiki/4:-Editor-Related-Plugins)

