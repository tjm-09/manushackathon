# V1 notes for V2

Review of `benkamara/wispr-quest` (V1, read-only, `main` at 01c91c1). No keys or secrets are included. Config locations are named, values are not.

## 1. Overview

**What V1 is:** a web "interactive audiobook" - a choose-your-own-adventure where every scene is narrated by ElevenLabs, sound effects play inline, and the player picks by voice (Web Speech API), keyboard or tap. It has 6 built-in stories. One of them is the Shogun-era Japan story "Yami no Torii".

**Stack**
- pnpm monorepo, Node 24, TypeScript 5
- Next.js 16 (App Router), React 19, Tailwind v4, shadcn/Radix, zustand (with `persist`)
- Supabase: Postgres + RLS, anonymous auth, Storage buckets
- ElevenLabs: TTS (`eleven_v3`) and Sound Generation
- Vercel AI SDK `ai` v6 with `openai/gpt-5-mini` through the AI Gateway, for narration "enhancement", choice prompts and the story creator
- Vitest + a11y test (`components/adventure/__tests__/a11y.test.tsx`)

**Deploy**
- Production: Render (`render.yaml`, `main` branch, free plan) at wispr.quest
- Staging: Miget (`staging` branch plus per-PR previews). It shares the prod Supabase project but has no service-role key, so it can play cached audio but can't generate new audio.
- CI: `.github/workflows/ci.yml` (install + build)
- Built originally on Replit (`.replit`, `replit.md`, `scripts/sync-to-github.sh`). `artifacts/wispr-quest/vercel.json` is a leftover.
- `artifacts/api-server` is an unused Express template. Ignore it, and ignore `lib/api-*` and `lib/db` too.

**Config (names only):** `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `ELEVENLABS_API_KEY`, `ADMIN_EMAILS`, `NEXT_PUBLIC_SITE_URL`. They live in Render/Miget env and Replit Secrets. They are documented in `replit.md` and `render.yaml` (`sync: false`).

**Key files** (all under `artifacts/wispr-quest/`)
- `app/api/tts/route.ts` - ElevenLabs TTS, caching, timestamps, fallbacks
- `app/api/sfx/route.ts` - ElevenLabs sound generation and caching
- `app/api/tts/audio/[hash]/route.ts`, `app/api/sfx/audio/[hash]/route.ts` - 302 redirect to the Supabase CDN
- `lib/scene-player.ts` - the playback orchestrator (narration, character voices, SFX, cutscenes, prefetch)
- `lib/narration-text.ts` - the `[[sfx:]]` / `[[char:]]` / `[tag]` markup parser
- `lib/character-voices.ts` - per-character voice + accent prompt
- `lib/tts-alignment.ts` - word timings from ElevenLabs alignment
- `lib/audio-context.ts` - Safari autoplay unlock
- `lib/types.ts` - Story / StoryNode / Choice / Cutscene types
- `lib/stories/*.ts` - built-in stories (`yami-no-torii.ts` is the Japan one, `_template.ts` is the authoring guide)
- `lib/choice-matcher.ts` - voice-to-choice keyword scoring
- `hooks/use-speech.ts` - speech recognition and speaking state
- `components/adventure/adventure-player.tsx` - the game loop UI (about 1,080 lines)
- `lib/store.ts`, `hooks/use-progress-sync.ts` - game state and saves
- `supabase/migrations/*.sql` - schema

## 2. ElevenLabs integration

**Endpoints**
- `POST https://api.elevenlabs.io/v1/text-to-speech/{voiceId}/with-timestamps` is the main path. It returns JSON with `audio_base64` plus character `alignment`.
- `POST .../v1/text-to-speech/{voiceId}` (plain MP3) is the fallback if with-timestamps fails.
- `POST .../v1/text-to-speech/{voiceId}/stream` is a legacy path for `Accept: audio/mpeg`, with no cache. It's the only streaming path, and the game doesn't use it.
- `POST .../v1/sound-generation` makes SFX. It sends `text`, `duration_seconds` (0.5-22, or auto) and `prompt_influence` (default 0.3).
- `GET .../v1/voices` lists voices, filtered to v3-capable ones. If the key lacks `voices_read`, it falls back to the curated presets in `lib/elevenlabs-presets.ts`.
- Auth uses the `xi-api-key` header, server-side only.

**Model and settings:** default model `eleven_v3` (needed for audio tags like `[whispers]`, `[sighs]`, `[laughs]`, `[angry]`, `[nervous]`, `[purrs]`). The defaults are `stability 0.5`, `similarity_boost 0.75`, `style 0.5`, `use_speaker_boost true`. On non-v3 models the tags are stripped.

**Voices:** the default narrator is premade "Adam" (`pNInz6obpgDQGcFmaJgB`). The presets are standard premade library voices (Adam, Rachel, Bella, Antoni, Josh, Nicole "whisper", Paul "authoritative", Thomas, etc.). Per-story narrators and character voices are set by an admin in the DB (`story_narrators`), not in code. In code, the Japan story's cutscene voice ids are placeholders (`REPLACE_WITH_OFFICIAL_VOICE_ID`, `REPLACE_WITH_FATHER_VOICE_ID`). The scene player treats any `REPLACE_WITH_*` id as unset and uses the narrator's voice instead.

**Output:** MP3 (`audio/mpeg`), default ElevenLabs format (no `output_format` param set).

**Streaming:** no. Each narration chunk is generated whole, uploaded to Storage and then played by URL. To hide latency, the player prefetches the next chunk while the current one plays.

**Caching (worth reusing):** the cache key is sha256 of normalised text + voice + model + settings, cut to 20 hex characters. Files go to `audio-cache/tts/<hash>.mp3` plus a `<hash>.words.json` sidecar, and SFX to `audio-cache/sfx/<hash>.mp3`. A clip only counts as cached when both the audio and its words file exist, so old clips heal themselves.

```ts
function hashFor({ text, voiceId, modelId, stability, similarityBoost, style }) {
  const t = text.replace(/\s+/g, ' ').trim().toLowerCase()
  const key = [t, `v=${voiceId}`, `m=${modelId}`, `s=${stability.toFixed(2)}`,
               `sb=${similarityBoost.toFixed(2)}`, `st=${style.toFixed(2)}`].join('|')
  return createHash('sha256').update(key).digest('hex').slice(0, 20)
}
```

**Error handling (worth reusing):**
- with-timestamps fails, so it tries plain TTS. If both fail, it returns 502.
- Storage upload fails, so it returns the audio inline as a `data:audio/mpeg;base64` URL and playback still works.
- A cache lookup error means it generates fresh.
- Client: `lib/retry.ts` (`withRetry`, exponential backoff, AbortSignal-aware) wraps TTS and SFX fetches.
- Empty audio buffers are treated as errors.

**Word timing (reuse for captions or debugging):** `lib/tts-alignment.ts` `wordsFromAlignment()` groups the character alignment into words and drops `[tag]` tokens.

**Accent trick:** `withAccentPrompt(text, "with a heavy Japanese accent")` puts `[with a heavy Japanese accent]` in front of a character's line. It exists because some English voices drifted into Scottish or Irish accents for Japanese characters.

## 3. Audio playback and game loop

**Scene flow** (`adventure-player.tsx` + `scene-player.ts`)
1. On entering a node, it calls `/api/enhance-narration`. GPT-5-mini rewrites the prose and writes a "DM-style" choice prompt. The rewrite is skipped if the text has `[[sfx:]]`/`[[char:]]` markers, and authored `choicePrompt` always wins.
2. It builds one playback program: the previous choice's `transitionText`, then the scene text, then the choice prompt (authored, AI or `generateFallbackPrompt`, e.g. "Do you X? Or do you Y?").
3. `splitNarrationForPlayback` cuts the text at markers into `text`, `char` and `sfx` segments. Each text or char chunk is one TTS request (so no gaps mid-sentence). Char chunks use the character's voice and accent. SFX play inline at volume 0.8.
4. `Cutscene` (`before`, `after` or `instead`) is a list of `dialogue`, `narration`, `sfx` and `pause` lines. Recent commits folded most "instead" cutscenes back into inline `[[char:]]` narration, because inline was simpler to author and keep in sync.
5. After playback, choices and the mic appear. They are hidden while narration plays.

**Input**
- Voice: Web Speech API (`continuous=false`, `interimResults=true`, `en-US`). `matchChoice` scores the transcript against each choice's `keywords` (exact word +10, substring +5, then fuzzy).
- Keyboard: Space toggles the mic globally (ignored while a form control has focus or narration is playing). Arrow Up/Down + Enter on choice cards.
- Tap or click on choice cards. Mute, retry audio and restart sit in a `role="toolbar"`.

**Accessibility**
- `aria-live="polite"` regions announce the current spoken line and scene changes. The mic status is live too.
- Choice buttons have labels like "1. Approach the guards. Say: approach or guards".
- Overlays trap focus and close on Escape (`hooks/use-overlay-focus.ts`).
- Only the line being spoken is shown, with word-level highlighting.
- `lib/audio-context.ts` keeps one shared AudioContext and resumes it in a user gesture, so Safari autoplay doesn't block later clips. Tap-anywhere-to-unlock recovers if it does.
- There's no ambient or looped audio layer at all (on purpose, see the note at the top of `lib/types.ts`).

## 4. Story content - Shogun Japan

**"Yami no Torii"** (`lib/stories/yami-no-torii.ts`, about 30 nodes, author credit "Manus AI"). An earlier draft is `attached_assets/foreign-trader-mystery_*.ts` ("The Missing Merchant of Edo").

> "As the child of a missing foreign trader, you must navigate the oppressive Shogunate and whimsical yokai to find your father."

**Setting:** Edo, the bay docks, Shogunate checkpoints, back alleys and a hidden shrine, a smuggler's path, bamboo forest, mountain cliffs, a cave, and the Temple of the Weeping Bell (perimeter, roof, gates, inner sanctum). The player is "a child of two worlds" ("half-blood" to the enemies) who carries a **cursed jade amulet** from their father. The father's ship is the *Gilded Gull*.

**Characters** (from `characters` in the story file)
- **Kenji** - "a street-smart urchin who runs errands for your father". Nervous and loyal, he whispers.
- **Bakeneko** - "a sly, purring cat yokai who trades favours for a price", with twin tails. It wants the amulet in exchange for hidden paths.
- **Metsuke** - "a cruel Shogunate spy who taunts with stolen trinkets".
- **Yuki-onna** - "a whispering snow spirit who demands warmth as tribute".
- **Shogunate Official** - "a cold enforcer of the Shogun's will", the final boss.
- **Father** - "desperate to protect you from his own debts". He stole a sacred artifact.

The voice notes in V1: Japanese characters open with a short Japanese phrase and then English (e.g. Kenji `[whispers] "ごめんなさい, He didn't come back from the mountain shrine,"`, Yuki-onna `"よそ者よ... You carry the warmth of a foreign land."`). Accent prompts are set per character in admin. Actual voice ids for the Japan story live in the DB (`story_narrators.character_voices`), not in the repo.

**Plot:** the docks lead either to the guards (bribe or sneak) or to following Kenji to the shrine, where you get a charcoal silk map and meet the Bakeneko's deal. From there you climb the mountain, through the bamboo forest (Yuki-onna, where you can use the amulet or flee) or the cliff (a Metsuke patrol: fight, hide or eavesdrop). The paths meet at the temple (roof, side gate or knock), then the inner sanctum, a rescue attempt and the confrontation cutscene ("The debt is paid in blood.").

**Endings**
- *Reunited* (good) - by skill
- *The Burden of Truth* (good) - by the amulet. Father confesses the theft, and the child "realis[es] that the world - and your father - is flawed".
- *Shadows Remain* (neutral) - escape, and the mystery stays open
- *A Noble Sacrifice* (bad) - the player dies shielding Father

**Open threads for V2 to extend:** what the artifact is and why the Shogun wants it, the amulet's curse, the Bakeneko's real motive, the "cat-eyed monk", Kenji's fate, and the post-*Shadows Remain* chase. These are natural hooks for an open world.

**Reusable authoring conventions:** `transitionText` on every choice ("You nod to Kenji, slipping away..."), an `atmosphere` mood string on every node, 4-5 voice `keywords` per choice, and `consequence` flags (`trusted_kenji`, `bribed_guards`, `used_amulet_power`). V1 records these flags but never uses them for logic, which makes them a ready-made start for V2 state. `lib/stories/_template.ts` is a detailed authoring guide.

## 5. Data model

- **Story** = `{ id, title, description, theme, startNodeId, characters?, nodes: StoryNode[] }`
- **StoryNode** = `{ id, title, text (with markup), atmosphere?, choicePrompt?, cutscene?, choices[], isEnding?, endingType? }`
- **Choice** = `{ id, text, targetNodeId, keywords[], consequence?, transitionText? }`
- It's a plain directed graph in TypeScript files. There's no node-level state, inventory or conditions. Movement is `currentNodeId = choice.targetNodeId`.
- **Runtime state** (`lib/store.ts`, zustand + localStorage persist): `currentStory`, `currentNodeId`, `history: {nodeId, choiceId, timestamp, enhancedNarration?}[]`.
- **Saves:** the Supabase `story_progress (user_id, story_id) -> current_node_id, history jsonb`, with RLS so each user sees only their own rows. It syncs every 2.5 s. Identity is a persistent anonymous Supabase user (the email login was removed in #56). The start screen offers Continue or Start Over.
- **Admin layer:** `story_narrators` (allowed voices, default voice, `character_voices` jsonb) and story overrides as JSON in the private `story-overrides` bucket, layered over the code with revision history. `custom_stories` holds user-made stories (jsonb).
- **Buckets:** `audio-cache` (public), `story-covers` (public), `story-overrides` (private), `story-suggestions` (private).

## 6. Lessons and pitfalls

- **Generating audio during play is the biggest latency and cost risk.** The first play of any line waits for ElevenLabs v3 with-timestamps plus a Storage upload. Prefetch only hides the gap once the first clip is playing. AI enhancement makes it worse: each fresh rewrite is new text, so it's a cache miss.
- **AI-rewritten narration fights authored audio.** V1 had to skip enhancement for any scene with markers, and add `resolveNarrationText` so what's spoken and what's shown match. This shows the rewrite step isn't worth it.
- **Cache key includes voice and settings.** Changing one voice or slider in admin silently makes every clip for it uncached again, so you pay again.
- **Cache check lists the bucket** (`storage.list` with `search`) on every request, which is slow. A deterministic path with a HEAD/CDN check, or a manifest, is better.
- **Placeholder voice ids** in code (`REPLACE_WITH_*`) used to break whole scenes, until a guard was added.
- **Accent drift** on English voices for Japanese characters needed accent prompts.
- **Story text lives in code plus overrides plus the DB.** There are three sources of truth, and override saves have silently dropped fields before (fix 9da371c).
- **Speech recognition** is Chrome/Safari only, `en-US` only, and keyword matching is brittle (only the `\b` word check and simple fuzzy). Space-to-talk is good, but there's no "repeat", "help" or "where am I" voice command.
- **Safari autoplay** needs the AudioContext unlock pattern. Keep it.
- **No background or ambient audio** was ever built. Mixing (loop, duck, fade) is still undone.
- **Staging can't generate audio** (no service-role key), on purpose.
- **Unused parts:** `artifacts/api-server`, `lib/db`, `lib/api-*`, `vercel.json`, the creator page. The `story-overrides.ts` comments still mention Vercel Blob.
- The `consequence` flags are written but never read, so V1 has no state-driven branching.

## 7. Recommendations for each V2 skill

**graph-architect (Neo4j)**
- Map `Story`/`StoryNode`/`Choice` to `(:Location)`/`(:Scene)` nodes and `[:CHOICE {keywords, transitionText}]` edges.
- Turn V1's `consequence` strings into real flags or items (`HAS_AMULET`, `TRUSTED_KENJI`) that gate edges.
- Use V1 node ids as stable keys, so audio hashes and saves line up.
- Model locations separately from scenes for open-world movement (docks, alleys, shrine, mountain path, bamboo forest, cliff, temple).
- Avoid V1's three sources of truth. The graph is the only story source.

**story-creator**
- Extend Yami no Torii canon: keep the jade amulet, the stolen artifact, Father's debt and the "child of two worlds" theme.
- Use the open threads in section 4 as side quests.
- Keep `atmosphere`, `transitionText` and 4-5 spoken keywords per choice.
- Write the final text, so there's no runtime AI rewrite.
- Keep it right for ages 13-17. V1 has a death ending and "debt paid in blood", so make that tone a deliberate choice.

**cutscene-creator**
- Reuse the `CutsceneLine` shape (`dialogue`, `narration`, `sfx`, `pause` with `pauseMs`) or inline `[[char: Name]]...[[/char]]` + `[[sfx: ...]]` markup.
- Use v3 tags (`[whispers]`, `[sighs]`, `[laughs]`, `[angry]`, `[nervous]`) sparingly.
- Keep the "short Japanese phrase, then English" opener for the Japanese cast.
- Never ship `REPLACE_WITH_*` voice ids. Resolve real voices from one character to voice map (voiceId + accentPrompt).

**mirelo-sound-designer**
- V1's SFX prompts work well as a style guide ("katana being drawn slowly from a lacquered scabbard", "gentle waves lapping against wooden pilings", "ice slowly forming and cracking in a forest clearing").
- Build the ambience/loop/duck layer that V1 never had. It matters a lot for audio-only navigation.
- Pre-render everything and store it by deterministic path in Firebase Storage.

**content-creator (ElevenLabs voice pipeline)**
- Port the `/tts` logic, but run it **offline as a build step**: walk the graph, hash each line, skip existing files, and upload MP3 + words.json to Firebase Storage.
- Keep `eleven_v3`, the hash scheme, the with-timestamps then plain fallback, `withRetry`, and the accent prompt.
- Freeze voice and settings before the bulk render, because changing them invalidates the cache.
- Keep the key in Firebase Functions secrets only.
- Write a manifest (`nodeId -> [clip urls]`) so the client never lists buckets.

**website-builder (Firebase Hosting + Functions)**
- Reuse `lib/audio-context.ts` (Safari unlock), the prefetch-next-clip pattern in `scene-player.ts`, the aria-live "now speaking" region, Space-to-talk, and numbered choice labels.
- Add voice and keyboard commands for repeat, help, where-am-I and inventory.
- Saves: copy `story_progress` (user + story -> node, history, flags) to Firestore with anonymous Firebase Auth, keyed per user.
- Drop the Express template, the runtime GPT enhancement and the admin override layer.

**game-tester**
- Graph checks: every edge has a target, every node is reachable, there's no dead end without `isEnding`, and keywords aren't shared between choices in the same scene (V1 has `lib/story-validator.ts` to borrow from).
- Audio checks: every line has a cached clip in the manifest, with no placeholder voice ids.
- Run the playthrough on Safari (autoplay) and on Chrome with voice input.
- Screen-reader pass with NVDA/VoiceOver, and port V1's `a11y.test.tsx`.
- Time how long the first clip takes to start on a cold load.

- Makelele
