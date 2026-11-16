# VIBE — AI Life Companion

VIBE is a productivity and reflection prototype built around one simple idea: **turn a messy brain dump into one clear next step**.

The app combines task planning, focus tools, mood check-ins, and AI-assisted guidance in a mobile-first interface. It can use Gemini-powered responses when an API key is configured, and it includes fallback logic for local development without a working Gemini connection.

> **Project status:** Prototype / work in progress. The repository does not currently include a hosted demo link.

## What it includes

- **Task dashboard** — add, edit, complete, and remove tasks.
- **Brain Dump** — submit unstructured thoughts and receive a structured plan with a suggested first action and tasks.
- **“What should I do right now?”** — get one suggested next action based on pending tasks and available context.
- **Vibe check-ins** — record a mood and energy level, then request a short reflection and practical micro-actions.
- **Focus tools** — use a focus timer, log completed sessions, and track streaks.
- **Rooms** — explore community-style spaces, challenges, posts, reactions, and comments in the prototype.
- **Profile and preferences** — keep personal planning context and preferences in the app.

## Tech stack

- React 19 and TypeScript
- Vite 8
- Express 4 and tsx for the development/production server
- Google Gen AI SDK (@google/genai) for Gemini requests
- Tailwind CSS 4
- Motion and Lucide React

## Run locally

### Prerequisites

- Node.js and npm (use a current Node.js release compatible with Vite 8)
- Git

### 1. Clone the repository

    git clone https://github.com/bismafatema008-spec/vibe-.git
    cd vibe-

### 2. Install dependencies

    npm install

### 3. Configure the environment (optional)

The server reads GEMINI_API_KEY from the environment. To use Gemini-powered responses, create a local .env file from the example.

**Windows PowerShell**

    Copy-Item .env.example .env

**macOS / Linux**

    cp .env.example .env

Then replace the MY_GEMINI_API_KEY placeholder in .env with your own key from [Google AI Studio](https://aistudio.google.com/app/apikey).

- Keep the real key private. Do not commit .env or paste API keys into source files.
- If you do not want to use Gemini, leave GEMINI_API_KEY unset (remove the placeholder line from your local .env). The server has fallback response generators for the AI endpoints.
- .env files are excluded by the repository's .gitignore.

The example file also contains an APP_URL placeholder for the original hosting environment. The current server.ts does not read that variable.

### 4. Start the development server

    npm run dev

Open [http://localhost:3000](http://localhost:3000). The dev script starts the Express server and attaches Vite middleware for the frontend.

## Useful scripts

| Command | What it does |
| --- | --- |
| npm run dev | Starts the app in development mode (Express + Vite middleware). |
| npm run build | Builds the frontend into dist/. |
| npm run lint | Runs the TypeScript compiler with --noEmit to check types. |
| npm start | Starts the Express server. Set NODE_ENV=production after building to serve the production dist/ output. |

To run the production server after building:

**Windows PowerShell**

    npm run build
    $env:NODE_ENV = "production"
    npm start

**macOS / Linux**

    npm run build
    NODE_ENV=production npm start

The server uses port 3000 by default. Set the PORT environment variable to use another port.

## How the app is organised

    .
    ├── server.ts                 # Express server and Gemini API endpoints
    ├── index.html                # HTML entry point and page metadata
    ├── vite.config.ts            # Vite, React, and Tailwind configuration
    ├── src/
    │   ├── App.tsx               # Main app state and screen coordination
    │   ├── components/            # Home, tasks, rooms, profile, focus, and modals
    │   ├── data/                  # Initial/demo data
    │   ├── services/
    │   │   ├── aiService.ts       # Frontend requests and local AI fallbacks
    │   │   └── storageService.ts  # Browser localStorage persistence
    │   ├── types.ts               # Shared TypeScript types
    │   └── main.tsx               # React entry point
    └── package.json               # Dependencies and scripts

### AI request flow

The frontend calls three Express endpoints:

| Endpoint | Purpose |
| --- | --- |
| POST /api/gemini/brain-dump | Turns a free-form brain dump into a structured plan. |
| POST /api/gemini/what-rn | Recommends one next action from the pending tasks. |
| POST /api/gemini/vibe-reflect | Generates a short reflection and practical actions. |

When a valid Gemini connection is available, the server sends requests through the Google Gen AI SDK. If the key is missing or a request fails, the server uses fallback generators; the frontend also has local fallback logic if it cannot reach the server.

## Data and prototype limitations

- Tasks, profile context, rooms, streaks, and focus sessions are stored in the browser with localStorage; there is no database or account-based cloud sync in the current code.
- Room posts, reactions, comments, and challenge interactions are local prototype interactions. They are not synchronised between different users or devices.
- The repository includes starter/demo content in src/data/initialData.ts. Treat sample tasks, activity, and community counts as illustrative UI data, not live user activity.
- AI-generated plans and reflections are suggestions, not verified facts. Review them before acting.

## Next improvements

- Add genuine screenshots or a short demo once the app is run and the visuals are captured.
- Add automated tests for task flows, storage, and API fallback behaviour.
- Decide on a deployment target and document a verified live demo when one exists.
- If the project grows beyond a local prototype, add authentication and a shared database before presenting rooms as a real multi-user feature.

## Repository

[View the source code on GitHub](https://github.com/bismafatema008-spec/vibe-)
