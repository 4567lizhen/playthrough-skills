---
name: playthrough
description: Imagined playthrough. From a game's design (a GDD, a spoken pitch, decisions made in chat), narrate sitting down and playing it as a real player, in the first person, writing only what appears on screen and what the player's hands do, with no feelings or verdicts, and list every gap you had to fill in at the end. Use it to check that the AI and the designer are picturing the same game, and as the input to playthrough-to-build. Use when asked to imagine or simulate playing a game from its design, to describe what a player would see, or for a "first-person playthrough".
---

# Playthrough

Pretend to be someone sitting down to play this game for the first time, and write out, section by section, what they see and what they do. As the designer reads it, the pictures play back in their head. Where they match, the AI and the designer are picturing the same game. Where they don't, that is where the two understandings split.

Write in the language the user is using.

## When to use

- A design doc was just written, or just pitched out loud, and the designer wants to know whether the AI's version of the game is the one in their head.
- You want to know what is actually on screen at some point: the first session, the third, hour 20, a multiplayer session, after dying.
- Before working out what has to be built (the next step is `playthrough-to-build`).

## Before you start: look, don't ask

1. Read the design doc and everything already decided in the project: project instructions, design notes, things the designer stated plainly in chat. Sort it into three piles:
   - **Locked**: the designer said it is decided.
   - **Examples**: examples and directions the designer gave while talking. Treat them as examples, not word-for-word specs.
   - **Not mentioned**: what you will have to fill in.
2. If there is a playable prototype, read its code, config or screenshots. Write what already exists (controls, what is on the HUD, screen proportions) as it is. Don't invent alternatives.
3. Choose the "camera" for this run: who is playing, which session, how far to write. If the user didn't say, use the default and don't stop to ask: **first session, an ordinary player who has played a few games in the genre, written until every major system in the design has appeared once**.

## How to write (hard rules)

1. **First person, present tense.** "I see", not "the player sees".
2. **Only two things: what is on screen, and what my hands do** (which key, where I click, where I walk, what I pick). No feelings and no verdicts: not "it feels great", "a bit annoying", "really immersive", "punchy".
   Why: feeling words paper over gaps. Writing "the shooting feels great" lets you skip what actually happens on screen when the gun fires. Writing only what is on screen forces every moment down to concrete things, and that is what later lets you count what has to be built.
3. **Every sentence names something concrete**: where on screen, what color or shape, how many, what it turns into. If a sentence can't name anything, that part hasn't been thought through. Look in the design first; if it isn't there, fill it in yourself and add it to the gap list.
4. **Write the numbers.** A 12-round magazine, a counter dropping from 680 to 400, a 5×4 grid. If a number is invented, add it to the gap list.
5. **When text appears on screen, write what it says**: button labels, words floating over heads. Readers can then see how much of the interface leans on text.
6. **Split by time**, with headings like "Minute N: where / doing what". A first-session playthrough must at least reach:
   - from launch to the first moment of control;
   - the first core action (first shot, first jump, first card played);
   - the moment each major system in the design first appears on screen;
   - the first return home (if there is a camp, base or hub);
   - the first failure (dying, losing, losing items);
   - the first time playing with someone else (if it is multiplayer).
7. **Write it in one go; don't stop to ask.** Where the design is silent, fill in the most likely version (the design's direction plus the most common approach in this kind of game), keep going, and add it to the gap list.
8. **Don't praise the design, and don't quietly fix it.** Write what the design says even if it looks wrong. Don't swap something out because you think it is weak. Problems go to `playthrough-to-build` or to the designer.
9. You may write the choice behind an action, but only with a reason visible on screen ("it only has one skull next to it, so I click it"). No inner monologue.

## Ending: the gap list (required)

Heading: "Not in the design: I filled these in". Numbered, one line each. Include:

- Times and quantities: how long a run lasts, how many, how big.
- How you get in, how you get out, what triggers things.
- What the interface looks like and how things are laid out.
- Things in the design this run didn't reach: say so.
- Places you couldn't continue: "couldn't go on here, because the design has no ___". Being stuck is a finding. Don't invent your way past it.

## Delivery

1. Save it as a file in the folder where the project keeps things for the designer to review. Put the camera and the date in the name, e.g. `playthrough-first-session-2026-12-03.md`. Start the file with three lines: which design it is based on, which camera, and the status "waiting for the designer".
2. Paste the text into the chat as well, with one line of lead-in.
3. After the designer reads it, record their words at the top of the file, and which gap-list items they confirmed. **"That's what I imagined" means the pictures matched. It does not confirm every item on the gap list** unless they went through them one by one.

## Changing the camera

Running the same game again from another camera is worth more than making the first-session playthrough longer:

| Camera | What to look at |
|---|---|
| Third session | The controls are known. What is on screen in the part that repeats every time. |
| Tenth session / hour 20 | What the character, base and gear have grown into; what is on screen now that wasn't in the first session, and what is gone. If you can't write it, the design has no long game yet. |
| Multiplayer | Where the second player comes in, what they bring, how their screen differs from mine, what it looks like when they die. |
| Failure | After dying, losing, or losing items: what is on screen, and what I press next. |
| Content creator | Which moment is worth clipping and posting, and whether a screenshot of it tells you what game this is. |

## Good and bad lines

Bad: "I start fishing. It feels nice and relaxing."
Good: "I hold Space. The bobber flies out and lands on the water just right of center, sending out two rings. Three seconds later it dips, and a white exclamation mark pops up over it. I let go of Space. A horizontal bar slides up at the bottom of the screen with a short green section in the middle, and a small white square slides back and forth along it."

Bad: "I open my backpack. The UI is very clear."
Good: "I press Tab. A dark panel slides in over the right half of the screen with a 5×4 grid. The first three slots hold a stick, two stones and a fish; the fish slot says ×3 in its bottom-right corner. Under the panel is a thin bar, green for the first fifth of its length."

Bad: "The boss fight is epic."
Good: "The door shuts. Black bars slide in from the top and bottom of the screen. At the far end of the room a statue cracks open and a beetle three times my height drops out. A red bar appears over it, spanning the whole width of the screen."
