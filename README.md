# My Tasks

A task manager that runs entirely in the browser: no server, no framework and no build step.

![Board view with To do, Doing and Done columns](docs/board.png)

## Features

- **List and board views** of the same tasks (To do, Doing, Done)
- **Add, edit and delete** tasks with a description and due date
- **CSV export and import**, so your data is never locked in
- **Separate task lists per account** in the same browser

## Run it

```bash
git clone https://github.com/Soham-o/Task_Manager.git
cd Task_Manager
```

Open `index.html` in a browser. It sends you to the sign-up page the first time.

## How it works

| File | Role |
| :--- | :--- |
| `index.html` | Dashboard markup |
| `auth_page.html` | Sign-up and login |
| `script.js` | `TaskManager` class: rendering, editing, storage and CSV |
| `styles.css` | Layout and styling |

Each account's tasks are stored as JSON in `localStorage` under `tasks_<email>`. The CSV importer has its own line parser, so commas inside quoted fields are handled.

## Limitations

- **The login is a demo, not security.** Accounts and passwords are stored unencrypted in `localStorage`. Don't reuse a real password.
- Tasks live in one browser. Clearing site data deletes them, so export a CSV first.
- CSV import doesn't support line breaks or escaped quotes inside a field.
