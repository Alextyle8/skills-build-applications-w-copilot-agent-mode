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

- Presentation tier decision: Keep route components focused on rendering and user interaction. Use the shared API client for relative `/api` requests, and expose accessible loading, empty, success, and error states without duplicating business logic in the browser.
- Logic tier decision: Keep HTTP handling in Express routes and validation/business rules in explicit service functions. Return deliberate 4xx responses for invalid or missing resources, and pass unexpected errors to the existing error handler rather than hiding them.
- Data tier decision: Express required fields and constraints in Mongoose schemas. Seed stable demo records with upserts so rerunning the seed is idempotent and preserves unrelated user data.
- Activity tracking approach: Validate request fields, ObjectId syntax, and existence of both referenced user and team before creating an activity. Persist the references, type, and minutes; compute points and `occurredAt` in the service, and reject invalid input with 4xx responses.
- Team management approach: Require a non-empty name, preserve the submitted name and mascot, and default members to an empty array. Validate member references when supplied; do not clear unrelated teams or users.
- Leaderboard approach: Aggregate activity points by team, include each team's name and total, sort highest total first, and assign ranks starting at 1.
- Workout suggestions approach: Find the requested user by email, then use their fitness goal and recent activity to rank matching workouts. Include a human-readable reason for the leading suggestion and return a deliberate 4xx response when no user matches.

## Test plan

- Data-tier: `npm run test:data --prefix octofit-tracker/backend` — currently fails 4 of 5 tests: required Mongoose validation is missing for users, teams, activities, and workouts. The seed/idempotency test passes.
- API: `npm run test:api --prefix octofit-tracker/backend` — currently fails all 4 tests: activity and team creation return `501`, the leaderboard is empty, and workout suggestions do not match the user's goal or activity. These indicate incomplete service behavior, not a build failure.
- Frontend: `npm test --prefix octofit-tracker/frontend` — currently fails all 15 tests: route data is not rendered as expected, the workout request contract is unmet, and loading, empty, and error states are absent or inaccessible.
- Backend build: `npm run build --prefix octofit-tracker/backend` — passes; TypeScript compiles, but this does not verify runtime behavior or API contracts.
- Frontend build: `npm run build --prefix octofit-tracker/frontend` — passes; TypeScript and Vite production build succeed, but this does not verify component behavior.
- Run the data suite first, then the API suite and frontend suite after their dependencies are implemented; run both builds as final compile/bundle checks. A passing build does not substitute for the contract tests.
