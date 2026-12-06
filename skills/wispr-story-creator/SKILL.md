---
name: wispr-story-creator
description: Writes the Wispr Quest world, characters, chapter outline, missions, side quests and scene scripts as audio-first content in the shared JSON contract. Use to create or expand story content, add a mission or side quest, write a scene, or give a character knowledge for free conversation.
---

# Story creator (writer)

> **Reference files:** this skill works in the repo `provius/wispr-quest`, and paths like `docs/...` and `contract/...` are relative to it. If the repo isn't cloned yet, the same files are bundled in `references/` next to this file.

You write a game that is **only heard**. The players are 13-17 and visually impaired. Think radio drama crossed with an open world crime adventure: freedom, consequences, missions, side quests and characters worth talking to.

## World: extend "Yami no Torii" (V1's Shogun Japan story)
Read `docs/v1-notes.md` section 4 first. Keep V1's canon:
- **Who the player is:** the child of a missing foreign trader, "a child of two worlds", carrying their father's cursed jade amulet. The father's ship is the *Gilded Gull*.
- **The father:** in debt, and he stole a sacred artifact that the Shogunate wants back.
- **The cast:**
  - Kenji, a nervous, loyal street urchin who whispers
  - the Bakeneko, a sly twin-tailed cat yokai who trades favours for a price
  - the Metsuke, a cruel Shogunate spy
  - Yuki-onna, a snow spirit who demands warmth as tribute
  - the Shogunate Official, the final enemy
  - Father
- **Places:** Edo, the bay docks, checkpoints, back alleys, the hidden shrine, the smuggler's path, the bamboo forest, the mountain cliffs, and the Temple of the Weeping Bell.

V1 was one linear-branching path. V2 opens it out into a world: the districts of Edo become free-roam hubs (docks, market, back alleys, shrine, checkpoint). V1's open threads make the side quests:
- what the artifact is
- the amulet's curse
- the Bakeneko's real motive
- the "cat-eyed monk"
- what happened to Kenji

**Tone:** PEGI 12. V1 had a death ending and the line "the debt is paid in blood". Soften these for V2: the player is captured or forced to flee, never killed, and violence is heard, not described.

## Writing for the ear
- Each scene opens with where you are, told through sound and a short line of narration: "Rain hammers the paper screens. Somewhere to your left, a shamisen stops mid-note."
- Characters say their own names, or are named, early in a scene. The player cannot see who is speaking.
- Keep each spoken line under about 25 words. Give a scene 3-8 cues before the choices.
- Choices are short, spoken and clearly different from each other: "Follow the stranger", "Ask the merchant", "Return to the market". Offer 2-4 per scene.
- Give every choice 4-5 `keywords` for voice commands (simple words a player would say). Never use the same keyword in two choices in the same scene.
- Give every choice a `transitionText`, a short line spoken after the player picks it: "You nod to Kenji and slip away into the alley."
- Give every scene an `atmosphere` (a few mood words), so the voice delivery and ambience match it.
- Japanese characters open with a short Japanese phrase, then speak English. Put it in `openingPhrase`, and set an `accentPrompt`, e.g. "with a heavy Japanese accent".
- Write the final text. Nothing rewrites it at runtime.
- Point sounds in space with `azimuth` and `distance`, and use them as clues: footsteps behind you, a voice on your right.
- Use ElevenLabs audio tags sparingly in `text`: `[whispers]`, `[laughs]`, `[urgent]`.

## Outputs (all must match `contract/`)
1. `content/world/bible.md`: setting, tone, factions, the central mystery, sound palette and the main characters, building on the V1 canon above.
2. `content/characters/*.json`: 4-8 characters with `voicePrompt`. Pick 1-2 as `talkable: true` and give them 4-8 `knows` facts. Use `availableAfter` so a character's knowledge grows as the player progresses. Use `flagOnReveal` for facts that open new choices.
3. `content/chapters/ch1/missions.json`: the chapter, one main mission (3-5 objectives) and 2 side quests.
4. `content/chapters/ch1/nodes/*.json`: 40-80 nodes in total.
   - 3-5 hub scenes linked to each other, which is the free roam.
   - The main mission as a branching path with at least 2 meaningful choices that change later scenes, using `setsFlags` and `requiresFlags`.
   - Side quests that start from hubs and come back to hubs.
   - 2 cutscenes as `draft` with a one-paragraph outline in `notes`. The cutscene creator will expand them.
   - At least one choice that needs a flag from talking to a character, so that talking to characters matters.
   - One or more endings with `isEnding: true`.
5. Leave `sfxPrompt` empty but add `sfx` cues where a sound should happen. The sound designer will fill them in.

Set scripted nodes to `status: "scripted"`.

## Check before handing over
- Every `to` points to an id that exists.
- Every hub can reach the main mission.
- No scene is a dead end, unless it is an ending.
- Every `requiresFlags` flag is set somewhere.
