# Contract: Search and Yank Behaviour

| Trigger | Mode | Result |
|---------|------|--------|
| `/`, `?` then `<CR>` | Normal | Jumps; command line shows `[current/total]` |
| `n` `N` `*` `#` `g*` `g#` | Normal | Neovim's own mappings; count on the command line |
| `<Esc>` | Normal | `:nohlsearch` (`desc`: "Clear search highlights") |
| Typing a search pattern | Command line | The match is previewed |
| Yank | any | Yanked text is briefly highlighted |

The module `config.search` and its `clear()` / `refresh()` API no longer exist.
