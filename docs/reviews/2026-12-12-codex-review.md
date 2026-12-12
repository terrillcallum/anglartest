# Django and Angular example review · 12 December 2026

Reviewed `main` at `fa68e0466a175c005bb57fca87c5af7683324fa3` (PR #1). The README describes a local Compose demo with two item lists and a SQLite quantity chart.

## Verified findings

1. **Mongo items can render as blank rows.** In `backend/api/views.py`, `mongo_items` passes a missing name as an empty string and preserves whitespace. The template displays only that name. An isolated check of the function body with a mock collection confirmed both inserts and a valid “Pears” control. Use a DRF serializer with a required, trimmed, nonblank name before inserting. Test missing and whitespace names for HTTP 400 with zero inserts. A padded valid name should insert once, trimmed, and preserve the list response.
2. **An unavailable list looks empty.** Both requests in `frontend/src/app/app.component.ts` have success handlers only. The template renders initially empty arrays without status text. Track loading, failure and empty results independently for each source. With Angular’s HTTP test controller, flush one request with 503 and the other with data, then reverse them. Only the failed panel should show an error. A successful empty array should show an empty message.
3. **Docker ignores the frontend lockfile at install time.** `frontend/Dockerfile` copies only package.json before running npm install. Clean builds can resolve different versions. Copy both manifests first and run npm ci. Verify a clean build, then confirm that changing only the lockfile invalidates the dependency layer.

## Useful additions

- Display each SQLite quantity beside its name so the chart has a text equivalent. Check that Apples shows 5, Bananas 3 and Cherries 8 with the canvas hidden.
- Add retry to a failed panel. Verify one request to that source, no change to the healthy panel and no duplicate chart after recovery.

## Hypothesis and verification limits

Compose starts the backend before the frontend but does not wait for migrations to finish. A first load during startup might miss the seed data. Check this with delayed migrations in an isolated demo before adding readiness checks.

Read both READMEs, the three-commit history, API and UI code, tests and container definitions. Django tests cover seeds and SQLite quantities. The Angular spec only constructs the component. The mock check bypassed DRF and MongoDB. The lockfile root dependency declarations matched package.json. No full Django, Karma or Compose run was performed. No live services were contacted for testing.
