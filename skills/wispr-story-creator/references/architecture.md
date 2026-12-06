# Wispr Quest V2 - Architecture

An audio-first, open world adventure for visually impaired 13-17 year olds. The player wears headphones and plays in a web browser using the keyboard or voice. There is nothing to see. Everything they need comes through sound.

The story graph in Neo4j is the **rails**. Every move the player makes is a step along an edge in that graph, and the graph decides what can happen next.

## The pieces

```mermaid
flowchart LR
  subgraph Player["Player (browser, headphones)"]
    UI["Web app<br/>keyboard + voice commands"]
    AE["Audio engine<br/>Web Audio HRTF 3D sound<br/>preloads next scenes"]
  end

  subgraph Firebase
    H["Hosting<br/>web app + admin"]
    F["Functions<br/>play API, NPC API, admin API"]
    FS[("Firestore<br/>player saves, job status")]
    CS[("Cloud Storage<br/>MP3 audio, long cache")]
  end

  N[("Neo4j<br/>story graph = the rails")]
  EL["ElevenLabs<br/>voices, dialogue,<br/>live NPC speech"]
  MI["Mirelo<br/>sound effects + ambience"]

  subgraph Manus["Manus skills (build time)"]
    S1["Graph architect"]
    S2["Story creator"]
    S3["Cutscene creator"]
    S4["Mirelo sound designer"]
    S5["Content creator"]
    S6["Website builder"]
    S7["Game tester"]
  end

  UI --> F
  AE --> CS
  F --> N
  F --> FS
  F --> EL
  H --> UI
  S2 --> S3 --> S4 --> S5
  S5 --> EL
  S4 --> MI
  S5 --> CS
  S5 --> N
  S1 --> N
  S7 --> N
  S6 --> H
```

## How a move works (runtime)

1. The player presses a number key or says "go to the market".
2. The web app sends `POST /api/play/choose { choiceId }` to a Firebase Function.
3. The Function loads the player's save from Firestore (current node and flags).
4. The Function asks Neo4j whether that edge is allowed. The edge must start at the current node, and the player must have every flag it requires.
5. It moves the player, applies the edge's `setsFlags`, and saves to Firestore.
6. It returns the new node's audio cues, its choices and the audio URLs of every node one step ahead.
7. The audio engine plays the scene in 3D and downloads the next scenes in the background, so the next move starts instantly.

This makes the Neo4j calls on the play path short and predictable. On demo day, set the Functions to `minInstances: 1` so the first request isn't slow.

**Fallback:** the web app keeps the last response in local storage. If a call fails, the player can repeat the scene and retry instead of being stuck.

## API (Firebase Functions)

| Endpoint | Purpose |
|---|---|
| `POST /api/play/start` | New game or resume. Returns the current node package. |
| `POST /api/play/choose` | Follow a choice edge. Returns the next node package plus preload list. |
| `GET /api/play/state` | Current missions, objectives and known facts, for "where am I / what am I doing" voice prompts. |
| `POST /api/npc/session` | Starts a free conversation with a character. Builds their knowledge for this moment in the run (see graph schema). |
| `GET /api/admin/graph` | Nodes and edges for the admin graph view. |
| `POST /api/admin/node` | Create or edit a node. |
| `POST /api/admin/render` | Generate audio for a node (ElevenLabs or Mirelo), then store it and link it. |

API keys for ElevenLabs, Mirelo and Neo4j are kept in Firebase secrets. The browser never sees them.

## Where things run

| Service | Location |
|---|---|
| Firebase project | `wispr-quest-v2` (Blaze plan) |
| Firestore, Storage, Functions | `europe-west2` (London) |
| Neo4j | AuraDB Free instance `d89be354`, database `d89be354`. Each query takes about 0.14 s, tested on 4 December. |

## Data

| Store | Holds | Notes |
|---|---|---|
| Neo4j | Chapters, scenes, cutscenes, missions, objectives, characters, facts, audio links | The source of truth for the story. See `graph-schema.md`. |
| Firestore `players/{uid}` | `currentNodeId`, `visited[]`, `flags[]`, `revealedFacts[]`, `missions{}`, `updatedAt` | Anonymous Firebase Auth gives each player a uid with no sign-up. |
| Firestore `jobs/{id}` | Audio generation status for the admin UI | |
| Cloud Storage | `audio/{nodeId}/{assetId}-{hash}.mp3` | Filenames include a content hash, so they never change and can be cached forever. |

### Is Firebase Storage good enough as the audio CDN?

Yes, for this game. Files are served from Google's edge network. If they are uploaded with `Cache-Control: public, max-age=31536000, immutable`, browsers and edges cache them, and preloading one step ahead hides most delay.

A rough size check: 60 nodes with about 1 minute of voice each, at 64 kbps, comes to about 30 MB in total, and less than 1 MB per scene.

Two alternatives:

* **Firebase Hosting static files:** a true global CDN, but every audio change needs a redeploy. Good for a frozen final build.
* **Cloudflare R2:** no download (egress) charges, which is worth it at scale. Not needed for Sunday.

## Audio

| Type | Source | Format |
|---|---|---|
| Narration and single lines | ElevenLabs text-to-speech, one designed voice per character | MP3 mono, `mp3_44100_64` |
| Cutscenes | ElevenLabs text-to-dialogue (several speakers in one render) | MP3 mono, 64 kbps |
| Sound effects | Mirelo text-to-SFX, `sfx-2.0`, requested as WAV | MP3 mono, 96 kbps, trimmed |
| Ambience beds | Mirelo `sfx-1.6` with native seamless loop, requested as WAV | MP3 stereo, 96 kbps. The engine crossfades two copies to hide MP3's tiny end gaps |
| Live NPC speech | ElevenLabs, streamed live | Not stored |

* **Loudness:** every file is normalised to about -16 LUFS with `ffmpeg loudnorm`, so there are no sudden jumps between voices and effects. This matters more when you can't see.
* **3D sound:** each audio cue in a scene has a position (`azimuth` from -180 to 180 degrees, `distance` from 0 to 10). The engine uses a `PannerNode` with `panningModel: "HRTF"`, so a character on your left sounds like they are on your left.
* **Scene mix:** the ambience loop plays underneath. Voice lines and sound effects play in order on top, at their positions.

## Controls (no visuals needed)

| Key | Voice | Action |
|---|---|---|
| 1-9 | say the choice ("the market") | pick a choice |
| R | "repeat" | repeat the scene |
| C | "choices" | read the choices again |
| M | "mission" | current objective |
| T | "talk to Hana" | start an NPC conversation |
| Esc | "stop" | end the conversation or pause |
| Space | - | hold to talk (the same as V1) |
| S | "skip" | skip the current line |
| H | "help" / "where am I" | say where you are, your objective and the keys |

* **Safari:** keep V1's pattern of one shared `AudioContext`, unlocked by the first key press or tap, so Safari doesn't block later clips.
* **Voice commands:** the browser's Web Speech API (works best in Chrome) turns speech into text. The text is matched to a choice by its label and keywords. If nothing matches, the game says so and reads the choices again.
* **Screen readers:** menus use ARIA live regions, so VoiceOver and NVDA still work for the parts of the page that are text.

## Talking to characters (NPC showcase)

The player can talk freely to 1-2 characters to get information out of them.

* What a character knows is limited by the graph. They only know the facts linked to them, and only those unlocked by scenes the player has already reached.
* When a conversation starts, `/api/npc/session` builds the character's persona and the facts they know right now, and starts a live voice conversation.
* **Recommended way to run it:** ElevenLabs Agents, one agent per character, with the prompt overridden for each conversation. It handles listening, thinking and speaking with little delay, and it's already in your subscription. The alternative is your own speech-to-text, an LLM call and streamed text-to-speech in a Function. That's more control and more work.
* When a character reveals a fact that has `flagOnReveal`, that flag is added to the player's save. This can open new choices, so getting information from a character actually moves the story on.

## Admin (authoring view)

The admin is a page in the same web app, behind Google sign-in:

* **Graph view:** an interactive network, for example with `vis-network` or `neovis.js`, coloured by node type.
* **Node editor:** edit a node's script, audio cues and choices.
* **Audio buttons:** "generate voice", "generate SFX", "generate cutscene". Each one calls `/api/admin/render`.

**If the admin isn't ready by the demo:** Neo4j Browser or Explore (Bloom) still shows the graph, which covers the "authoring view" part of the demo.

## Lessons from V1

See `docs/v1-notes.md` for the full review. What it changes in V2:

* **Audio is made before the game is played,** never while playing. V1's biggest delay and cost came from generating speech on first play.
* **No AI rewrite of the narration at runtime.** Writers write the final text. In V1 the rewrite step fought the written audio and caused cache misses.
* **One source of truth.** V1 stored story text in code, overrides and the database. In V2 the graph is the only story source.
* **A manifest instead of bucket listing.** The client never lists Storage, it reads the URLs from the graph or a manifest.
* **Ambience and mixing are new.** V1 never built loops, fades or ducking, and an audio-only open world needs them.
* **Flags drive the story.** V1 recorded `consequence` flags but never used them. In V2 flags gate which choices are offered.

## Scope for Sunday

**In:**

* one chapter
* 40-80 nodes
* a main mission and 2 side quests
* 2 cutscenes
* 1-2 characters you can talk to
* 3D audio
* keyboard and voice controls
* saved progress
* the admin graph view

**Backlog:**

* in-game clock and day/night
* location nodes with their own ambience
* dynamic music and ducking
* gamepad and haptics
* replaying a player's path through the graph
