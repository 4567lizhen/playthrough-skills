---
name: playthrough-rerun
description: Rerun and compare. After the design changes, rewrite the playthrough from the same camera and compare it section by section with the last version - which pictures changed, which gap-list items the designer settled or rejected, which new gaps appeared. Or, once there is a playable build, check its real screens against the playthrough section by section to find where what was built differs from what was imagined. Use when the design changed after a playthrough, or when a playable build should be checked against one.
---

# Rerun and compare

A playthrough isn't written once. The design changes and the prototype grows, so the playthrough is rewritten to keep up and the two versions are compared.

Write in the language the user is using.

## Two uses

- **A. The design changed**: rerun from the same camera and compare with the last version.
- **B. There is a playable build**: check the real screens against the playthrough.

## A: the design changed

1. Read the last playthrough file, including the designer's words recorded at the top and the gap-list items they confirmed. Then read the new design.
2. Rewrite it from the same camera, following `playthrough` exactly. Handle the last version's gap list like this:
   - Confirmed by the designer: treat it as decided, write it into the body, and drop it from the gap list.
   - Rejected by the designer: change it the way they said.
   - No response: still a gap; keep it on the list.
3. Add a "Compared with the last version" section at the end:
   - **Pictures that changed**: which minute, what it was, what it is now, and which change in the design caused it.
   - **Gap-list changes**: newly settled, rejected, newly added. List each one.
   - **Places the last run got through and this one can't**: usually a sign that the change opened a new gap.
4. Save it as a new file; don't overwrite the old one. Number the name (`-v2`) and link the two files both ways.

## B: checking a build

1. If you can run the game yourself, do, and take screenshots with the project's own automation. Don't pop windows onto the screen the user is working on. Capture the screen for each section of the playthrough. If you can't run it, ask the user for screenshots or a recording.
2. Go section by section and sort what you find into three kinds:
   - In the playthrough and in the build: note where they differ (position, count, color, feedback).
   - In the playthrough but not in the build: not built yet, or built differently.
   - In the build but not in the playthrough: things that turned up while building.
3. Record differences only, without judging them. When the build and the playthrough disagree, the build isn't necessarily wrong; the playthrough may be what needs changing. The designer decides.
4. Write the result to a new file next to the playthrough, stating which build was checked and the date of the screenshots.

## Rules

- Never overwrite an old playthrough. Comparisons depend on it.
- In a comparison, write only what changed. Don't repeat what didn't.
- Record the designer's reaction to the new version at the top of the new file, as before.
