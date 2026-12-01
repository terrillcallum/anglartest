# anglartest: code review

Date: 1 December 2026 · repository: `terrillcallum/anglartest` · base: `main` · snapshot: [`fa68e0466a175c005bb57fca87c5af7683324fa3`](https://github.com/terrillcallum/anglartest/commit/fa68e0466a175c005bb57fca87c5af7683324fa3).

## Code review scope

Repository-wide source/configuration/documentation inventory, syntax checks described below, and manual static examination of the entry points and risk areas cited in this report. The snapshot has 44 tracked files and 23 first-party source-like files. This is a broad static review, not a claim that every execution path has been exhaustively audited.

Manually examined anchors:

- [docker-compose.yml](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/docker-compose.yml)
- [backend/api/views.py](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/backend/api/views.py)
- [frontend/src/app/app.component.ts](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/frontend/src/app/app.component.ts)

## Findings

Priorities: **P1** high impact or release-blocking under the stated trigger; **P2** actionable correctness/reliability/security gap; **P3** lower-impact improvement. Findings below are confirmed from source unless stated otherwise. Production exploitability and deployment state are not asserted.

### 1. [P1] Compose publishes an unauthenticated MongoDB port

**Evidence:** [docker-compose.yml:17](https://github.com/terrillcallum/anglartest/blob/fa68e0466a175c005bb57fca87c5af7683324fa3/docker-compose.yml#L17).

Mongo has no authentication configuration and maps 27017:27017 on all host interfaces. Running the documented Compose command can expose database reads/writes to machines that can reach the host.

**Recommended change:** Remove the host port for application-only access or bind it to localhost for development, enable authentication when shared and document the local-only boundary.

**Regression check:** Inspect rendered Compose configuration and verify Mongo is unreachable from another host while backend service access still works.

## Documentation review

README gives service URLs and a startup command, but omits the unauthenticated demonstration boundary, persistent-data lifecycle, migrations and readiness checks.

The accompanying [application guide](APPLICATION_GUIDE.md) adds snapshot identity, entry points, source/route inventory, declared commands, configuration names, database/function inventory where present, existing-document links and the owner-approved development workflow. Existing documents are retained so the review does not erase requirements or historical evidence.

## Checks performed

- Tracked-file and manifest inventory: completed against `fa68e0466a175c005bb57fca87c5af7683324fa3`.
- Python AST parsing: 13 available first-party Python files checked without importing or executing them.
- Strict JSON parsing: 3 available JSON files checked (files over 3 MB, binaries and absent sparse assets excluded).
- Source inspection: findings traced to the cited implementation; no live exploit requests or real credentials were used.

VS Code configuration files accept JSON with comments and were excluded from strict JSON validation; their comments are not syntax defects.

Application dependencies were not installed and a full build/lint/test suite was not run for this repository. Declared test commands are inventoried in the guide; they are not reported as passing.

## Coverage limits and follow-up

- Review inputs are the Git snapshot and tracked documentation, not deployed databases, secret stores or current infrastructure.
- Large media/model binaries, generated build outputs and vendored dependency implementations were not reviewed. Dependency vulnerability advisories and license compliance were not audited.
- Database migrations were inspected as source inventory, not applied or replayed; effective policies, grants, triggers and cross-tenant behavior need isolated database tests.
- Browser/native-device UX, accessibility, performance and complete end-to-end workflows were not exercised unless an explicit check above says otherwise.
- Prioritize the findings above, add their regression checks and then run the project build/lint/test suite on the documented supported runtime. Retest external workflows using fixtures or approved test services.

## Branch contents

Documentation only: `docs/review-2026-12-01/APPLICATION_GUIDE.md` and `docs/review-2026-12-01/CODE_REVIEW.md`. No runtime fixes are included. This lets the review findings and proposed documentation be assessed independently before implementation changes.
