---
name: playthrough-to-build
description: Build plan from a playthrough. Read a designer-approved playthrough backwards to work out what has to be built - how the data is layered, which systems run through the whole game, what multiplayer and saving need set up early, which assets to make (by count and by how many share the screen at once), how far the current prototype gets, how to test the most expensive and least certain pieces first, and what a playthrough cannot show. With a codebase, ties every point to a file. Use after a playthrough from the playthrough skill has been approved by the designer, or when asked what a design needs built, its architecture, or its asset list.
---

# Playthrough to build

`playthrough` writes what the player will see. This skill reads it backwards: for those things to appear on screen, what has to exist behind them?

Write in the language the user is using.

## Prerequisites

- A playthrough that **the designer has read and said matches the pictures in their head**. Don't work from a playthrough they haven't seen: if the pictures are wrong, everything derived from them is wrong too.
- If there is code, read it. Tie each conclusion to existing files where you can: how the thing is written now (`file:line`), and what it should become. Without code, give design-level conclusions only.

## How to read it

Go through the playthrough sentence by sentence and ask four questions of each:

1. **What computes** this thing on screen? (Which system.)
2. **Where does it live, and who does it belong to?** (On the player, in the world, only in this run; in multiplayer, who decides.)
3. **What assets does it need?** How many kinds? How many on screen at once? Does it change appearance?
4. **Does the current prototype have it?**

## Output (in this order; only what actually appears in the playthrough)

### 1. Architecture

The most common findings are below. They are prompts, not a checklist to fill in. Skip whatever the playthrough never touched.

- **Separate "a kind of thing" from "this particular one".** When the playthrough says "the one I picked up" or "the one he brought from his own save", one set of data per kind isn't enough. You need a "this one" layer: the kind's data plus its own state (what is attached, how worn, who owns it). Saving, multiplayer, shops and upgrades all need that layer, so settle it before adding the second system.
- **The same thing in several places is one game-wide system.** Footsteps alerting guards, a thrown stone luring enemies away, an alarm calling reinforcements: all the same event, a sound of some size at some position and who can hear it. Make it one event; enemies only listen.
- **The same thing at two scales** (three of them, and a thousand of them): decide up front whether it is one implementation or two. Two means writing it twice, and the two never quite behave alike.
- **Multiplayer: ask who decides, at every step.** Joining mid-game, disconnecting, dying, reviving, two players grabbing the same item. If input is already packed into data before it reaches game logic, that is a good sign. Every later system has to follow that pattern, and retrofitting it is expensive.
- **Saving: which save each thing belongs to.** The moment in the playthrough when something moves from one place to another (backpack contents tipped into the base's storage) is the boundary between two saves.
- **Characters that act on their own: count what one character does in the playthrough** (follows, fights, works, repairs, plugs a gap). That is the list of actions its task system has to support, and it is usually tangled up with pathfinding and collision.

Write each one as: **which line in the playthrough → what follows from it → how the code is now (`file:line`) → suggestion (marked "proposal")**.

### 2. What to make

Count everything that appears in the playthrough, grouped: environments and props, characters, enemies, items, effects, UI and icons, sound. In each group, mark three things:

- **Things that fill the screen in numbers.** They decide how detailed the art can be and how performance works (a field of bodies or debris can't be one object each).
- **Things that change appearance**: under construction, built, damaged; before and after an attachment.
- **Things layered on other art**: attachments, hats, held items. These need their mount points marked in advance.

Say only what to make and how much. Don't judge the art style; that is the designer's call.

### 3. How far the prototype gets

Which minute of the playthrough, and which lines, the prototype covers. State it as a proportion, e.g. "of a 90-minute playthrough, the prototype covers the first half of minute 3".

### 4. The most expensive, least certain pieces

Pick the things the prototype can't answer and that need a test of their own, usually no more than three or four. For each:

- why it is uncertain;
- the smallest test that would settle it (what to build, what to measure, what counts as a pass);
- roughly how long that takes.

### 5. What a playthrough can't show

Always include these three, plus anything specific to this run:

- **Numbers**: every number in the playthrough is invented (run length, loot amounts, enemy counts), and those numbers are what decide whether it is fun.
- **The long game**: what comes after the first session. Run `playthrough` again with a "tenth session" camera.
- **Feel**: only playing a build can tell you. A playthrough can't stand in for it.

## Rules

- Everything derived here is a **proposal**. Don't build on it until the designer agrees.
- **Don't redesign while you are at it.** If the design contradicts itself, write "in the playthrough, A and B don't fit together" and hand it to the designer. Don't change it here.
- Don't judge the design with feeling words.
- Save the result as a file next to the playthrough, linked both ways.
- Keep the version in chat short: the few most important architecture points, the asset counts, and one sentence on how far the prototype gets. The details stay in the file.
