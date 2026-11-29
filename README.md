# To-Do List

A single-page task list in plain HTML, CSS and browser JavaScript. Tasks live in `localStorage`, so the list survives a refresh and nothing leaves the browser.

Live: https://ionshieldquad.github.io/test-todo-list/

## What it does

Type a task and submit the form; it appears in the list. Each row has a checkbox that marks the task complete and back again, and a `×` button that deletes it. A counter uses Russian plurals (`1 задача`, `2 задачи`, `5 задач`) and a progress line reads `Выполнено 2 из 5`. The interface is Russian throughout, and `index.html` sets `lang="ru"`.

Input is trimmed and rejected when blank or longer than 200 characters, with a short inline message and focus returned to the field. There is no server, so nothing else validates the data.

## How it works

`app.js` holds the list as one array of `{ id, title, completed, createdAt }` and rebuilds `#task-list` from scratch on every change (`render()` starts with `list.replaceChildren()`). `createTask`, `toggleTask` and `deleteTask` are pure: they return a new array and leave the argument untouched, which is what the tests check.

Persistence is a single JSON snapshot under `todo-list:v1`. `loadTasks` validates the whole parsed value through `isTask` and `isTaskList`: a task needs a non-empty string id, a trimmed title inside the limit, a boolean `completed`, a non-negative finite `createdAt`, and ids must be unique. Any failure, unparseable JSON included, returns an empty list rather than part of one. `saveTasks` returns `{ ok: false }` when the snapshot is invalid or `setItem` throws, and the page then shows a notice that the changes will last only until it is closed.

Re-rendering destroys the focused element, so `persist()` wraps it: `captureFocus()` records the task id, which control had focus and the row index, then `restoreFocus()` puts focus back on the same control, or on the nearest row's checkbox if the row was deleted, or on the input if the list is now empty.

## Run

No build step and no dependencies. Serve the directory over HTTP, because `app.js` is an ES module:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.

Tests use Node's built-in runner, with nothing to install:

```
node --test
```

All 14 pass on Node 24. `tests/todo-storage.test.js` and `tests/todo-ui.test.js` cover trimming, the length limit, toggling, deletion and persistence against a stub storage object. `tests/smoke.test.js` asserts that `index.html` still links the stylesheet and the module. `tests/theme.test.js` checks that the colour tokens are still in `styles.css` and holds two hardcoded text pairs to 7:1 and 4.5:1 contrast.

## Notes

There is no `package.json`, so `node --test` emits a `MODULE_TYPELESS_PACKAGE_JSON` warning while inferring ES modules from syntax.

`docs/` holds the working paper trail: `architecture.md`, two ADRs, `plan.md`, `premortem.md`, module notes, a review guide and the publication handover.

Colour tokens come from a local `dark-glass` design kit that is not in this repository, copied into `styles.css` as custom properties, so the page makes no external stylesheet or font request.
