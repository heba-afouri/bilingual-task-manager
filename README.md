# Bilingual Task Manager

[Open the demo](https://heba-afouri.github.io/bilingual-task-manager/) · [Browse the React components](New%20folder/src/) · [Deployment workflow](.github/workflows/pages.yml)

Manage one task list in Arabic or English. Switching languages changes the controls while preserving the text you entered.

## Try it in a minute

1. Add a task, edit its title and mark it complete.
2. Switch between pending and completed tasks to check the filters.
3. Change the language and reload. The tasks and language selection should survive the refresh.

## How state works

React Context shares task state across the interface. Material UI supplies the controls. Browser localStorage keeps the list and language preference on this device. Clearing site data removes the saved state, and there is no cross-device sync.

## Run locally

The Vite project lives one directory below the repository root. Use Node.js 22 and npm.

~~~sh
cd "New folder"
npm ci
npm run dev
~~~
