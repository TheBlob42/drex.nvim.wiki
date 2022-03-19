## \<CR> to toggle directories and open files

- use `<CR>` on a closed directory to open it
- use `<CR>` on an open directory to close it
- use `<CR>` on a file to open it

```lua
require('drex.config').configure {
    keybindings = {
        ['n'] = {
            ['<CR>'] = function()
                local drex = require('drex')
                local line = vim.api.nvim_get_current_line()

                if require('drex.utils').is_open_directory(line) then
                    drex.collapse_directory()
                else
                    drex.expand_element()
                end
            end
        }
    }
}
```

## Trash element

This example uses [trash-cli](https://github.com/andreafrancia/trash-cli) but you can use whatever command you prefer

```lua
require('drex.config').configure {
    keybindings = {
        ['n'] = {
            ['t'] = function()
                local line = vim.api.nvim_get_current_line()
                local element = require('drex.utils').get_element(line)
                vim.fn.jobstart("trash-put '" .. element .. "' &", { detach = true })
            end
        }
    }
}
```

## Open element with system default application

This example only works on Linux with `xdg-open` available on the PATH

> Check out `start` for Windows and `open` for MacOS as an alternative

```lua
require('drex.config').configure {
    keybindings = {
        ['n'] = {
            ['X'] = function()
                local line = vim.api.nvim_get_current_line()
                local element = require('drex.utils').get_element(line)
                vim.fn.jobstart("xdg-open '" .. element .. "' &", { detach = true })
            end
        }
    }
}
```

## Expand/Collapse all directories

Expand or collapse (recursively) all directories of the current DREX buffer

```lua
config.configure {
    keybindings = {
        ['n'] = {
            -- expand every directory in the current buffer
            ['O'] = function()
                local row = 1
                while true do
                    local line = vim.api.nvim_buf_get_lines(0, row - 1, row, false)[1]
                    if utils.is_closed_directory(line) then
                        drex.expand_element(0, row)
                    end
                    row = row + 1

                    if row > vim.fn.line('$') then
                        break
                    end
                end
            end,
            -- collapse every directory in the current buffer
            ['C'] = function()
                local row = 1
                while true do
                    local line = vim.api.nvim_buf_get_lines(0, row - 1, row, false)[1]
                    if utils.is_open_directory(line) then
                        drex.collapse_directory(0, row)
                    end
                    row = row + 1

                    if row > vim.fn.line('$') then
                        break
                    end
                end
            end,
        },
    },
}
```
