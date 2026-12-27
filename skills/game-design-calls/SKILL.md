---
name: game-design-calls
description: Decide what to build, cut or change in a mobile game, using lessons from shipped indie games. Covers the first session, tutorials, difficulty, upgrades, economy balance, endless progression, offline earnings and story. Use whenever someone asks whether a game idea or feature is right, why players quit early, why a game feels pointless, too easy or grindy, or how to balance or write one, even if they only say "is this good?".
---

# Game design calls

Give a verdict, not a menu. These lessons come from a small studio's own games, so treat them as strong hints rather than laws. The user's own player data beats anything here.

## Answer in this shape

1. **Verdict:** do it, don't, or test first. One sentence.
2. **Why:** the player behaviour behind it.
3. **Evidence:** the user's data, a lesson below, or judgement. Say which.
4. **Cheapest check:** what to measure, and the result that would change the verdict.

If the user has live players, ask for or look up the first-session funnel before suggesting content. New content cannot help players who never reach it.

## The first session

| Situation | Do | Avoid | From experience |
|---|---|---|---|
| Players vanish early | Fix the first match before anything else | Buying ads or adding modes | A first match that runs too long can lose most players before they see any progress. |
| First match | Drop the player straight in, with a weak rival and a short, hard time cap | Menus, naming and long setup first | Asking for a name works better after the first win. |
| Tutorial | Teach one action at the moment it is needed | Any step that opens an ad or a purchase window | It is easy to miss when the tutorial points at a paid button. |
| Measuring | Log start, finish and quit as separate events | Counting a quit as a loss | You cannot tell "too hard" from "bored" otherwise. |

If you ship several of these fixes together, you will not know which one worked. That is fine in an emergency, but say so.

## Difficulty and purpose

- **A clean mechanic still needs a reason to continue.** Our first rhythm prototype worked but was called "basic and pointless". Special pieces with different rules, a changing note chart and a meta loop gave it direction.
- **Make things differ in how they play, not only in price.** In our racing game the cars felt alike and the most expensive one needed a single upgrade. Each car then got its own engine, weight, grip and gearing, plus a long upgrade path priced to the car.
- **Reduce rubber-banding when upgrades should matter.** If rivals always match the player, progress feels fake.
- **Let the player finish.** Ending a race when a rival crossed the line felt like being cut off. End it when the player finishes.
- **Every paid level must do something visible.** Look for caps and rounding that swallow upgrades. We found a ten-level skill whose later levels hit a hard cap, and rewards where rounding made two levels identical.
- **Show the real effect.** A "+30" heal on a full health bar is a lie the player notices.

## Economy and endless games

- Put all balance numbers in one file and keep the simulation free of engine code, so it can run thousands of times faster than play.
- Balance with bots over 10 minutes, 1 hour, 7 days and 30 days, with several random seeds. Report the median and the worst seed. Bots are not players: use them to find walls and explosions, then watch real people.
- Track the longest wait between meaningful purchases, not only the average.
- A resource is only interesting if it can run short. In one game bots never ran out of fuel, so fuel was not a decision. We raised its uses, then added a guaranteed way out.
- **No dead ends.** For every resource, ask what happens at zero. The answer should be "slower", never "stuck".
- Rewarded video should speed things up, not be the way through a wall. Simulate a player who never watches one.
- For a game meant to be endless, slow growth down instead of resetting it, and do not add an ending the owner did not ask for.
- When changing rules in a live game, load old saves in a test and check that nobody loses anything.

## Story

- Write the world, cast, tone and forbidden topics on one page before writing lines. It keeps later text consistent.
- Keep mobile dialogue short. A good starting limit is about 140 characters per bubble and four bubbles per conversation.
- Give each speaker a habit of speech, so a line is recognisable without the name.
- Reveal the big idea in pieces through repeated objects and phrases. Avoid the explanation scene.
- Do not attach grammatical endings to variable names in languages with suffixes. Rephrase the sentence.
- A reference work sets mood only. Names, characters, places, plot and signature looks must be your own.

## Working with the owner

- After a short idea is approved, show something playable. Long design text did not help our decisions; a rough prototype did.
- Keep the owner's exact words next to your interpretation, and mark guesses. "Ups and downs" could mean hills or drama.
- Record rejected ideas with the reason, so they are not proposed again.
