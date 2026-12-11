# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Implement React 19 pages in `octofit-tracker/frontend/src` behind one shared API client. Use relative `/api` URLs, accessible loading statuses, empty states, and error alerts for every capability. Keep rendering separate from fetching and route registration.
- Logic tier decision: Implement focused Express routes and services in `octofit-tracker/backend/src` for `/api/activities`, `/api/teams`, `/api/leaderboard`, and `/api/workouts/suggestions/:userEmail`. Validate request IDs and return deliberate 4xx responses for invalid or missing references; do not expose authentication.
- Data tier decision: Define required Mongoose schemas in `octofit-tracker/backend/src/models`, then keep representative seed fixtures in `octofit-tracker/backend/src/scripts/seed.ts`. Preserve unrelated records and existing user/team links while making the seed idempotent.
- Activity tracking approach: Validate `userId` and `teamId` as ObjectIds, verify that both referenced records exist, and create an activity with submitted type/minutes plus computed positive points and `occurredAt`. Return `400` for malformed or incomplete input and a `4xx` for missing references.
- Team management approach: Require `name` and `mascot`, default `members` to an empty array, and accept submitted member ObjectIds. Return `400` when `name` is missing and serialize member IDs consistently.
- Leaderboard approach: Aggregate activity `points` by team, sort descending, and add a 1-based rank to each `{ teamName, totalPoints, rank }` entry.
- Workout suggestions approach: Look up the seeded user by email, infer a recommendation from the user's fitness goal or recent activity pattern, and include a readable `reason` that explains the match. Return a deliberate `4xx` for an unknown email.

## Test plan

Implement and verify in the smallest dependency-safe order: data contract, API contract, then presentation contract. The data tier must pass before API behavior is considered complete, and the API contract must pass before frontend integration work is finalized.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Validates required Mongoose fields and idempotent seed behavior.
  - Current result: 4 failed and 1 passed. Failures identify missing required User, Team, Activity, and Workout fields; the seed/idempotency test currently passes.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Validates activities, teams, leaderboard aggregation/ranking, and workout matching.
  - Current result: 4 failed. Activity/team operations return `501`, leaderboard is empty, and workout suggestions are missing `reason`.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Validates route rendering plus loading, empty, and accessible API failure states.
  - Current result: 15 failed. The presentation tier is not yet meeting the route or state contracts.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Run after API and data contracts pass to catch Express, Mongoose, and TypeScript errors.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Run after frontend contract tests pass to verify the React/TypeScript/Vite build.
