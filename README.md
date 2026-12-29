# Smart Task Manager

A simple task-list web app built with HTML, CSS, and JavaScript.

## Features
- Add a task using the input box and Add Task button.
- Empty or whitespace-only tasks are not added.
- Delete any task using its Delete button.
- Save tasks in browser Local Storage.
- Restore saved tasks when the page is refreshed.

## Files
- `index.html` — page structure
- `style.css` — page design and responsive layout
- `script.js` — add, delete, save, and load task functions

## How to Run
1. Download the project files.
2. Open `index.html` in a web browser.
3. Enter a task and click **Add task**.
4. Click **Delete** beside a task to remove it.

## Test Note
- Added a normal task and confirmed it appeared in the list.
- Tried to add an empty task and confirmed it was not added.
- Deleted a task and confirmed it was removed.
- Added a task, refreshed the page, and confirmed the saved task returned.

## What I Changed
I connected the task form to JavaScript so users can add nonblank tasks. I added a Delete button for every task and saved the task list in Local Storage whenever the list changes.

## What I Learned
I learned how JavaScript handles form events and updates a task list, and how browser Local Storage can keep data after a page refresh.

## Note
This version uses browser Local Storage. If the internship starter pack provides a specific save/load helper, connect this project to that supplied helper before submitting the final milestone.
