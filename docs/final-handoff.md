# Project Pulse: Final handoff

## Summary

Mona's team now has **Project Pulse**, a small static dashboard with no build step or dependencies. It loads `app/project-data.json` and shows one card per project with the name, owner, status badge, priority badge, recent activity (description and date) and an optional contributor-friendly summary. A summary bar above the cards counts projects by status. Cards are sorted the same way every time. The dashboard was committed in `89772e2` and follows `docs/project-pulse-plan.md`.

## Agent roles

| Agent | Role |
| --- | --- |
| Orchestrator | Coordinated the work: assigned scoped phases to each specialist, then integrated and checked the results. |
| Planner | Wrote `docs/project-pulse-plan.md`, including the shared contracts (2.1–2.4), file ownership, edge cases and the Section 8 validation steps. |
| Designer | Owned `app/styles.css` and its accessibility review (contrast, focus, reduced motion, forced colors, responsive layout). |
| Coder | Owned `app/index.html`, `app/project-data.json` and `.vscode/launch.json`, and ran the validation commands. |

## Files

| File | Owner | What it contains |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic markup that follows contract 2.3: `main.dashboard`, the header, a summary bar (5 stats), a `role="status"` message region and `ul.project-grid`. An inline script fetches the data, sorts a copy using the contract 2.4 comparator, and builds the cards with `createElement`/`textContent` (no `innerHTML`). It parses dates as UTC calendar dates, has loading/empty/error states, and includes a `<noscript>` message. |
| `app/styles.css` | Designer | Design tokens on `:root` and a system font stack. The card grid uses `repeat(auto-fill, minmax(min(100%, 18rem), 1fr))` and content is capped at 72rem. Includes status and priority badge modifiers (with `--unknown` fallbacks), a High-priority accent rail, `:focus-visible`, a `prefers-reduced-motion` block, a `forced-colors` block, and `[hidden] { display: none !important; }`. |
| `app/project-data.json` | Coder | 6 sample projects that cover all 4 statuses and all 3 priorities. Each `recentActivity` is a `{ date, description }` object. Four projects share High priority and three share High + At Risk. Two of those three share the date `2026-12-12`, so the name tie-break is visible. "Release Notes Bot" has no `summary`, which tests the optional-field path. |
| `.vscode/launch.json` | Coder | Strict JSON with one configuration, **Run Project Pulse Dashboard** (`type: node`). It runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`, uses `integratedTerminal` and `PYTHONUNBUFFERED=1`, and has a `serverReadyAction` that opens `http://localhost:%s/index.html`. |

## How to run

1. Open **Run and Debug** in VS Code.
2. Select **Run Project Pulse Dashboard** and press play (F5).
3. This serves `app/` on port 5500 and opens `index.html` (not a directory listing). In Codespaces the URL may be a forwarded `*.app.github.dev` address.
4. Stop the debug session when you're done so port 5500 is released.

Opening `index.html` directly from disk (`file://`) won't work because `fetch` needs HTTP. The page shows an error that points to the launch configuration.

## Dashboard validation

Re-run against the committed files at HEAD `89772e2` on 2026-12-17 (Python 3.12.1, Node 22.15.0).

| Check | Result | Notes |
| --- | --- | --- |
| 8.1 JSON parse | PASS | `python3 -m json.tool` succeeds for `app/project-data.json` and `.vscode/launch.json`. |
| 8.2 Data shape | PASS | 6 projects. All have the required fields and a valid `YYYY-MM-DD` date. All statuses and priorities are covered, and the tie-break groups are present. |
| 8.3 Grader keywords | PASS | All 19 phrases were found (case-insensitive) across the four files. They match the checks in `.github/workflows/3-step.yml`. |
| 8.4 Launch config | PASS | Every required key and value is present. The `pattern` matched Python's real startup line (`Serving HTTP on 0.0.0.0 port 5500 …`) and the IPv6 form, capturing `5500`. `.vscode/tasks.json` is unchanged since the initial commit. |
| 8.5 Curl smoke test | PASS | `index.html` returns the dashboard (not a directory listing). `styles.css` contains `.project-card`, and `project-data.json` parses. The test server was stopped afterwards and port 5500 was confirmed free. |
| 8.5 Expected order | PASS | The plan's helper prints: Pulse API Gateway, Contributor Onboarding Guide, Accessibility Audit, Docs Search Revamp, Design Tokens Refresh, Release Notes Bot. |
| Headless render (jsdom) | PASS | 6 cards in the expected order. Summary: Total 6, On Track 1, At Risk 3, Blocked 1, Done 1. One `h1` and six `h2`s. Dates display as e.g. `Dec 15, 2026` with matching `datetime` attributes. No `undefined` or `null` text appears. With an empty `projects` array, the grid has `hidden`, the message reads "No projects to show yet." and all counts are 0. On HTTP 404, the grid has `hidden`, the error message mentions **Run Project Pulse Dashboard**, and all counts are 0. jsdom was installed in a temporary directory outside the repo, which was deleted afterwards. |
| 8.8 Scope | PASS | Commit `89772e2` adds only the four assigned files. Before this handoff was written, the working tree was clean. |

### Still to check by hand

These checks need a real browser and have **not** been done yet:

- The F5 run from Run and Debug, confirming the browser opens `…/index.html`.
- Layout at different widths (360px, 768px, 1280px+), no horizontal scroll, and zoom to 200%.
- Forced-colors and `prefers-reduced-motion` emulation in DevTools.
- An axe or Lighthouse accessibility pass (target score ≥ 90, no critical issues).
- That the empty and error states actually hide the grid on screen. The jsdom check only confirmed the `hidden` attribute; it doesn't apply CSS.

## Decisions made

1. **`node` debugger type.** `"type": "node"` with `runtimeExecutable: python3` works because VS Code's JavaScript debugger is built in. The devcontainer installs only the Copilot and GitHub Actions extensions, not the Python extension.
2. **Status labels** are fixed as `On Track / At Risk / Blocked / Done`. They map to `status-badge--<slug>`, and any other value maps to `--unknown`.
3. **`recentActivity` is structured** as `{ "date": "YYYY-MM-DD", "description": "…" }`. Dates are parsed with `Date.UTC` and formatted with `timeZone: "UTC"`, so they don't shift by a day in other time zones. A plain-string value is still accepted as a description.
4. **The summary bar is required.** It's in the static markup with five stats (Total, On Track, At Risk, Blocked, Done). It shows 0 for empty data and in the error state, and projects with an unknown status count toward Total only.
5. **Sort order:** priority (High → Medium → Low → unknown), then status (Blocked → At Risk → On Track → Done → unknown), then newest date, then name A–Z (case-insensitive, code-unit order). It sorts a copy, so the source data is never changed.

## Review notes

Contracts 2.1–2.4, Stream B and 8.4 match the implementation. I found no blocking bugs. Minor points:

- The loading message has the `hidden` attribute in the static markup, and the script shows "Loading projects…" as soon as it runs. This is a small difference from 2.3, but it's deliberate: with JavaScript off, only the `<noscript>` message appears.
- The renderer drops project entries that aren't objects (such as `null`) before rendering and counting, so Total would leave out malformed entries. This doesn't affect the sample data.
- The plan's research note "`app/` is currently empty" is out of date now that the dashboard has been built.

## Known risks and open questions

- **Port 5500 conflicts.** If 5500 is already in use (for example, by an earlier session that wasn't stopped), the server exits and `serverReadyAction` never fires. The fix is to stop the other process or session. There is no fallback port (plan open question 1).
- **`debugpy` fallback.** If the `node` configuration fails in a learner's Codespace, switch to `"type": "debugpy"` with `"module": "http.server"` and `"args": ["5500"]`, keeping everything else the same. This needs the Python extension, which the devcontainer doesn't install. The fallback hasn't been tested.
- Designer edits to `app/index.html` stay out of scope. `app/index.html` has a single owner, the Coder (plan open question 2).

## Final handoff

The Project Pulse dashboard is built, committed and passes every automated check in plan Section 8. The remaining work is the manual browser checks listed above. Git operations (staging, committing and pushing this file) are left to the learner.
