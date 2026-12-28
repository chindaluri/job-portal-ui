---
name: discoverapp
description: Explore the running application with the Playwright MCP and produce an end-to-end test plan, a list of defects and a risk register. Use whenever the user asks to discover, explore, crawl or QA the app, create a test plan or E2E scenarios for the whole application, or find its bugs and risks, even if they don't mention Playwright.
argument-hint: "[base-url] [area to focus on]"
---

# Discover application

The exploration runs in the `discover` agent, which keeps the large page snapshots out of this conversation. Your job is to set it up, hand over, and check what comes back.

Arguments: `$ARGUMENTS` (both optional: a base URL, and an area to focus on).

## 1. Preflight

- Confirm the `mcp__playwright__*` tools are available. If not, stop and tell the user: the server is defined in `.mcp.json`; restart Claude Code in the project root, approve the `playwright` server, and check it with `/mcp`. Do not replace browser exploration with code reading, since the report would then claim testing that never happened.
- Open the base URL once with `browser_navigate` before delegating. If the browser is missing, run `npx @playwright/mcp@<version pinned in .mcp.json> install-browser chrome-for-testing`; `npx playwright install` can fetch a different build than the server needs.
- If no base URL was given, run `npm run dev` in the background and take the URL from its output.
- If `test-reports/discovery/` already holds a report, move it to `test-reports/discovery-<date>-<time>/` so results from different runs don't mix.

## 2. Delegate

Launch the `discover` agent with the base URL, the report directory `test-reports/discovery/`, today's date and any focus area. Don't pass it your own guesses about bugs; it should find them independently.

## 3. Check the result

- `TEST_PLAN.md`, `DEFECTS.md` and `RISKS.md` exist and their IDs cross-reference.
- Every route in the router appears in the coverage matrix.
- Re-check each Critical and High defect against the source. If the code contradicts one, reproduce it in the browser, then correct or downgrade it.

## 4. Report and clean up

Stop the dev server if you started it. Tell the user where the files are, the counts by severity, the most important defects and risks, and what was not tested.
