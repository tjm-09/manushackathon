# Ashes of the Hollowdeep — Chapter 1 Walkthrough

![The City of Cairn](hollowdeep-walkthrough-poster.jpg)

A full, good-ending playthrough of the HTML storyline reader: **9 min 13 s**, 1280×820, 30 fps, with ElevenLabs scene narration and Mirelo sound cues mixed in.

**Watch / download:** [hollowdeep-walkthrough-full.mp4](https://files.manuscdn.com/user_upload_by_module/session_file/310519664125204594/ljDLDFkuFbQBBDDm.mp4)

The same file is stored in this repository as [hollowdeep-walkthrough-full.mp4](hollowdeep-walkthrough-full.mp4).

## What the run shows

- The title screen and the narrator prologue, **The City of Cairn** (7 cues, 83 s).
- The opening cutscene, **The Descent** (6 cues, 61 s).
- The collapse, the cough, the old haulage tunnel and the market.
- Pell the smuggler, the rope trade, and Toma's offer to guide Kuro down.
- The Gallery, the echo door, and the Drowned Stair.
- The works lift, the vein riddle, the final ultimatum, and the good ending, **The Long Way Up**.

The route is the 28-step good-ending path. It needs both `pell_rope` and `suzu_trusts_you` for the final "Send Suzu up on Pell's rope" choice.

## Sound in the video

The chapter is scored with a **19-sound Mirelo library** and **61 tagged cues across 50 nodes**:

- cave: drip, rockfall, water lap, steam, machinery, crystal hum, crystal shatter
- people: cough, groan, laugh, whisper, weeping, scream
- action: crack, board crack, thud, splash, knocks, door, bell

When a tagged line appears, the matching sound fires and a small `♪ label` toast appears in the lower-left corner. The audio bar at the bottom plays the node's ElevenLabs scene track; **Full scene** switches to the complete chapter mix.

## Controls

- **Continue** (or Space/Enter) reveals the next cue.
- **Reveal all** shows the whole scene.
- Choices appear only after the final cue; some are disabled until the right flags are earned.
- **Audio** plays or pauses the current scene; **Full scene** toggles the complete mix.

## Rebuild

```bash
cd /home/ubuntu/story_build
python3 player.py
cp /home/ubuntu/hollowdeep-storyline.html /home/ubuntu/manushackathon/
```

The generated reader is committed at `hollowdeep-storyline.html` on `story/hollowdeep-chapter-1` and `main`.
