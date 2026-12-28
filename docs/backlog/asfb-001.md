---
status: Open
priority: High
blocked_by: [XAS-114, XAS-115, XAS-116]
component: "the whole repository: server, web page, gate, CI"
---

# [ASFB-001] The board shows the open items of all repositories in the browser

## Summary

As the author of many repositories, I want to see the open items of all their backlogs on one
board in the browser, so that I can go through them, filter them and decide what to refine next.

## Description

Each repository keeps its backlog as Markdown files in `docs/backlog/`. A registry file lists the
repositories, a board file holds the order of the cards. Today the only views are a Markdown table
and the output of a skill. With about 200 open items in nine repositories, neither lets you filter,
search or open an item.

This item is the first of several steps and only reads. Later steps bring the state Ready and a new
board file, changes from the board, items from Jira, and an agent that works through the ranked
cards.

**What the page shows**:

| Column | Items | Order |
|---|---|---|
| Open | status Open and no card in the board file's ranked column | priority, then ID |
| Next | status Open with a card in the board file's ranked column | the board file |
| In Progress | status In Progress | ID |

- The item decides the column. A ranked card whose item is In Progress shows under In Progress.
- A card shows ID, title, repository, priority, its epic and, where the board file has one, the
  reason. An epic itself is no card.
- A click opens the whole item, rendered, with a link to it on its forge.

**How it is built**:

- The server is Python with FastAPI, the page React with TypeScript and Vite. The server serves
  the built page, so one command starts everything.
- Items come through one interface with an adapter per source. The first and only adapter here
  reads the backlog in a repository; one for Jira projects follows later.
- The server reads the default branch of each remote in clones of its own and fetches about once a
  minute. The page follows without a reload.

## Scope decisions

Decided by the author on 2026-12-23, unless marked:

- React, TypeScript and Vite with FastAPI, over server-rendered HTML with a little JavaScript,
  which needs no build but makes drag and drop and filters harder.
- Built here rather than adopting [Backlog.md](https://github.com/MrLesk/Backlog.md): no order
  across repositories was found in it, and every existing item would have to change its format and
  file name. Its web page is the model for the handling.
- No login. The address to listen on is a setting; the default is this machine only *(agent)*.
- Started when needed, no permanent service.
- The page has two views of the same items, picked from three mockups with real data. Search,
  filters and the opened item stay when switching between them *(agent)*:
  - *List*, for reading and judging item by item: filters with counts on the left; in the middle
    one line per item, with Open, Next and In Progress as tabs and Open grouped by priority,
    repository or epic; on the right the whole item. It can be used with the keyboard alone.
  - *Map*, for the overview: Open as a grid of repositories by priority, long cells shortened. A
    click on a repository shows its items by epic. Next and In Progress stand beside the grid.
- Dropped: three columns of cards. With about 100 items of one priority, Open is a long scroll
  *(reason: agent)*.
- A counter of the items already judged comes with the step that changes priorities, not here
  *(agent)*.
- The server uses `backlog.py` and `board.py` as a Python package, taken from
  `xxthunder-agentic-skills` at a fixed commit, and imports their functions
  ([XAS-114](https://github.com/xxthunder/xxthunder-agentic-skills/blob/develop/docs/backlog/xas-114.md)).
  No path into the installed plugin, no JSON output *(2026-12-24)*.
- An item with the status Ready, which
  [XAS-113a](https://github.com/xxthunder/xxthunder-agentic-skills/blob/develop/docs/backlog/xas-113a.md)
  adds to the backlog format, shows where it would show as Open, until Ready gets a column of its
  own *(2026-12-28)*.
- Not in this item: any change to an item or the board file, a column for Ready, Jira, repositories
  without a backlog, forge issues.

## Acceptance criteria

- [ ] One command starts the board; the README names it and every setting
- [ ] The page shows the items of every repository in the registry that has a backlog, in the
      columns Open, Next and In Progress as described above
- [ ] The page filters by repository, priority and epic, and searches ID and title
- [ ] A click on a card shows the whole item and a link to it on its forge
- [ ] A change pushed to a repository shows on the open page within two minutes, without a reload
- [ ] A repository that cannot be read is named on the page with the reason; the others still show
- [ ] The user's checkouts are unchanged: working tree, index and `HEAD`
- [ ] `scripts/gate` runs all tests and linters of server and page, and CI runs it on every pull
      request
