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

Refer to this [page](https://github.com/mel10c/nvim/wiki/1:--Editor-Settings)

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

## Appearance Related Plugins

Refer to this [page](https://github.com/mel10c/nvim/wiki/2:-Appearance-Related-Plugins)


## Editor Related Plugins

Refer to this [page](https://github.com/mel10c/nvim/wiki/3:-Editor-Related-Plugins)

## LSP + Cmp Plugins

Refer to this [page](https://github.com/mel10c/nvim/wiki/4:-Lsp---Cmp-Plugins)