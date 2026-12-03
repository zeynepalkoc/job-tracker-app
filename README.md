# Job Application Tracker

A React and TypeScript demo for keeping track of job applications. It brings roles, follow-ups and notes together so you can see what needs attention without switching between spreadsheets and notes.

## What you can do

- **Track applications:** record the company, role, notes and follow-up status.
- **Move between stages:** drag cards on the Kanban board as applications progress.
- **Review the pipeline:** see how applications are distributed across stages in the stats view.
- **Use commands:** try the in-app command panel for common actions.

## Screenshots

![Kanban board showing applications by stage](src/assets/dashboard.jpeg)

![Stats view showing the application pipeline](src/assets/stasview.jpeg)

## Run locally

From the repository root:

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. To start the optional local command server, run this in a second terminal from the repository root:

```sh
node server/agentServer.mjs
```

Check the project with `npm run lint` and `npm run build`.

## Stack

React, TypeScript and Vite for the interface; dnd-kit for the board; Recharts for visualizations; Express for the local command server. This repository is a portfolio demo. Use fictional data when trying it out.
