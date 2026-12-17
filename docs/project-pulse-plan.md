# Project Pulse Dashboard: Implementation Plan

## 1. Summary

**Goal:** Build a small static **Project Pulse** dashboard for Mona's team. It should help contributors quickly see which projects are active, who owns each one, its status, recent activity, its priority or risk level, and a short contributor-friendly summary. The layout should be polished, with project cards, status badges, and readable spacing.

**Deliverables (four files, each with one owner):**

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | **Coder** | Page markup, accessible structure, and an inline script that loads `project-data.json` and renders one `.project-card` per project |
| `app/styles.css` | **Designer** | All visual design: layout, cards, badges, typography, responsiveness, focus and motion handling |
| `app/project-data.json` | **Coder** | Sample data with a top-level `projects` array |
| `.vscode/launch.json` | **Coder** | Strict-JSON VS Code launch configuration **Run Project Pulse Dashboard**. It serves `app/` and opens `index.html` |

**Out of scope (do not modify):** `.vscode/tasks.json`, `.devcontainer/**`, `.github/**`, `scripts/**`, `README.md`, `docs/agent-team.md`.

**What the research found:**

- `app/` is currently empty. `.vscode/` already contains `tasks.json`, which must not change.
- The Step 3 grading workflow (`.github/workflows/3-step.yml`) checks for literal text in the files and also checks that the JSON parses. The plan's contracts are written so the files meet every check by design:
  - `app/index.html` must contain `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity` and `priority`.
  - `app/styles.css` must contain `.dashboard`, `.project-card`, `border-radius` and `box-shadow`.
  - `app/project-data.json` must contain `projects`, `name`, `owner`, `status`, `recentActivity` and `priority`, and must parse with `python3 -m json.tool`.
  - `.vscode/launch.json` must contain `Run Project Pulse Dashboard` and `index.html`, and must parse with `python3 -m json.tool`.
- The Step 3 prompt specifies the server command `python3 -m http.server 5500` and a `serverReadyAction` that opens `http://localhost:%s/index.html`.
- The Designer agent has no `execute` tool, and the Orchestrator has only `read`, `agent` and `memory`. Any validation that runs a command must therefore be assigned to the **Coder**.

---

## 2. Shared contracts (freeze these before Phase 2)

These contracts are what make parallel work safe. The Designer styles against the class contract without seeing `index.html`. The Coder renders against the same class contract and the data contract without seeing `styles.css`. **No one may rename a contract item during Phase 2.** If a change is needed, it goes through the Orchestrator and both owners are told.

### 2.1 Data contract: `app/project-data.json`

```json
{
  "projects": [
    {
      "name": "string, required",
      "owner": "string, required",
      "status": "On Track | At Risk | Blocked | Done (required)",
      "recentActivity": {
        "date": "YYYY-MM-DD (ISO 8601 calendar date, required)",
        "description": "string, required (short sentence)"
      },
      "priority": "High | Medium | Low (required)",
      "summary": "string, optional (contributor-friendly one-liner)"
    }
  ]
}
```

- `projects` is a top-level array.
- Field names are exactly `name`, `owner`, `status`, `recentActivity` and `priority`. They are camelCase and case-sensitive. The key stays `recentActivity` because the grader checks for that keyword.
- `recentActivity` is an **object** with two required keys:
  - `date`: an ISO 8601 calendar date in exactly `YYYY-MM-DD` form, e.g. `"2026-12-10"`. No time and no time zone.
  - `description`: a non-empty, short sentence describing the latest activity.
  - Legacy tolerance: the renderer treats a plain-string `recentActivity` as the description with no date. The sample data must still use the object form.
- `status` values are decided: `On Track`, `At Risk`, `Blocked`, `Done` (see Section 9).
- `summary` is optional. It covers the brief's request for a contributor-friendly summary.
- Include **5–6 projects**. Together they must cover every `status` value and every `priority` value, so every badge style is visible.
- The sample data must exercise the sort tie-breakers in contract 2.4:
  - At least two projects share the same `priority`.
  - At least two projects share both the same `priority` **and** the same `status`, with different `recentActivity.date` values, so the date tie-break is visible.
  - Recommended: a third project with that same `priority` and `status` shares a `date` with one of them, so the name tie-break is visible too.
- The file must be strict JSON: no comments, no trailing commas, UTF-8, double quotes only.

### 2.2 Status and priority to CSS modifier mapping

The status labels `On Track / At Risk / Blocked / Done` are decided and will not change. The renderer turns each value into a "slug": lowercase, with spaces replaced by hyphens. Any value not in the list maps to `unknown`.

| Data value | Status modifier class | | Data value | Priority modifier class |
| --- | --- | --- | --- | --- |
| `On Track` | `status-badge--on-track` | | `High` | `priority-badge--high` |
| `At Risk` | `status-badge--at-risk` | | `Medium` | `priority-badge--medium` |
| `Blocked` | `status-badge--blocked` | | `Low` | `priority-badge--low` |
| `Done` | `status-badge--done` | | *(other or missing)* | `priority-badge--unknown` |
| *(other or missing)* | `status-badge--unknown` | | | |

### 2.3 Markup and class contract (the Coder emits it, the Designer styles it)

```
body
└── main.dashboard                      (landmark; contains everything below)
    ├── header.dashboard-header
    │   ├── h1.dashboard-title          text: "Project Pulse"
    │   └── p.dashboard-subtitle
    ├── section.dashboard-summary       (required) aria-label="Project status summary"
    │   └── div.summary-stat  (× 5)     data-stat="total | on-track | at-risk | blocked | done"
    │       ├── span.summary-stat__value   count, e.g. "2" (shows "0" when there is no data)
    │       └── span.summary-stat__label   "Total" | "On Track" | "At Risk" | "Blocked" | "Done"
    ├── p.dashboard-message             role="status", aria-live="polite"
    │     modifiers: .dashboard-message--loading | --error | --empty
    │     hidden via the `hidden` attribute once cards render
    └── ul.project-grid                 role="list", aria-label="Projects"
        └── li.project-card  (× n)      data-status="<slug>" data-priority="<slug>"
            ├── div.project-card__header
            │   ├── h2.project-name
            │   └── div.project-card__badges
            │       ├── span.status-badge.status-badge--<slug>      visible text e.g. "Status: At Risk"
            │       └── span.priority-badge.priority-badge--<slug>  visible text e.g. "Priority: High"
            ├── p.project-owner         "Owner: <owner>"
            ├── p.project-summary       (only rendered if summary exists)
            └── div.project-activity
                ├── span.project-activity__label   "Recent activity"
                ├── p.project-activity__text       recentActivity.description (or "Not provided")
                └── time.project-activity__date    datetime="YYYY-MM-DD", text e.g. "Dec 10, 2026"
                      if the date is missing or invalid: span.project-activity__date.project-activity__date--missing
                      with text "Date not provided" (no datetime attribute)
```

- `<title>` is exactly `Project Pulse`, and the `<h1>` text is `Project Pulse`.
- `<link rel="stylesheet" href="styles.css">` uses a relative path.
- Data is loaded with `fetch("project-data.json")`, also a relative path.
- Badges must carry **visible text**, so meaning never depends on color alone.
- `section.dashboard-summary` is **required** and is part of the static markup, so it is always present. It holds exactly five `.summary-stat` items in this order: Total, On Track, At Risk, Blocked, Done. Each value starts at `0` and is updated after the data loads. It stays at `0` for empty data and in the error state. Projects with an unknown status count toward Total only.
- The human-readable activity date uses a fixed format, `Intl.DateTimeFormat("en-US", { year: "numeric", month: "short", day: "numeric", timeZone: "UTC" })`, e.g. `Dec 10, 2026`. This keeps output deterministic.
- The `.project-activity__date` class is always on the date element, whether it is a `<time>` or the `--missing` `<span>`. The Designer styles the class, not the element.

### 2.4 Card sort order (the Coder implements it, the sample data exercises it)

The renderer sorts a **copy** of `projects` (e.g. `[...projects].sort(compareProjects)`). It never mutates the parsed source data. The comparator applies these keys in order; the first key that differs decides:

1. **Priority:** `High` → `Medium` → `Low` → unknown or missing.
2. **Status:** `Blocked` → `At Risk` → `On Track` → `Done` → unknown or missing.
3. **`recentActivity.date`:** newest first. Missing or invalid dates go last.
4. **`name`:** A–Z, case-insensitive. Compare `name.toLowerCase()` values with plain `<` / `>` (code-unit order, not locale-dependent), so the result is the same in every browser. Missing names go last.

- Priority and status are compared by their slugs from contract 2.2, so `"at risk"` and `"At Risk"` sort the same.
- Dates are compared as calendar dates (see "Date parsing" below), never as local-time `Date` objects.
- `Array.prototype.sort` is stable, so projects that tie on every key keep their file order.

**Date parsing (applies to rendering and sorting):** a date is valid only if it matches `^\d{4}-\d{2}-\d{2}$` and is a real calendar date (e.g. `2026-02-30` is invalid). Parse the year, month and day as numbers and build the value with `Date.UTC(year, month - 1, day)`, then check that the UTC year, month and day round-trip. **Do not** use `new Date("YYYY-MM-DD")` combined with local-time formatting, because the date would shift by a day in time zones west of UTC.

---

## 3. Ordered implementation steps (phases)

### Phase 0: Approve the plan and freeze contracts (Orchestrator, sequential)

- The Orchestrator confirms Section 2 is final and sends it to both specialists word for word.
- **Files:** none. This plan is the only artifact.
- **Why it runs first:** both Phase 2 streams depend on the contracts.

### Phase 1: none

Everything that would normally go here is already covered by the frozen contracts. The plan moves straight to Phase 2.

### Phase 2: Parallel build (three streams that do not overlap)

#### Stream A: Designer → `app/styles.css` (only this file)

Responsibilities:

1. Create a polished dashboard frontend, not a plain page. The first view should clearly read as "Project Pulse".
2. Must-have selectors and properties:
   - `.dashboard`
   - `.project-card` with `border-radius` and `box-shadow`
   - `.project-grid` using CSS Grid, e.g. `repeat(auto-fill, minmax(18rem, 1fr))` with a consistent `gap`
3. Style every contract class from Section 2.3, including all `--<slug>` badge modifiers, the `--unknown` fallbacks and the three `.dashboard-message--*` states.
   - **Summary bar (required):** style `section.dashboard-summary` and its five `.summary-stat` items (`.summary-stat__value` and `.summary-stat__label`) as a compact, readable row that wraps on narrow screens. Per-status items can be accented via `[data-stat="…"]`, but the label text must carry the meaning.
   - **Activity date:** style `.project-activity__date` (a `<time>`, or a `<span>` with `.project-activity__date--missing` when the date is unavailable). Make the missing variant visibly secondary, e.g. muted or italic, while keeping 4.5:1 contrast.
4. Define design tokens as CSS custom properties on `:root`: colors, spacing scale, radius, shadow and font stack. Use the system font stack, because there are no external font or network dependencies.
5. Accessibility:
   - Text and badges meet a contrast ratio of at least 4.5:1 against their background.
   - Add a visible `:focus-visible` style.
   - Wrap any transitions in `@media (prefers-reduced-motion: reduce)`.
   - Do not hide content with `display:none`, except for `[hidden]`.
6. Responsiveness:
   - Mobile-first.
   - No horizontal scrolling at 320–360px widths.
   - Comfortable max width on large screens, e.g. `.dashboard { max-width: 72rem; margin-inline: auto; }`.
   - Long words and URLs inside cards wrap (`overflow-wrap: anywhere`).
7. Priority treatment: give High priority a stronger visual weight, such as an accent border on the card via `[data-priority="high"]` or the badge. It must stay readable without color.
8. Report design decisions, tradeoffs and recommended markup tweaks to the Orchestrator. **Do not edit `app/index.html`.**

#### Stream B: Coder → `app/project-data.json` and `.vscode/launch.json`

Responsibilities:

1. **`app/project-data.json`**
   - Write 5–6 realistic, friendly projects that follow contract 2.1.
   - Cover all four statuses and all three priorities.
   - Every `recentActivity` is an object with a valid `YYYY-MM-DD` `date` and a non-empty `description`.
   - Exercise the sort tie-breakers from contract 2.4: at least two projects share a `priority`, and at least two share both `priority` and `status` (with different dates). Recommended: a third project in that group shares a date with one of them, to show the name tie-break.
   - Include `summary` on most projects. Leaving it off one project tests the optional-field path.
2. **`.vscode/launch.json`** (strict JSON, no comments). Required content:
   - `"version": "0.2.0"`
   - One configuration with `"name": "Run Project Pulse Dashboard"`, `"type": "node"` and `"request": "launch"`.
   - `"runtimeExecutable": "python3"` and `"runtimeArgs": ["-m", "http.server", "5500"]`, so it runs `python3 -m http.server 5500`. VS Code's JavaScript debugger is built in, and the devcontainer does not install the Python extension.
   - `"cwd": "${workspaceFolder}/app"`, so the server root is `app/` and not the repository root.
   - `"console": "integratedTerminal"` and `"env": { "PYTHONUNBUFFERED": "1" }`. Both are required, so Python's "Serving HTTP" startup line is not buffered and `serverReadyAction` fires.
   - A `serverReadyAction` with:
     - `"pattern": "Serving HTTP on .* port ([0-9]+)"`
     - `"uriFormat": "http://localhost:%s/index.html"`
     - `"action": "openExternally"`
   - The configuration must open `index.html` explicitly, not `/`. This avoids any chance of a directory listing.
   - **Fallback only:** if the `node` configuration fails in the learner's Codespace, switch to `"type": "debugpy"` and replace `runtimeExecutable`/`runtimeArgs` with `"module": "http.server"` and `"args": ["5500"]`. Keep `name`, `request`, `cwd`, `console`, `env` and `serverReadyAction` unchanged. This fallback requires the Python extension.
3. **Must not touch** `.vscode/tasks.json`.

#### Stream C: Coder → `app/index.html` (only this file)

This stream can be a second Coder task in parallel with Stream B, or it can run right after B in the same Coder session. Both are safe because the files do not overlap.

Responsibilities:

1. Document basics: semantic HTML5, `<html lang="en">`, `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>Project Pulse</title>`, and `<link rel="stylesheet" href="styles.css">`.
2. Emit exactly the markup and class contract in Section 2.3.
3. Inline `<script>` (no build step, no dependencies):
   - `fetch("project-data.json")`. Check `response.ok` and throw an informative error if it is false.
   - Parse the JSON. Confirm `data.projects` is an array, otherwise show the error state.
   - Sort a copy of the array with the comparator from contract 2.4 (priority, then status, then `recentActivity.date` newest first, then `name` A–Z case-insensitive). Do not mutate `data.projects`.
   - For each project in sorted order, build one `li.project-card`. Read `project.name`, `project.owner`, `project.status`, `project.recentActivity`, `project.priority` and the optional `project.summary`. These literal property names must appear in the source.
   - Render `recentActivity` as described in contract 2.3:
     - `recentActivity.description` goes in `p.project-activity__text`.
     - A valid `recentActivity.date` becomes `<time class="project-activity__date" datetime="YYYY-MM-DD">` with the formatted date as text. Parse it as a calendar date per contract 2.4, so it never shifts by time zone.
     - A missing or invalid date becomes `span.project-activity__date.project-activity__date--missing` with "Date not provided". The description is still shown.
     - A missing or empty description shows "Not provided".
     - A plain-string `recentActivity` (legacy) is used as the description with no date.
   - Use `document.createElement` and `textContent`. **Never use `innerHTML` with data values**, to prevent injection.
   - Apply slug modifiers and `data-status`/`data-priority` attributes, with an `unknown` fallback.
   - Show placeholder text such as "Not provided" for missing required fields. Do not show `undefined`.
   - Loading state: show "Loading projects…" first.
   - Empty state: show "No projects to show yet." when the array is empty.
   - Error state: say that the data couldn't load and suggest running **Run Project Pulse Dashboard**. Opening the page via `file://` breaks `fetch`.
   - **Summary bar (required):** include `section.dashboard-summary` with `aria-label="Project status summary"` in the static markup, with five `.summary-stat` items (Total, On Track, At Risk, Blocked, Done) that start at `0`. After loading, set Total to the number of projects and each status count from the status slugs. Values stay `0` for empty data and in the error state.
4. Add a `<noscript>` message explaining that JavaScript is required to load the project data.

### Phase 3: Integration review and polish (sequential)

1. **Designer review (read-only on `app/index.html`):** check the rendered markup against the class contract and the visual intent, including heading order, badge text, contrast and focus order. Return a list of requested HTML changes. The Designer may keep editing `app/styles.css`.
2. **Coder applies HTML feedback** to `app/index.html`. The Designer does **not** edit it.
3. If a contract item must change, the Orchestrator updates both owners. Each owner then edits only their own file. This must be sequential, not parallel, because both files change against one decision.

### Phase 4: Validation (sequential; the Coder runs commands, the Orchestrator verifies)

Run the checks in Section 8. The Orchestrator gathers the results for the Step 4 handoff (`docs/final-handoff.md`, which is not part of this plan's file scope).

---

## 4. File assignments by step

| Phase / Stream | Agent | Creates / modifies | Read-only access |
| --- | --- | --- | --- |
| 0 | Orchestrator | — | `docs/project-pulse-plan.md` |
| 2A | **Designer** | `app/styles.css` | Contracts in this plan |
| 2B | **Coder** | `app/project-data.json`, `.vscode/launch.json` | Contracts, `.vscode/tasks.json` (do not edit) |
| 2C | **Coder** | `app/index.html` | Contracts |
| 3.1 | **Designer** | `app/styles.css` | `app/index.html`, `app/project-data.json` |
| 3.2 | **Coder** | `app/index.html` (and `app/project-data.json` only if feedback requires) | `app/styles.css` |
| 4 | **Coder** (runs commands), Orchestrator (verifies) | none expected; fixes go back to the file owner | all four files |

Each file has exactly one owner: the Designer owns `app/styles.css`, and the Coder owns `app/index.html`, `app/project-data.json` and `.vscode/launch.json`.

---

## 5. Dependencies

| Dependent work | Depends on | Type |
| --- | --- | --- |
| 2A `app/styles.css` | Class contract (2.3, including the required summary bar and `.project-activity__date`), slug mapping (2.2) | Contract only. Does not need the HTML file |
| 2C `app/index.html` | Class contract (2.3), data contract (2.1), slug mapping (2.2), sort order and date parsing (2.4) | Contract only. Does not need the JSON or CSS files |
| 2B `app/project-data.json` | Data contract (2.1), tie-breaker coverage for the sort order (2.4) | Contract only |
| 2B `.vscode/launch.json` | Agreement that the files live in `app/` and the entry point is `index.html` | Path convention only |
| End-to-end rendering | `index.html` + `project-data.json` + HTTP server (`launch.json`) | Runtime: the files must all exist together |
| Phase 3 review | All of Phase 2 complete | Needs real output |
| Phase 4 validation | Phase 3 complete | Needs final files |

Runtime coupling to keep in mind:

- `index.html` loads `styles.css` and `project-data.json` by **relative path**. Because of that, the server root must be `app/`, which is why `cwd` is `${workspaceFolder}/app`.
- `fetch` needs HTTP. It will not work from `file://`.

---

## 6. Parallel work decisions

**Can run in parallel:**

- **Stream A (Designer: `app/styles.css`), Stream B (Coder: `app/project-data.json`, `.vscode/launch.json`) and Stream C (Coder: `app/index.html`).**
  - Why: the file scopes do not overlap, and every link between them is set by the frozen contracts in Section 2, not by reading each other's output.
  - The Orchestrator's rule ("parallel only when file scopes do not overlap and there are no data dependencies") is met.
- B and C belong to the same agent type. They can be separate Coder tasks or one Coder task. If they are one task, it still runs in parallel with the Designer.

**Must run in order:**

- **Phase 0 before Phase 2:** the contracts must be frozen first. Otherwise class or field names drift and the cards render unstyled or empty.
- **Phase 3 after Phase 2:** the review needs real files.
- **Phase 3.1 (Designer review) before 3.2 (Coder applies HTML changes):** the Designer cannot edit `app/index.html`, so changes must be handed off.
- **Any contract change:** it touches two owners' files, so it runs as a coordinated, ordered step.
- **Phase 4 last:** validation must reflect the final state. Any fix goes back to the file's single owner and is then re-validated.

---

## 7. Edge cases to handle

**Data and rendering (Coder, `app/index.html`)**

1. `project-data.json` is missing or the server returns 404. Check `response.ok` and show the error state.
2. Invalid JSON. Catch the parse error and show the error state.
3. `projects` is missing or not an array. Show the error state with a clear message.
4. `projects` is an empty array. Show the empty state; the grid is not rendered or is hidden. The summary bar stays visible with every count at `0`.
5. A required field is missing or empty. Show "Not provided" and never `undefined` or `null`.
6. An unknown `status` or `priority` value, or a different case such as `"at risk"`. Normalize with the slug rule and fall back to `--unknown`. In sorting, unknown values go after all known values (contract 2.4). An unknown status counts toward Total only in the summary bar.
7. Data containing HTML or special characters. Use `textContent` only.
8. The page is opened via `file://` instead of the launch configuration. `fetch` fails; the error message should point to **Run Project Pulse Dashboard**. The summary bar shows `0` for every count.
9. JavaScript is disabled. The `<noscript>` message appears.
10. `recentActivity.date` is missing, empty, not `YYYY-MM-DD` (e.g. `"12/10/2026"` or `"2026-12-10T09:00"`), or not a real date (e.g. `"2026-02-30"`). Show "Date not provided" in `span.project-activity__date--missing`, keep the description, and sort that project after the ones with valid dates in its priority/status group.
11. `recentActivity.description` is missing or empty. Show "Not provided"; still show the date if it is valid.
12. `recentActivity` is a plain string (legacy format). Use the string as the description and treat the date as missing.
13. `recentActivity` is missing entirely or is not an object or string. Show "Not provided" and "Date not provided".
14. Time zone shift. A date such as `2026-12-10` must display as Dec 10, 2026 for every viewer. Parse with `Date.UTC` and format with `timeZone: "UTC"`; never format a local-midnight `Date`.
15. Source data mutation. Sort a copy; `data.projects` keeps its file order.

**Layout (Designer, `app/styles.css`)**

16. Long names, owners or activity text. Wrap without breaking the layout, using `overflow-wrap: anywhere`.
17. Narrow screens (320px) and very wide screens. Grid collapses to one column; content width is capped. The summary bar's five stats wrap without horizontal scrolling.
18. Many projects (e.g., 20 or more). The grid should still scale; no fixed heights.
19. Color-only meaning. Every badge and summary stat needs text; Windows high-contrast or forced-colors mode should still show badge borders.
20. Reduced-motion users. No required animation.

**Launch / runtime (Coder, `.vscode/launch.json`)**

21. Port 5500 is already in use. The server exits with an error and `serverReadyAction` never fires. Document the fix: stop the earlier session.
22. Python's stdout is buffered, so `serverReadyAction` never matches. The configuration uses both `"console": "integratedTerminal"` and `PYTHONUNBUFFERED=1` to prevent this.
23. Wrong `cwd`, such as the repository root. The browser would show a directory listing or a 404. `cwd` must be `${workspaceFolder}/app` and the URL must end in `/index.html`.
24. JSONC habits: comments or trailing commas in `launch.json` would fail `python3 -m json.tool` and the grader. It must be strict JSON.
25. Codespaces port forwarding. `localhost:5500` is forwarded automatically; the browser may open a `*.app.github.dev` URL, which is expected.
26. The `node` debugger type fails to start in the learner's Codespace. Use the `debugpy` fallback described in Stream B.

**Repository process**

27. Do not run `scripts/validate-exercise.sh` as a pass/fail gate for this work. It is a template-maintainer check and intentionally fails once learner files (including these four) are tracked by git.
28. No agent stages, commits or pushes. The learner does all git operations.

---

## 8. Validation expectations

**Owner:** the Coder runs every command below because it has the `execute` tool. The Designer does the visual, accessibility and responsiveness review. The Orchestrator checks the results and records them for the handoff.

### 8.1 Valid JSON (blocking)

```bash
python3 -m json.tool app/project-data.json > /dev/null && echo "project-data.json OK"
python3 -m json.tool .vscode/launch.json  > /dev/null && echo "launch.json OK"
```

Both files must parse. `launch.json` must have no comments and no trailing commas.

### 8.2 Data shape (blocking)

```bash
python3 - <<'PY'
import json, re
from collections import Counter
from datetime import datetime

projects = json.load(open("app/project-data.json"))["projects"]
assert isinstance(projects, list) and projects, "projects must be a non-empty array"

required = {"name", "owner", "status", "recentActivity", "priority"}
for project in projects:
    label = project.get("name", "<unnamed>")
    missing = required - project.keys()
    assert not missing, f"{label}: missing {sorted(missing)}"
    activity = project["recentActivity"]
    assert isinstance(activity, dict), f"{label}: recentActivity must be an object"
    date = activity.get("date")
    assert isinstance(date, str) and re.fullmatch(r"\d{4}-\d{2}-\d{2}", date), f"{label}: date must be YYYY-MM-DD"
    datetime.strptime(date, "%Y-%m-%d")  # raises if not a real calendar date
    description = activity.get("description")
    assert isinstance(description, str) and description.strip(), f"{label}: description must be non-empty"

assert {p["status"] for p in projects} >= {"On Track", "At Risk", "Blocked", "Done"}, "missing a status"
assert {p["priority"] for p in projects} >= {"High", "Medium", "Low"}, "missing a priority"
assert max(Counter(p["priority"] for p in projects).values()) >= 2, "no two projects share a priority"
assert max(Counter((p["priority"], p["status"]) for p in projects).values()) >= 2, "no two projects share priority and status"
print(len(projects), "projects OK")
PY
```

- Every project has all five required fields.
- Every `recentActivity` is an object with a `date` that parses as `YYYY-MM-DD` and a non-empty `description`.
- Together the projects cover all statuses (`On Track`, `At Risk`, `Blocked`, `Done`) and all priorities (`High`, `Medium`, `Low`).
- The sort tie-breakers are exercised: at least two projects share a priority, and at least two share both priority and status.

### 8.3 Grader keyword parity (blocking; mirrors `.github/workflows/3-step.yml`)

The checks are case-insensitive:

- `app/index.html`: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- `app/styles.css`: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- `app/project-data.json`: `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`.
- `.vscode/launch.json`: `Run Project Pulse Dashboard`, `index.html`.

The Coder can check these with `grep -qi '<phrase>' <file>`, one check per phrase.

### 8.4 Launch configuration content (blocking)

`.vscode/launch.json` must contain all of the following:

- `"name": "Run Project Pulse Dashboard"`
- `"type": "node"` and `"request": "launch"` (or the documented `debugpy` fallback, only if `node` failed)
- `"runtimeExecutable": "python3"` and `"runtimeArgs": ["-m", "http.server", "5500"]`
- `"cwd": "${workspaceFolder}/app"`
- `"console": "integratedTerminal"` and `"env": { "PYTHONUNBUFFERED": "1" }`
- `serverReadyAction.uriFormat` equal to `http://localhost:%s/index.html`
- A `pattern` that matches Python's `Serving HTTP on ... port 5500 ...` line

`.vscode/tasks.json` must be unchanged (`git diff --quiet .vscode/tasks.json`).

### 8.5 Serving and rendering (blocking)

Smoke test that the server serves the page from `app/`:

```bash
(cd app && python3 -m http.server 5500 >/dev/null 2>&1 & echo $! > /tmp/pulse.pid); sleep 1
curl -fsS http://localhost:5500/index.html        | grep -qi "Project Pulse" && echo "index OK"
curl -fsS http://localhost:5500/styles.css        | grep -q  "\.project-card" && echo "css OK"
curl -fsS http://localhost:5500/project-data.json | python3 -m json.tool >/dev/null && echo "data OK"
kill "$(cat /tmp/pulse.pid)"
```

- The response for `/index.html` must be the dashboard, not "Directory listing for /".
- **Manual check (the learner, guided by the Orchestrator):** in Run and Debug, select **Run Project Pulse Dashboard** and press play. The browser opens `…/index.html` and shows the title "Project Pulse", the summary bar, and one visible `.project-card` per project. Each card shows its name, owner, status badge, priority badge, and recent activity description with a readable date (e.g. "Dec 10, 2026") that matches the `YYYY-MM-DD` value in the data. Stop the server afterwards.
- **Summary bar:** Total equals the number of projects, and the On Track, At Risk, Blocked and Done counts match the data.
- **Card order (blocking):** the rendered order must match contract 2.4. The Coder prints the expected order from the data:

  ```bash
  python3 - <<'PY'
  import json
  projects = json.load(open("app/project-data.json"))["projects"]
  priority_rank = {"high": 0, "medium": 1, "low": 2}
  status_rank = {"blocked": 0, "at-risk": 1, "on-track": 2, "done": 3}
  slug = lambda value: str(value or "").strip().lower().replace(" ", "-")
  def sort_key(p):
      date = (p.get("recentActivity") or {}).get("date") or ""
      return (priority_rank.get(slug(p.get("priority")), 3),
              status_rank.get(slug(p.get("status")), 4),
              -int(date.replace("-", "")) if date else 0,
              p.get("name", "").lower())
  for p in sorted(projects, key=sort_key):
      print(p["name"])
  PY
  ```

  This helper assumes the valid sample data checked in 8.2. In the browser DevTools console, `[...document.querySelectorAll(".project-card .project-name")].map((el) => el.textContent)` must return the same names in the same order.
- Error path: temporarily serving the page with the data file renamed, or opening it via `file://`, shows the error message rather than a blank page, and the summary bar shows `0` for every count. This is optional and must not leave any files changed.

### 8.6 Accessibility (Designer review; the Coder fixes HTML)

- Exactly one `<h1>` ("Project Pulse"), an `<h2>` per card, and no skipped heading levels.
- `<html lang="en">`, a `<main>` landmark, cards in a list (`ul`/`li`), and the list has an `aria-label`.
- `section.dashboard-summary` is present and has an accessible label (`aria-label="Project status summary"`). Each `.summary-stat` has a visible text label next to its value.
- Each valid activity date is a `<time>` element with a `datetime="YYYY-MM-DD"` attribute.
- Status and priority are conveyed by text, not only by color.
- Text contrast is at least 4.5:1, and large text and UI component contrast is at least 3:1. Check the badge colors, the summary stats and the activity date (including the `--missing` variant) specifically.
- Loading, empty and error messages are in an `aria-live="polite"` / `role="status"` region.
- There is a visible `:focus-visible` style, and the page can be navigated by keyboard, even though it is mostly static.
- `prefers-reduced-motion` is respected.
- Optional: run Lighthouse or axe in the browser DevTools; the goal is an Accessibility score of at least 90 with no critical issues.

### 8.7 Responsiveness (Designer review)

- At 360px width: one column, no horizontal scroll, and badges and summary stats wrap cleanly.
- At 768px: two columns. At 1280px or wider: three or more columns, with content width capped and centered.
- Long text wraps inside cards, and the zoom-to-200% check shows no clipped content.

### 8.8 Scope and git hygiene (blocking)

- Only the four assigned files were created or modified, plus `docs/project-pulse-plan.md` from Step 2.
- No agent ran `git add`, `git commit` or `git push`.

---

## 9. Decisions and open questions

### Decisions (resolved)

1. **Launch debugger type: `node`.** Use `"type": "node"` with `"runtimeExecutable": "python3"` and `"runtimeArgs": ["-m", "http.server", "5500"]`, plus `"console": "integratedTerminal"` and `"env": { "PYTHONUNBUFFERED": "1" }`. `debugpy` is a fallback only if `node` fails in the learner's Codespace (see Stream B and edge case 26).
2. **Status labels: `On Track / At Risk / Blocked / Done`.** Decided and frozen in contracts 2.1 and 2.2. No `Active` or `Paused` values.
3. **`recentActivity` is a structured object:** `{ "date": "YYYY-MM-DD", "description": "..." }`, both required. The key name stays `recentActivity` for the grader. The renderer shows the description plus a readable date in `<time class="project-activity__date" datetime="YYYY-MM-DD">`, parses dates as calendar dates (no time zone shift), and handles missing or invalid dates, missing descriptions and legacy plain strings (contracts 2.1, 2.3, 2.4; edge cases 10–14; check 8.2).
4. **The summary bar is required.** `section.dashboard-summary` has an accessible label and five `.summary-stat` items: Total, On Track, At Risk, Blocked, Done. It shows zeros for empty data and in the error state (contract 2.3; Streams A and C; checks 8.5–8.7).
5. **Cards are sorted deterministically** in the renderer, on a copy of the data: priority (High → Medium → Low → unknown), then status (Blocked → At Risk → On Track → Done → unknown), then `recentActivity.date` newest first (missing or invalid last), then `name` A–Z case-insensitive. The sample data exercises the tie-breakers (contracts 2.1 and 2.4; Streams B and C; check 8.5). There is no filtering.

### Remaining open questions

1. **Port 5500.** It is fixed by the Step 3 prompt. Is a fallback port needed if 5500 is taken in the learner's Codespace? The current plan says no and documents the conflict instead (edge case 21).
2. **Designer edits to `app/index.html`.** The plan keeps `app/index.html` with the Coder only, so it has a single owner. If the Orchestrator would rather let the Designer write the static markup skeleton, that must be a separate phase that runs in order, before or after Coder work on that file, never in parallel.
