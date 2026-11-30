# To-Do List

A small to-do list app in plain HTML, CSS and JavaScript, built for a web technologies course in November 2025 by Vedh Chengappa and me. It has no framework, build step or backend; tasks are saved in the browser's `localStorage`.

## Features

- Add a task by typing it and pressing Enter, with a priority (high, medium, low) and a category (Work, Home, Personal)
- Mark tasks complete with a checkbox, edit them inline (text, priority, category) or delete them
- Filter by status (all, completed, uncompleted), priority or category
- Reorder tasks by drag and drop (native HTML5 drag-and-drop)
- Each task shows its creation date and time
- Tasks and their order persist across page reloads

## How it works

All state is a single `tasks` array in `app.js`. Every change (add, toggle, edit, delete, reorder) updates the array, writes it to `localStorage` under the key `todolist`, and calls `render()`, which clears the list and rebuilds it from the array with the active filters applied.

## Running it

Open `index.html` in a browser. Nothing to install.

## Project structure

```text
index.html   page layout, filter controls and new-task input
style.css    styling, including the drag state and a layout for screens under 800px
app.js       task state, localStorage persistence, rendering, filters, drag and drop, inline editing
```

## Next steps

- Let users create their own categories.
- Add due dates and sorting by priority or date.
- Sync tasks across devices with a small backend.

## Authors

Vedh Chengappa and Mayank Thakre.
