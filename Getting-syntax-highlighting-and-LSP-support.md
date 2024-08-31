There are no plans to implement a language server specifically for pysh. Instead, the recommendation (which is, admittedly, somewhat annoying) is to associate the file extension with Python; because a majority of the Pysh syntax is Python, this should be useful in general.

For VS Code, use <kbd>Ctrl/Cmd</kbd> + <kbd>k</kbd> <kbd>m</kbd>, or <kbd>Ctrl/Cmd</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> and type "change language mode". One of the options should be "Configure file association for '.pysh'", which you can use.

For neovim, add the following to your `init.lua` (or any file that's imported by it):

```lua
vim.filetype.add {
  extension = {
    pysh = 'python',
  },
}

vim.api.nvim_create_autocmd({ 'BufRead', 'BufNewFile' }, {
  pattern = '*.pysh',
  callback = function()
    vim.bo.filetype = 'python'
  end,
})
```

This is, of course, not a perfect solution, and you will have a few false positives (especially with the `EXIT_CODE` and `STDERR` variables being identified as not defined). However, a lot of the functionality, such as go to definition, should work as normal.