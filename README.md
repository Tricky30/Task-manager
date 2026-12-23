# Campus Planner

Campus Planner is a single-page task manager and calendar for university students. It brings personal tasks, recurring events, and Canvas coursework into one view.

## Features

- Create timed and recurring events. Click a calendar date to see its schedule or add a task or event for that day.
- Create, edit, remove, and reorder personal tasks. Due dates are optional, and dated tasks appear on the calendar.
- Import coursework from a Canvas iCalendar (`.ics`) feed. Canvas items and personal tasks appear in separate lists.
- Switch between light and dark themes. Tasks, events, and theme preferences are saved in the current browser using `localStorage`.

## Run locally

Clone this repository and open `dist/index.html` in a browser to try the planner. The HTML file contains the interface, styles, and client-side JavaScript. Direct Canvas feed fetching requires the server endpoint in `dist/server/index.js`. You can also use the planner’s manual iCalendar paste option.

## Tech stack

HTML, CSS, vanilla JavaScript, Web Storage API, and a Cloudflare Workers-compatible JavaScript entry point.
