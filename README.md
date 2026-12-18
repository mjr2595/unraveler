# ![Unraveler Logo](icons/icon32.png) Unraveler

Chrome extension that automatically **expands Jira Cloud issue threads** by clicking
every _Show more comments_, _Show more replies_, and history _Load more_ button until
the whole thread is on screen. Truncated descriptions get _Show full description_
clicked too.

## Install

Install from [Chrome Web Store](https://chromewebstore.google.com/detail/unraveler-%E2%80%94-jira-thread-e/ppdhnklampnbinhpejefjkhgjpndiebo)

Or, for contributors:

1. Clone this repo
2. Open `chrome://extensions`
3. Enable **Developer mode** (top right)
4. **Load unpacked** → select this folder
5. Open a Jira issue

It runs automatically. The toolbar badge shows the click count: blue while working,
green when finished, orange if it stopped at a safety limit.

`Alt+Shift+E` re-runs it on demand. The popup has a manual **Expand now** button and
all the settings.

A floating button in the bottom-left corner — or `Alt+Shift+L` — scrolls to the newest
comment and briefly highlights it. Hover it and a smaller button slides out that scrolls
back to the very top of the issue — or press `Alt+Shift+U`.

### Sites

Enabled out of the box on `*.atlassian.net`.

Jira Cloud also supports custom domains, so if your instance lives somewhere else open
the popup on that site and click **Enable here** — it requests the origin permission and
registers the content script for it. To make a host permanent instead, add it to
`host_permissions` and `content_scripts[0].matches` in `manifest.json`.

## Settings

| Setting                 | Default     | Notes                                                                                       |
| ----------------------- | ----------- | ------------------------------------------------------------------------------------------- |
| Master switch           | on          | Disables all clicking; also hides the floating buttons                                      |
| Expand automatically    | on          | Off = manual button / `Alt+Shift+E` only                                                    |
| Comments & replies      | on          |                                                                                             |
| History "Load more"     | on          |                                                                                             |
| Full description        | on          | Clicks _Show full description_ once; never collapses it again                               |
| Match button text       | on          | Fallback for when Atlassian renames a testid                                                |
| Keep scroll position    | on          | Counters the [JRACLOUD-94212](https://jira.atlassian.com/browse/JRACLOUD-94212) jump-to-top |
| Shift-click to load all | off         | Works on Jira Server/DC; unverified on Cloud, may do nothing                                |
| Scroll buttons          | on          | `Alt+Shift+L` highlights the newest comment; hover for scroll-to-top (`Alt+Shift+U`)        |
| Button corner           | bottom-left | Which corner the floating buttons sit in                                                    |
| Highlight duration      | 1600 ms     | How long the newest comment stays highlighted                                               |
| Max clicks per run      | 100         | Safety cap                                                                                  |
| Max seconds per run     | 90          | Safety cap                                                                                  |
| Log to console          | off         | Prefixed `[Unraveler]`                                                                      |
| Extra selectors         | —           | One CSS selector per line                                                                   |

## When Atlassian renames a testid

They will — these testids aren't a public API. Symptoms: badge stays blank, or the popup
says _"Matched by text — testids may have changed."_

1. Open a Jira issue, right-click the _Show more comments_ button → **Inspect**
2. Read its `data-testid` (or the nearest ancestor that has one)
3. Either paste `[data-testid="the.new.id"]` into **Extra selectors** in the popup
   (no reload needed), or edit `src/shared/defaults.js` → `UNRAVELER_SELECTORS`
   and reload the extension

The text fallback should keep things working in the meantime.

## Tests

78 behavioural assertions run the real `src/content/expander.js` and
`src/content/latest.js` against a minimal DOM mock — no reimplementation of the logic
under test.

```bash
bun  run test/engine.test.js && bun  run test/latest.test.js      # or
deno run --allow-read test/engine.test.js && deno run --allow-read test/latest.test.js
```

Covered: pagination to completion, the JRACLOUD-94212 collapse loop, click caps, busy /
`aria-disabled` buttons, wrapper→button resolution, text-fallback activation, text-fallback
false positives, per-thread signature isolation, blacklist isolation between siblings,
shift-click propagation, feature toggles, the description toggle (expanded once, never
collapsed, text fallback, multiple toggles), scroll restoration (and leaving deliberate scrolls
alone), malformed user selectors, empty pages, latest-comment detection (id / timestamp /
document-order fallback, scroll targeting, master-switch guard), and scroll-to-top (every
scrolled container around the issue, unrelated containers untouched, comment fallback,
master-switch guard).

## Packaging

Bump `version` in `manifest.json`, then:

```bash
./scripts/package.sh
```

It runs the tests, builds `unraveler-<version>.zip` (just `manifest.json`, `src/` and
`icons/`), checks that every file the manifest references made it in, and only then
replaces any older `unraveler-*.zip`. Uncommitted changes get a warning but don't block
the build.

## Known limitations

- **Only expands what's mounted.** Jira's History lives behind a tab. If the _History_ or
  _All_ tab isn't selected, those buttons aren't in the DOM. Unraveler deliberately does
  not switch tabs for you.
- **The ~30-second collapse can't be fully fixed.** Comments sometimes collapse back long
  after loading (JRACLOUD-94212). Fast collapses are handled; a delayed one happens after
  the run has already finished. Press `Alt+Shift+E` to re-expand.
- **Very large issues will hit the caps.** Thousands of history entries will stop at 100
  clicks / 90 seconds. Raise the limits in the popup, or press `Alt+Shift+E` again — a
  fresh run resumes from wherever the last one stopped.
