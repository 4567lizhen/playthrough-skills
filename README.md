# playthrough-skills

Have an AI pretend to sit down and play your game for the first time, writing **only what appears on screen and what the player presses, with no feelings**. As you read it, the pictures play in your head. If they match, the AI is picturing the same game you are, and you can have it work backwards to what needs building. If they don't, the places where they diverge are where your understanding and the AI's split.

Three skills for Claude Code.

| Skill | What it does | When to use it |
|---|---|---|
| [`playthrough`](skills/playthrough/SKILL.md) | Imagined playthrough: narrates playing the game from its design, in the first person, writing only what is on screen and what the player does. Everything the AI had to fill in is listed at the end. | The design was just written or pitched; you want to see what is on screen at some point (first session, tenth session, multiplayer, after dying). |
| [`playthrough-to-build`](skills/playthrough-to-build/SKILL.md) | Build plan: reads an approved playthrough backwards to work out the key architecture decisions, which assets to make, how far the prototype gets, and what to test first. | Once the playthrough's pictures match the ones in your head. |
| [`playthrough-rerun`](skills/playthrough-rerun/SKILL.md) | Rerun and compare: after design changes, reruns from the same camera and compares with the last version. Once there is a playable build, checks its real screens against the playthrough. | The design changed, or the prototype grew. |

## The loop

1. `playthrough` writes the playthrough and saves it to a file.
2. **You read it.** Do the pictures match? Which gap-list items do you accept, and which not?
3. `playthrough-to-build` works out what to build.
4. When the design changes or there is a playable build, `playthrough-rerun` reruns and compares.

## Why pictures only, no feelings

Feeling words paper over gaps. Writing "the shooting feels great" lets you skip what actually happens on screen when the gun fires. Writing only what is on screen forces every sentence down to something concrete: where it is, what color, how many, what it turns into. That is what lets you count, straight from the playthrough, what has to be built.

> Bad: "I start fishing. It feels nice and relaxing."
>
> Good: "I hold Space. The bobber flies out and lands on the water just right of center, sending out two rings. Three seconds later it dips, and a white exclamation mark pops up over it."

## Where it comes from

**A real project.** On an indie game project, the designer asked the AI to read the GDD and imagine being a real player trying the game for the first time, with one constraint: no feelings, only what you would see. Reading the result, the designer saw the pictures play in their head, and they matched what they had imagined. From that single playthrough came several key architecture decisions, an asset list, and an honest measure of how far the prototype had got. These skills pin that process down.

**Borrowed ideas** (ideas only; no text was copied):

- `/player-experience` from [fagemx/gstack-game](https://github.com/fagemx/gstack-game) (MIT): first person only, name specific things in every sentence, run it as different player types, compare with the last version.
- The player journey template in [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) (MIT): follow one player in stages, from the first session to long-term play.
- [Microsoft Research's CHI PLAY 2014 paper on the first hour](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/First20Hour20-20CHIPlay20201420-20preprint2.pdf): slice the opening into the first 10 seconds, the first minute, the first 10 minutes and the first hour.
- [Critical path walkthroughs](https://gamedevacademy.org/how-to-create-a-critical-path-walkthrough-on-games/): walk the player's route on paper before the game exists.

## What was left out

| Left out | Why |
|---|---|
| Emotion words and scores | The scores are guesses ("minus one point per issue"), and emotion words hide gaps. |
| Stopping to ask after every section | Too slow. The AI writes the whole thing, then lists what it filled in. |
| Mobile retention and monetization framing | Not every game is measured that way. |
| Telemetry, external scripts, dependencies | This is three Markdown files. |
| Blank templates for the designer to fill in | The AI writes first; the designer corrects it. |

## What was added

- **Pictures and actions only.**
- **The gap list**: what the design said versus what the AI invented. "That's what I imagined" means the pictures matched, not that every item on the gap list is confirmed.
- **Working backwards to a build plan**: architecture, assets, how far the prototype gets, and what to test first, tied to files when there is code.
- **The designer's spoken words are directions, not word-for-word specs.**

## Install

As a Claude Code plugin:

```
/plugin marketplace add 4567lizhen/playthrough-skills
/plugin install playthrough@playthrough-skills
```

Or by hand: copy the three folders under `skills/` into `~/.claude/skills/`, or into a project's `.claude/skills/` to use them in that project only.

## Asking for it

- "Do a first-session playthrough from docs/gdd.md."
- "Run it again as a tenth session."
- "I've read the playthrough and the pictures are right. Work out what we need to build."
- "The design changed. Rerun the playthrough and compare it with the last one."

The skills answer in whatever language you write in.

## License

MIT
