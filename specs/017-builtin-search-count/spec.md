# Feature Specification: Built-in Search Count and Neovim 0.13

**Feature Branch**: `master` (no feature branch)

**Created**: 2026-12-11

**Status**: Implemented (written after the change, for the record)

**Input**: User description: "Fix deprecation, remove custom code in `search.lua` and remove
stale comment. No need for fallback for 0.12. Update README."

This feature replaces the search position label of
[feature 002](../002-search-and-navigation/spec.md) and raises the minimum Neovim version.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Search position from the editor itself (Priority: P1)

As the editor's sole user, I want the search position shown by Neovim's own search count, so
that the configuration carries no code that repeats a built-in feature.

**Why this priority**: It is the visible change, and it removes a whole module.

**Independent Test**: In a file with three occurrences of a word, search for it, step through
the matches, then press `<Esc>`.

**Acceptance Scenarios**:

1. **Given** a file with several matches, **When** I search and press Enter, **Then** the
   command line shows `[current/total]` and nothing is added to the matched line.
2. **Given** an active search, **When** I press `n` or `N`, **Then** the count follows the
   current match.
3. **Given** highlighted matches, **When** I press `<Esc>` in Normal mode, **Then** the
   highlights are cleared.
4. **Given** I am typing a search pattern, **When** the pattern matches, **Then** the match is
   previewed before I press Enter.

---

### User Story 2 - No deprecation warnings on Neovim 0.13 (Priority: P2)

As the editor's sole user, I want the configuration to use current APIs, so that an editor
upgrade does not break the yank highlight.

**Why this priority**: The old function still works on 0.13 and is removed in 0.14.

**Independent Test**: Yank a line, then check `:messages` and `:checkhealth vim.deprecated`.

**Acceptance Scenarios**:

1. **Given** any buffer, **When** I yank text, **Then** it is briefly highlighted and no
   deprecation warning appears.
2. **Given** any buffer, **When** I delete or change text, **Then** nothing is highlighted.

### Edge Cases

- A search with more matches than the built-in count limit (`'maxsearchcount'`) shows the
  count the way Neovim formats it.
- Neovim 0.12 is no longer supported: `vim.hl.hl_op()` does not exist there.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The configuration MUST show the search position with Neovim's built-in search
  count (`'shortmess'` without `S`).
- **FR-002**: The right-aligned position label, its search-key wrappers and the module
  `config.search` MUST be removed.
- **FR-003**: `<Esc>` in Normal mode MUST still clear search highlights; the mapping lives in
  `config.keymaps`.
- **FR-004**: `'incsearch'` MUST be on, replacing feature 002's "confirm before jumping".
- **FR-005**: The yank highlight MUST use `vim.hl.hl_op()`, with no fallback for older
  versions.
- **FR-006**: The README MUST state Neovim 0.13 or newer and describe the built-in count.
- **FR-007**: Comments in the configuration MUST match the new search behaviour.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: `nvim --headless "+qa"` exits with status 0 and prints nothing.
- **SC-002**: Searching and yanking produce no error or deprecation message.
- **SC-003**: No file outside `specs/` refers to `config.search` or the position label.

## Assumptions

- Neovim 0.13 is the installed and latest stable release.
- Feature 002's documents stay as written; this specification records what replaced them.
