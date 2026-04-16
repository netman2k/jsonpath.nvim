This is a Neovim-only plugin containing a function to return a path to access
the value under the cursor by using treesitter. It may help you understand how
to access even deeply nested values in JSON files.

A "JSON path" is a [jq](https://github.com/stedolan/jq)-like expression, such
as `.` for root, `.[0]` for the first array item, `.name` for the property
"name" of an object.

[jsonpath-nvim-demo.webm](https://user-images.githubusercontent.com/39670535/194754315-57601183-fd1e-4633-982b-66c0c77fea29.webm)

*Colorscheme is [vim-moonfly-colors](https://github.com/bluz71/vim-moonfly-colors)*

# Dependencies

- [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter/) with the `json` parser installed (`:TSInstall json`).

# Installation

## lazy.nvim

```lua
{
  "philippdrebes/jsonpath.nvim",
  ft = "json",
  dependencies = { "nvim-treesitter/nvim-treesitter" },
  opts = {},
}
```

## AstroNvim (lazy.nvim)

Add to `~/.config/nvim/lua/plugins/jsonpath.lua`:

```lua
return {
  "philippdrebes/jsonpath.nvim",
  ft = "json",
  dependencies = { "nvim-treesitter/nvim-treesitter" },
  opts = {},
  keys = {
    { "<leader>jp", function() print(require("jsonpath").get()) end, desc = "Show JSON path", ft = "json" },
    { "<leader>jy", function() vim.fn.setreg("+", require("jsonpath").get()) end, desc = "Yank JSON path", ft = "json" },
  },
}
```

# Usage

`require("jsonpath").get()` returns the JSON path at the cursor as a plain string. Wire it into any UI you prefer:

## Winbar

```lua
-- in after/ftplugin/json.lua
if vim.fn.exists("+winbar") == 1 then
  vim.opt_local.winbar = "%{%v:lua.require'jsonpath'.get()%}"
end
```

Or via setup:

```lua
require("jsonpath").setup({
  show_on_winbar = true
})
```

## Keymaps

```lua
-- in after/ftplugin/json.lua

-- print json path
vim.keymap.set("n", "<leader>jp", function()
  print(require("jsonpath").get())
end, { desc = "show json path", buffer = true })

-- copy json path to system clipboard
vim.keymap.set("n", "<leader>jy", function()
  vim.fn.setreg("+", require("jsonpath").get())
end, { desc = "yank json path", buffer = true })
```

## Vim script

```vim
" in after/ftplugin/json.vim

" show json path in the winbar
if exists('+winbar')
  setlocal winbar=%{luaeval('require\"jsonpath\".get()')}
endif

" send json path to clipboard
nnoremap <buffer> y<C-p> :let @+=luaeval('require"jsonpath".get()')<CR>
```
