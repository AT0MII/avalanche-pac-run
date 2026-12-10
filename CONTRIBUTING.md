# Contributing Guide

Goal: twenty unique external contributors with merged pull requests. Every real fix counts. Spam, empty, or copied changes get closed.

## Step 1: Pick a task

Open Issues tab. Filter label `good first issue`. Comment: "I will take this." Wait for maintainer reply before starting, avoids duplicate work.

No issue fits? Open new issue first: title, problem, proposed change, screenshot if visual.

## Step 2: Fork and branch

1. Click Fork top right.
2. Clone your fork: `git clone https://github.com/YOUR-USERNAME/avalanche-pac-run.git`
3. Create branch: `git checkout -b fix-short-name`
   Examples: `fix-mobile-button`, `add-spanish-text`, `level-2-speed`.

## Step 3: Make one small change

Game lives in single file `index.html`. Edit only section your issue covers. Keep change small, one issue per pull request.

Test: open `index.html` in browser, play one full level, check desktop and mobile width, confirm no console errors.

## Step 4: Commit and push

```bash
git add index.html
git commit -m "Fix mobile start button overlap"
git push origin fix-short-name
```

Commit message format: verb plus what changed. Examples: `Add pause button`, `Fix level timer reset`, `Translate menu to Spanish`.

## Step 5: Open pull request

GitHub shows Compare and pull request button on your fork. Click it. Fill template:

- Issue number: `Closes #12`
- What changed: two sentences maximum
- How tested: browser name, level played, mobile checked yes or no
- Screenshot or short video for visual changes

## Step 6: Review

Maintainer reviews within 24 hours where possible. Changes requested? Edit same branch, push again, pull request updates automatically. Approved? Maintainer merges, you count as contributor.

## Task menu, pick one

Beginner, under one hour:
- Fix typo or unclear menu text
- Translate menu text, one language per pull request
- Improve button labels for screen readers
- Add keyboard shortcut note on start screen
- Fix colour contrast on one screen

Intermediate, one to three hours:
- Mobile touch control fix
- New sound effect toggle
- Level difficulty tweak with reason stated
- Pause and resume button
- High score display fix

Advanced:
- New level layout
- Leaderboard improvement
- Performance fix with before and after numbers
- Multiplayer bug fix with reproduction steps

## Rules

- One issue, one pull request, one contributor claim at a time
- No wallet keys, no private data, no paid services added
- No large rewrite without issue discussion first
- Respect other contributors, plain language in reviews
