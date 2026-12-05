# Guestbook

A Tessellate Cloud starter with a `server fn` and a SQLite table: the page lists who
signed, and its form signs the book. The form posts to the `server fn`, so
it works with JavaScript off.

| What | Where |
| --- | --- |
| The page, the form and the list | `src/App.tess` |
| The `entries` table, `entries` and `sign` | `src/book.tess` |

## Configuration

| Variable | What it does |
| --- | --- |
| `GUESTBOOK_DB` | The SQLite file the book is kept in. Without it the book is kept in memory, and is empty again whenever the server restarts. |

SQLite is Node's own `node:sqlite`, so there's nothing to install.

    tessellate dev
    tessellate test
    tessellate deploy

This repository is a template: Tessellate Cloud makes a copy of it for each team that deploys the starter.
