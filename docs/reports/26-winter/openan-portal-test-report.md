# OpenAN Portal Test Report

> Version: v1.0 | Date: 2026-12-17 | Prepared by: Integration Testing WG | Review status: Pending review
> Related test plan: [openan-portal-test-plan.md](../../plans/26-winter/openan-portal-test-plan.md)
> Version milestone: `26-winter`

---

## 1. Test Overview

### 1.1 Test Objects and Versions

| Component | Repository | Version under test | Notes |
|------|------|---------------------------|------|
| OpenAN Portal | `openan-portal` | `1.2.0`, main `e614d4a` (PR #121 merged) | Release static build served at `http://127.0.0.1:9003` from `/var/www/portal` |
| Orchestration Center | `orchestration-center` | WSL build `5d4778e` | `/rest/v1/orchestrate/*`, auth and workflow APIs |
| Registry Center | `registry-center` | WSL build `2e20b2b` | AgentCard and health read paths |
| Workflow Engine SDK Python | `workflow-engine-sdk-python` | `workflow-exec-engine` 1.0.0 | Required by the live replay case |
| Browser | Playwright Chromium | Windows Python 3.12.10 | Direct runs from the test controller |

The earlier partial run on an older build had six failures in the Execution Center plugin and observation-task cases. The release build from #121 is served in this run and those cases pass: 42/42 cases are green, with the Nginx proxy case executed in a separate test-owned HTTP environment.

### 1.2 Test Scope

The full openan-portal FIT set in `docs/plans/26-winter/testcases-openan-portal.csv`: 42 cases / 43 test invocations across `portal-shell` (10), `subapp-mount` (13), `plugin-registry` (15), `execution-replay` (2) and `execution-statistics` (2).

### 1.3 Test Environment

| Item | Value |
|------|------|
| Portal | `http://127.0.0.1:9003`, `/var/www/portal` release build from `openan-portal` main `e614d4a` |
| Orchestration / Registry | WSL HTTPS `:5001` / `:5000`; center test account with admin role; registry token |
| Python controller | Windows Python 3.12.10; Playwright Chromium; `workflow-engine` imported from the 1.0.0 source tree (`PYTHONPATH`) |
| Portal source for manifest checks | `openan-portal` main `e614d4a` |
| Portal distribution for proxy case | copy of `/var/www/portal`; Windows Nginx 1.28.3; test-owned HTTP registry and center proxies |
| Test date | 2026-12-17 |

### 1.4 Execution

Main Playwright run (42 passed, 1 skipped):

```bash
python -m pytest e2e/openan-portal -q --tb=short
```

The skip is `FIT-openan-portal-subapp-mount-013`: it starts its own Nginx listener and asserts that its upstreams are plain HTTP loopback services, while the WSL services are HTTPS. It was executed separately with the test-owned HTTP proxies and Windows Nginx:

```text
1 passed in 4.71s
```

The live replay case requires `workflow-exec-engine` 1.0.0; with the controller's pre-existing 0.1.2 install the same case produced the known duplicate-summary assertion. With the 1.0.0 source tree the full suite passed. No product code was changed.

---

## 2. Case Execution Results

### 2.1 Overall Data

| Metric | Value |
|------|------|
| Planned FIT cases | 42 |
| Executed test invocations | 43 (one case has two test invocations) |
| Passed test invocations | 43 |
| Failed | 0 |
| Skipped after the dedicated proxy run | 0 |
| Pass rate | 100% |

### 2.2 File-Level Results

| File | Result |
|------|------|
| `test_portal_shell.py` | 10 passed |
| `test_portal_subapps.py` | 12 passed |
| `test_portal_plugins.py` | 16 passed |
| `test_portal_execution_replay.py` | 1 passed |
| `test_portal_execution_statistics.py` | 2 passed |
| `test_portal_live_sdk_replay.py` | 1 passed (with workflow-engine 1.0.0) |
| `test_portal_proxy.py` | 1 passed (dedicated HTTP/Nginx run) |

### 2.3 Failed Case List

None.

---

## 3. Defect Statistics

No open portal defect remains from this FIT run. The six failures recorded in the earlier partial run were tied to the previous build/environment; they pass on the #121 release build. The live replay duplicate-summary failure was caused by the controller importing workflow-engine 0.1.2; the case passes with the 1.0.0 SDK.

---

## 4. Coverage and Traceability

- Test plan: `docs/plans/26-winter/openan-portal-test-plan.md`
- Case table: `docs/plans/26-winter/testcases-openan-portal.csv` (42 cases)
- Test code: `e2e/openan-portal/`
- Portal release PR: `openan-portal#121` (main `e614d4a`)

---

## 5. Conclusions and Recommendations

- The portal FIT suite executed on the release build: 42/42 cases passed, 43/43 test invocations passed, 0 failures and 0 skips after the dedicated proxy run.
- FIT exit criteria are met on the tested build: pass rate ≥ 95%, P0/P1 100%, no open portal defect.
- Remaining release-process items: Integration Testing WG review/TRR sign-off. The test-owned HTTP/Nginx proxy setup and the workflow-engine 1.0.0 source-tree import are environment prerequisites for reproducing the two cases noted above.
