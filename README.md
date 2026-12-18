# Corkboard Frontend

Corkboard is a local task marketplace. People who need help with an everyday job can post a listing, and people nearby can browse tasks and make an offer. The idea came from the physical bulletin boards people use to find help in their community.

We built Corkboard as a team project for Web Development II. This repository contains the React and TypeScript client. It includes account registration and sign-in, task browsing and editing, and screens where users can make and manage offers.

## Run locally

1. Install Node.js 22.12 or later.
2. Start the [Corkboard backend](https://github.com/LucaMaiolo/Corkboard-Backend) on `http://localhost:1339`. If you have both portfolio copies, you can follow the setup in the backend copy’s README.
3. From the frontend folder, run:

   ```sh
   npm install
   npm run dev -- --port 5173 --strictPort
   ```

4. Open `http://localhost:5173`. Use this address so the backend allows requests from the browser.

## Code guide

| File or folder | Purpose |
| --- | --- |
| `src/main.tsx` | Mounts the React application. |
| `src/App.tsx` | Defines the routes for browsing tasks, signing in, and managing offers. |
| `src/pages/` | Contains the screens for each route, including task details and My Offers. |
| `src/components/` | Contains forms, cards, and other UI pieces. Components such as `allTasks.tsx` and `addTaskForm.tsx` call the backend API. |

The client calls the Express API on port 1339. Requests that need to identify a signed-in user include the session cookie.

Run `npm run build` to type-check and build the client. Run `npm run lint` to check the frontend code.

## Contributors

- Luca Maiolo worked on the frontend design and user system.
- Aadi Padhiar coordinated the team and built the task system.
- James Haring set up the backend and built the offers system.
