## Inspiration

- https://github.com/Allaman/nvim
- https://github.com/folke/dot
- https://github.com/nvim-lua/kickstart.nvim
- https://github.com/alpha2phi/neovim-for-beginner - [blog](https://alpha2phi.medium.com/learn-neovim-the-practical-way-8818fcf4830f#545a)

## Key pillars

- [packer.nvim](https://github.com/wbthomason/packer.nvim)
- [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)
- [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)
- [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)
- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

## Plugins

### [blackCauldron7/surround.nvim](https://github.com/blackCauldron7/surround.nvim)

Alternative: [tpope/vim-surround](https://github.com/tpope/vim-surround)

#### Keybindings

Visual:

- `s<char>`

Normal:

- add: `sa{motion}{char}`
- replace: `sr<from><to>`
- delete: `sd<char>`
- repeat: `ss`
- cycle quotes: `stq`
- cycle brackets: `stb`

Insert:

- `<c-s><char>`
- `<c-s><char><space>`
- `<c-s><char><c-s>`

### [numToStr/Comment.nvim](https://github.com/numToStr/Comment.nvim)

#### Keybindings

Normal/Visual:

- line comment: `<leader>cc`
- block comment: `<leader>cb`
- eol comment (Normal mode only): `<leader>ca`

### [lewis6991/gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)

#### Keybindings

```
    ['n ]c'] = { expr = true, "&diff ? ']c' : '<cmd>Gitsigns next_hunk<CR>'"},
    ['n [c'] = { expr = true, "&diff ? '[c' : '<cmd>Gitsigns prev_hunk<CR>'"},

    ['n <leader>hs'] = '<cmd>Gitsigns stage_hunk<CR>',
    ['v <leader>hs'] = ':Gitsigns stage_hunk<CR>',
    ['n <leader>hu'] = '<cmd>Gitsigns undo_stage_hunk<CR>',
    ['n <leader>hr'] = '<cmd>Gitsigns reset_hunk<CR>',
    ['v <leader>hr'] = ':Gitsigns reset_hunk<CR>',
    ['n <leader>hR'] = '<cmd>Gitsigns reset_buffer<CR>',
    ['n <leader>hp'] = '<cmd>Gitsigns preview_hunk<CR>',
    ['n <leader>hb'] = '<cmd>lua require"gitsigns".blame_line{full=true}<CR>',
    ['n <leader>hS'] = '<cmd>Gitsigns stage_buffer<CR>',
    ['n <leader>hU'] = '<cmd>Gitsigns reset_buffer_index<CR>',
```

##

https://github.com/kevinhwang91/nvim-hlslens
