---

description: "Task list for the built-in search count and Neovim 0.13"
---

# Tasks: Built-in Search Count and Neovim 0.13

**Input**: Design documents from `/specs/017-builtin-search-count/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/search.md,
quickstart.md

**Tests**: Not requested; each story is verified with quickstart.md scenarios.

**Note**: Written after the change was committed, for the record. Checked tasks were verified
against the current code on Neovim 0.13.0.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to

Setup and Foundational phases are not needed: there is nothing to install or prepare.

## Phase 1: User Story 1 - Search position from the editor itself (Priority: P1) 🎯 MVP

**Goal**: Neovim's own count replaces the custom position label.

**Independent Test**: quickstart.md scenarios 1–4 and 9.

- [X] T001 [P] [US1] In lua/config/options.lua remove `shortmess:append("S")`, turn `'incsearch'` on and correct the search comment, per data-model.md
- [X] T002 [P] [US1] In lua/config/keymaps.lua add the Normal-mode `<Esc>` mapping from contracts/search.md
- [X] T003 [US1] Delete lua/config/search.lua and remove its `require` from init.lua (depends on T002)
- [X] T004 [US1] Run quickstart.md scenarios 1–4 and 9

**Checkpoint**: Searching works with the built-in count only.

---

## Phase 2: User Story 2 - No deprecation warnings on Neovim 0.13 (Priority: P2)

**Goal**: The yank highlight uses the current API.

**Independent Test**: quickstart.md scenarios 5 and 6.

- [X] T005 [US2] In lua/config/autocmds.lua call `vim.hl.hl_op()` with no fallback (research R4)
- [X] T006 [US2] Run quickstart.md scenarios 5 and 6

---

## Phase 3: Polish & Cross-Cutting Concerns

- [X] T007 [P] In README.md require Neovim 0.13 or newer and describe the built-in count in the key mapping rows
- [X] T008 Run quickstart.md scenarios 7 and 8, and check `lua_ls` diagnostics for init.lua and the edited files and `:checkhealth` for new errors

## Dependencies & Execution Order

- The two user stories are independent and can be done in either order.
- Polish comes after both.
- Parallel opportunities: T001 with T002; T007 with either story.

## Implementation Strategy

User Story 1 is the MVP. User Story 2 is a one-line follow-up.
