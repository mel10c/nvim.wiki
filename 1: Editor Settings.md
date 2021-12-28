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
