## Key pillars

- [packer.nvim](https://github.com/wbthomason/packer.nvim)
- [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)
- [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)
- [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)
- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

## Plugins

### Speed enhancements

- [lewis6991/impatient.nvim](https://github.com/lewis6991/impatient.nvim)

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
