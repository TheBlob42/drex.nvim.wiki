## Vinegar

Add some [vim-vinegar](https://github.com/tpope/vim-vinegar) flavor:

- press `-` to jump to the parent directory
  - keep bouncing up, up, up...
- press `~` to jump into your home directory

```lua
local opts = { noremap = true, silent = true }
vim.api.nvim_set_keymap('n', '~', '<CMD>Drex ~<CR>', opts)
vim.api.nvim_set_keymap('n', '-', '<CMD>Drex %:p:h<CR>', opts)

require('drex.config').configure {
    keybindings = {
        ['n'] = {
            ['~'] = '<CMD>Drex ~<CR>',
            ['-'] = '<CMD>lua require("drex").open_parent_directory()<CR>',
        }
    }
}
```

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
