# Wispr Quest V2 - Graph schema (Neo4j)

The graph is the rails. A player is always on one `Scene` or `Cutscene` node, and can only leave along an edge that the graph allows.

## Node types

You chose Chapter, Scene, Cutscene, Mission and Objective. I've added three more types that the game needs. They are marked *added* below.

| Label | Key properties | Purpose |
|---|---|---|
| `Chapter` | `id`, `title`, `order`, `synopsis` | The main storyline. |
| `Scene` | `id`, `title`, `kind` (`hub` / `scene`), `summary`, `atmosphere`, `status` | A playable moment. A `hub` scene is a free-roam place (a district or the market) with many exits. |
| `Cutscene` | `id`, `title`, `summary`, `status` | An audio drama the player listens to without making choices. |
| `Mission` | `id`, `title`, `type` (`main` / `side`), `briefing` | Main missions and side quests. |
| `Objective` | `id`, `text`, `order` | One step of a mission. |
| `Character` *added* | `id`, `name`, `role`, `persona`, `voicePrompt`, `voiceId`, `talkable` | Needed for voices and for talking to characters. |
| `Fact` *added* | `id`, `text`, `flagOnReveal` | Something a character can tell the player. |
| `AudioAsset` *added* | `id`, `kind` (`vo` / `dialogue` / `sfx` / `ambience`), `url`, `durationMs`, `bytes`, `hash`, `provider`, `prompt`, `status` | One audio file. |

`status` on a scene or cutscene moves through: `draft` → `scripted` → `sound-designed` → `rendered` → `published`.

## Relationships

```
(:Chapter)-[:NEXT_CHAPTER]->(:Chapter)
(:Chapter)-[:STARTS_AT]->(:Scene)
(:Scene|Cutscene)-[:IN_CHAPTER]->(:Chapter)

(:Scene)-[:CHOICE {id, label, keywords, transitionText, requiresFlags, setsFlags, order}]->(:Scene|Cutscene)
(:Cutscene)-[:THEN {setsFlags}]->(:Scene)

(:Mission)-[:PART_OF]->(:Chapter)
(:Mission)-[:STARTS_AT]->(:Scene)
(:Mission)-[:HAS_OBJECTIVE]->(:Objective)
(:Objective)-[:COMPLETED_BY]->(:Scene|Cutscene)

(:Character)-[:APPEARS_IN]->(:Scene|Cutscene)
(:Character)-[:KNOWS]->(:Fact)
(:Fact)-[:AVAILABLE_AFTER]->(:Scene|Cutscene)

(:Scene|Cutscene)-[:HAS_AUDIO {role, order, azimuth, distance, loop}]->(:AudioAsset)
```

`role` is one of `ambience`, `line` or `sfx`. `order` is the playback sequence within the scene.

### Rules

* **Choices with conditions:** a choice is offered only if the player has every flag in `requiresFlags`. Taking it adds `setsFlags` to the player's flags.
* **Free roam:** a hub scene has choices to other hubs and to mission start scenes, plus a choice back to itself. That gives the player an open world while the graph still controls what is possible.
* **What a character knows:** a character can share a fact only if they `KNOWS` it and the player has visited its `AVAILABLE_AFTER` node, or the fact has no `AVAILABLE_AFTER`.
* **Missions:** an objective is complete when the player visits its `COMPLETED_BY` node. A mission is complete when all its objectives are.

## Constraints

```cypher
CREATE CONSTRAINT chapter_id IF NOT EXISTS FOR (n:Chapter) REQUIRE n.id IS UNIQUE;
CREATE CONSTRAINT scene_id IF NOT EXISTS FOR (n:Scene) REQUIRE n.id IS UNIQUE;
CREATE CONSTRAINT cutscene_id IF NOT EXISTS FOR (n:Cutscene) REQUIRE n.id IS UNIQUE;
CREATE CONSTRAINT mission_id IF NOT EXISTS FOR (n:Mission) REQUIRE n.id IS UNIQUE;
CREATE CONSTRAINT objective_id IF NOT EXISTS FOR (n:Objective) REQUIRE n.id IS UNIQUE;
CREATE CONSTRAINT character_id IF NOT EXISTS FOR (n:Character) REQUIRE n.id IS UNIQUE;
CREATE CONSTRAINT fact_id IF NOT EXISTS FOR (n:Fact) REQUIRE n.id IS UNIQUE;
CREATE CONSTRAINT audio_id IF NOT EXISTS FOR (n:AudioAsset) REQUIRE n.id IS UNIQUE;
```

**ID format:** use readable slugs with a type prefix, for example `ch1`, `sc-ch1-market`, `cs-ch1-opening`, `ms-ch1-main`, `ob-ch1-main-1`, `chr-hana`, `fact-hana-ledger` and `aud-sc-ch1-market-line-03`.

## Core queries

### Rails: where can the player go now?

`$flags` is the player's flag list from Firestore.

```cypher
MATCH (cur {id: $nodeId})
OPTIONAL MATCH (cur)-[c:CHOICE|THEN]->(next)
WHERE all(f IN coalesce(c.requiresFlags, []) WHERE f IN $flags)
OPTIONAL MATCH (cur)-[a:HAS_AUDIO]->(asset:AudioAsset)
WITH cur, collect(DISTINCT {choice: c{.*, type: type(c)}, to: next.id, toTitle: next.title}) AS choices,
     collect(DISTINCT asset{.*, role: a.role, order: a.order, azimuth: a.azimuth, distance: a.distance, loop: a.loop}) AS audio
RETURN cur{.*, labels: labels(cur)} AS node, choices, audio
```

### Preload: audio one step ahead

```cypher
MATCH (cur {id: $nodeId})-[:CHOICE|THEN]->(next)-[:HAS_AUDIO]->(asset:AudioAsset)
RETURN DISTINCT asset.url AS url
```

### What a character can say right now

`$visited` is the list of node ids the player has visited.

```cypher
MATCH (ch:Character {id: $characterId})-[:KNOWS]->(f:Fact)
OPTIONAL MATCH (f)-[:AVAILABLE_AFTER]->(gate)
WITH ch, f, gate
WHERE gate IS NULL OR gate.id IN $visited
RETURN ch{.*} AS character, collect(f{.*}) AS facts
```

## Checks for the game tester

* **Unreachable nodes:** no path from `ch1`'s `STARTS_AT` node.

  ```cypher
  MATCH (start:Scene)<-[:STARTS_AT]-(:Chapter {id:'ch1'})
  MATCH (n) WHERE (n:Scene OR n:Cutscene) AND NOT (start)-[:CHOICE|THEN*0..]->(n)
  RETURN n.id
  ```

* **Dead ends:** a scene with no way out that isn't marked `isEnding: true`.

  ```cypher
  MATCH (n) WHERE (n:Scene OR n:Cutscene) AND NOT (n)-[:CHOICE|THEN]->() AND NOT coalesce(n.isEnding,false)
  RETURN n.id
  ```

* **Missing audio:** a node with no `line` audio, or with assets not yet `rendered`.

  ```cypher
  MATCH (n) WHERE (n:Scene OR n:Cutscene) AND NOT (n)-[:HAS_AUDIO {role:'line'}]->()
  RETURN n.id
  ```

* **Locked flags:** a choice needs a flag that no edge or fact ever sets.
* **Cutscene exits:** every cutscene has exactly one `THEN`.
* **Shared keywords:** no keyword is shared by two choices in the same scene. If one is, voice commands can pick the wrong choice.
* **Placeholder voices:** no character has an empty or placeholder `voiceId`, e.g. one starting `REPLACE_WITH_`. A V1 lesson.
