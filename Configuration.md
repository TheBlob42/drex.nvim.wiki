## Vinegar

Add some [vim-vinegar](https://github.com/tpope/vim-vinegar) flavor:

- press `~` to jump into your home directory
- press `-` to jump to the parent directory
  - keep bouncing up, up, up...
- press `.` to pre-populate the element at the end of a `:` command line
  - e.g. press `.!chmod u+x` to get `:!chmod u+x /path/to/element`

```lua
local drex = require('drex')

---Open parent DREX buffer and focus current file
function _G.vinegar_parent()
    local path = vim.fn.expand('%:p')
    if path == '' then
        drex.open_directory_buffer() -- open at cwd
    else
        drex.open_directory_buffer(vim.fn.fnamemodify(path, ':h'))
        drex.focus_element(0, path)
    end
end

local opts = { noremap = true, silent = true }
vim.api.nvim_set_keymap('n', '~', '<CMD>Drex ~<CR>', opts)
vim.api.nvim_set_keymap('n', '-', '<CMD>lua vinegar_parent()<CR>', opts)

require('drex.config').configure {
    keybindings = {
        ['n'] = {
            ['~'] = '<CMD>Drex ~<CR>',
            ['-'] = '<CMD>lua require("drex").open_parent_directory()<CR>',
            ['.'] = function()
                local element = require('drex.utils').get_element(vim.api.nvim_get_current_line())
                local left = vim.api.nvim_replace_termcodes('<left>', true, false, true)
                vim.api.nvim_feedkeys(': ' .. element .. string.rep(left, #element + 1), 'n', true)
            end,
        }
    }
}
```

> If you're already using Neovim version `0.7.0` you can map the `vinegar_parent` function directly using `vim.keymap.set` (see [here](https://github.com/neovim/neovim/pull/16591))

## Buffer list

By default all DREX buffers are "listed" which means that they will be displayed in the buffer list (see `:help 'buflisted'` for more information). This allows you to easily navigate between already opened directories

If you don't like this behavior add the following snippet to your configuration:

```lua
vim.cmd('autocmd FileType drex setlocal nobuflisted')
```

## Cursor column

The `hide_cursor` configuration option will hide the cursor in DREX buffers by default via a custom `guicursor` setting. Maybe your terminal does not support this setting or you like to have the actual cursor as an additional marker for the current line. If you like this but also would like to keep the cursor at column 0 (to prevent it from "jumping around") you can use the following snippet

```lua
vim.cmd('autocmd CursorMoved <buffer> normal! 0')
```

> Save this snippet within your personal configuration in `ftplugin/drex.lua` for it to take effect

As an alternative you can also use the `on_enter` option

```lua
require('drex.config').configure {
    on_enter = function()
        vim.cmd [[
            augroup DrexCursor
                autocmd! * <buffer>
                autocmd CursorMoved <buffer> normal! 0
            augroup END
        ]]
    end
}
```

## Lualine setup

Add a custom [lualine](https://github.com/nvim-lualine/lualine.nvim) configuration for DREX buffers which shows the current path and the number of elements in the DREX clipboard in the statusline

![lualine](./imgs/lualine.png)

```lua
local function short_path()
    local path = require('drex.utils').get_root_path(0)
    return vim.fn.fnamemodify(path, ':~')
end

local function clipboard_entries()
    return vim.tbl_count(require('drex.actions').clipboard)
end

local drex_extension = {
    sections = {
        lualine_a = { short_path },
        lualine_z = { clipboard_entries }
    },
    filetypes = { 'drex' },
}

require('lualine').setup {
    extensions = { drex_extension },
    [...]
}
```
