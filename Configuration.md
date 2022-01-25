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
