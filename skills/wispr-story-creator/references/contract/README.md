# Shared contract

Every Manus skill reads and writes the same JSON files. That way one skill can run without breaking another. Neo4j is the source of truth, and these files are the hand-off between skills.

| File | Written by | Read by |
|---|---|---|
| `content/world/bible.md` | Story creator | everyone |
| `content/characters/*.json` (`character.schema.json`) | Story creator, then Content creator adds `voiceId` | Cutscene creator, Content creator, NPC API |
| `content/chapters/ch1/missions.json` (`mission.schema.json`) | Story creator | Graph architect |
| `content/chapters/ch1/nodes/*.json` (`node-package.schema.json`) | Story creator → Cutscene creator → Mirelo sound designer → Content creator | Graph architect (imports), Game tester |

## Status: who works on a node next

| status | means | next skill |
|---|---|---|
| `draft` | outline only | Story creator / Cutscene creator |
| `scripted` | all lines written, choices wired | Mirelo sound designer |
| `sound-designed` | every SFX and ambience cue has a prompt | Content creator |
| `rendered` | every cue has an `assetId` and `url` | Graph architect (import) |
| `published` | in Neo4j and playable | Game tester |

## Rules

* Never rename an `id` once it exists. Add new nodes instead.
* A skill only fills in its own fields and leaves the rest alone.
* After writing, check each file against its schema, for example with `npx ajv-cli validate -s contract/node-package.schema.json -d "content/chapters/ch1/nodes/*.json"`.
