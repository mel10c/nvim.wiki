# Nordim

A clean, and feature full nvim configuration template with nord colorscheme, written in lua

## Folder structure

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

See help with [`:help 'runtimepath'`](https://neovim.io/doc/user/options.html#'runtimepath')

---
## See detail explanations for:

- [Basic Editor Settings]()
- [Plugs]()
- [Snippets]()