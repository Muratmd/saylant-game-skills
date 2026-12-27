---
name: game-audio-calls
description: Plan, make and check game sound, covering effects, music, engine loops, ambience, voice-over and mix levels, using synthesis, local AI models or voice services. Use whenever a game feels silent or cheap, sounds are too loud, loops click, someone needs music, sound effects or a trailer voice, or asks which audio tool or licence to choose.
---

# Game audio calls

Decide what the player must hear, then choose tools. A good mix of ten sounds beats fifty that fight each other.

## Answer in this shape

1. **Verdict:** which sounds to make first and how.
2. **Why** they matter to the player's actions.
3. **How it will be checked,** and by whom.
4. **Licence or cost** the owner needs to accept.

## Choosing a method

| Sound | Good first choice | Weak point |
|---|---|---|
| Clicks, rewards, countdowns | Synthesis in code | Can feel dry |
| Impacts, ambience | Local text-to-audio model | Loops need joining by hand |
| Music | Local music model or a licensed track | Generate several and choose |
| Engines | Layers at low, middle and high revs | Holding one pitch sounds artificial |
| Story or trailer voice | Voice service, or a person | Paid credits, consent and licence |
| Screams and shouts | Record a person | Generated ones were our weakest |

Check the current licence of any model or voice before release. Some have revenue limits or exclude commercial use on free plans.

## Making them

- Describe one event: what it is, what it hits and how it ends. Ask for 2 to 4 seconds and trim. One-second requests often gave only a tick.
- Say what you do not want. Our night ambience came back with insects that sounded like a buzzing fault.
- For music give style, instruments, mood, tempo and key, and ask for an instrumental.
- Make two to four versions and pick by ear.
- For voice-over, record the whole script in one take so the tone stays even, then cut on silences. Write foreign names phonetically if they are misread.
- Use a free draft voice until the script and edit are approved. Spend paid credits last.

## Loops and layers

- Generated loops are rarely seamless. Crossfade the end into the start and listen across the join.
- Keep very short loops uncompressed. Some codecs add padding that creates a gap.
- For engines, crossfade recordings made at different revs, pitch each by current over recorded revs, and keep them in phase.
- Vary pitch slightly on repeated effects and set a minimum gap between triggers.

## Mix

- Start music low. Ours was far too loud at first.
- Lower the music briefly under long win and lose stings.
- Leave headroom for several sounds at once.
- Listen on a phone speaker. Deep bass disappears there, so key sounds need some midrange.
- Offer separate music and effects controls.

## Checking honestly

You may not be able to hear. If so, say it. Measuring peaks, silence and loop joins finds faults but does not prove a sound is good. A model that accepts audio can give a second opinion, and a person should listen on a phone before release. Report which of these actually happened.
