# anglartest: application guide

Review date: 1 December 2026 · repository: `terrillcallum/anglartest` · base branch: `main`.

Code snapshot: [`fa68e0466a175c005bb57fca87c5af7683324fa3`](https://github.com/terrillcallum/anglartest/commit/fa68e0466a175c005bb57fca87c5af7683324fa3). This is code-derived documentation; deployed behavior and production configuration have not been verified.

## Purpose and implementation status

Docker Compose Django REST/SQLite/MongoDB and Angular chart demonstration.

## Start with these source files

- [docker-compose.yml](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/docker-compose.yml)
- [backend/api/views.py](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/backend/api/views.py)
- [frontend/src/app/app.component.ts](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/frontend/src/app/app.component.ts)

## Local development

### `frontend`

Manifest: [frontend/package.json](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/frontend/package.json). Node requirement: `not pinned in this manifest`. Match the project toolchain before interpreting build failures.

```sh
cd "frontend"
npm ci
npm start
```

Declared scripts (inventory, not an instruction to run every script):

| Script | Definition |
| --- | --- |
| `ng` | `ng` |
| `start` | `ng serve --host 0.0.0.0` |
| `build` | `ng build` |
| `watch` | `ng build --watch --configuration development` |
| `test` | `npx ng test --watch=false --karma-config=karma.conf.js` |

Run build/lint/test only where declared. Seed, migration, deployment, cleanup and live verification scripts may change external state; inspect their target configuration before use.

- [backend/requirements.txt](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/backend/requirements.txt)

## Architecture and repository map

| Area | Evidence in this snapshot |
| --- | --- |
| First-party source/config templates | 23 source-like files; 413 available lines |
| Database change history | 3 migration files |
| Supabase handlers | 0 named function directories |
| Test inventory | 1 test/support files (not a pass count) |
| CI workflows | 0 tracked workflow files |

| Source area | Files |
| --- | ---: |
| `backend/api` | 10 |
| `frontend/src` | 6 |
| `backend/backend` | 5 |
| `backend/manage.py` | 1 |
| `frontend/karma.conf.js` | 1 |

### Routes found in source

These declarations identify navigation/API surfaces. A route declaration alone does not prove authorization, completion or a working user journey. TanStack underscore path segments may be pathless layouts rather than public URL segments.

No supported automatic route declarations were extracted. Inspect the entry points above for native commands, framework routing or embedded pages.

## Configuration and data boundaries

Only variable names are recorded; no values or credentials are copied. Client-prefixed variables are bundled into browser code. Supabase anon/publishable keys are client identifiers, while service-role and provider secrets must stay server-side.

| Variable | Source example |
| --- | --- |
| `CHROME_BIN` | [frontend/karma.conf.js](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/frontend/karma.conf.js) |
| `MONGO_URI` | [backend/backend/settings.py](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/backend/backend/settings.py) |

## Documentation review and maintenance

README gives service URLs and a startup command, but omits the unauthenticated demonstration boundary, persistent-data lifecycle, migrations and readiness checks.

Existing documentation index:

- [README.md](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/README.md)
- [frontend/README.md](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/frontend/README.md)

## Verification and operation

See [the code review](CODE_REVIEW.md) for verified defects, exact check results and limits. This snapshot contains 1 test/support paths and 0 CI workflow definitions. Their presence is not evidence of a successful run.

- [frontend/src/app/app.component.spec.ts](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/frontend/src/app/app.component.spec.ts)

For a release, verify startup, sign-in and role/tenant isolation; exercise a representative create/read/update workflow plus empty/error/retry states; verify stored data and file access with a second identity; and record the exact build and environment. For hardware, financial, email or external integration workflows, use mocks or an isolated test environment first.

## Change and deployment workflow

Work locally in Git. This review is proposed on `codex/code-and-documentation-review-2026-12-01`; it does not change the default branch. After review and merge, the connected application can pick up the approved default-branch change. Per repository-owner instructions, use Lovable only for publishing and migration/edge-function updates. No publishing, migration, edge-function deployment or production data changes were performed for this review.

When implementation changes, update this guide together with route/contract changes. Keep design proposals, automated test results and deployed verification evidence distinguishable.
