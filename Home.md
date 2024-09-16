# TODO

- [ ] CI
  - [ ] lint
  - [ ] nvim healthcheck (check ERROR)
  - [ ] other distros


- [ ] neovim plugins
  - [ ] [vim-rengbang](https://github.com/deris/vim-rengbang)
  - [ ] DAP
    - lang
      - [x] Rust
      - [ ] others
    - [ ] replace nvim-dap-projects with other plugins or a self-written scripts/plugins
      - nvim-dap-projects removes existing adapters/configurations before loading local lua file.
        But I want to merge them.
  - [ ] [nvim-ufo](https://github.com/kevinhwang91/nvim-ufo) : folder using lsp or tree-sitter
  - [ ] git interface
    - [ ] neogit
    - ...
  - [ ] [avante.nvim](https://github.com/yetone/avante.nvim) : AI
  - [ ] [yazi.nvim](https://github.com/mikavilpas/yazi.nvim) : yazi (File explorer) on floating windows
  - Installed
    - [x] [nvim-surround](https://github.com/kylechui/nvim-surround)
    - [x] [close-buffers.nvim](https://github.com/kazhala/close-buffers.nvim)
    - [x] [dial.nvim](https://github.com/monaqa/dial.nvim)
    - [x] [flash.nvim](https://github.com/folke/flash.nvim)
    - [x] nvim-dap
    - [x] nvim-dap-ui
    

- learn how to use
  - [ ] [nvim-surround](https://github.com/kylechui/nvim-surround)
    - [x] `ysiw)` : カーソルの箇所の単語を `()` で囲う
    - [x] `ysa)}` : カーソルの箇所の `()` に囲まれた部分を `{}` で囲う
    - [x] `ds)` : カーソルの箇所の囲っている `()` を削除
    - [x] `cs)}` : カーソルの箇所の囲っている `()` を `{}` に置き換え
    - [ ] ...
  - [x] telescope
  - [ ] nvim-dap-ui

- Others
  - [ ] which-key.nvim issue : `<c-o>zz` in insert mode
    - Workaround @ 2024/8/12 : patch
      - [x] submodules & patch
      - [ ] because of the patch, the submodule in `.config/nvim/src` is dirty... It makes developing dotfiles combersome...
        - Use clone (with `--branch <tag>`) insted of submodule. And ignore the directory.