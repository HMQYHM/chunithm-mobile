# CHUNITHM Mobile 0.5.1 Skin Creation Prompt

Create an importable gameplay skin for **CHUNITHM Mobile 0.5.1**. Prioritize gameplay readability, then style. Use the declarative skin format only. Do not generate scripts, shaders, DLLs, executables, or changes to judgement logic.

Use a clear theme named `{{theme}}` with primary `{{primary color}}`, secondary `{{secondary color}}`, and accent `{{accent color}}`. The skin must remain readable at 16:9, 20:9, and 4:3. TAP, ExTAP, HOLD, SLIDE, FLICK, mine, AIR up/down, AIR hold head/tail, AIR action, AIR shadow, and AIR roof need distinct silhouettes. Hold/slide/AIR-hold heads, bodies, connectors, and tails must share a coherent width and direction. Overlapping holds must not hide ground taps or mines.

Judgement art for JUSTICE CRITICAL, JUSTICE, ATTACK, and MISS must be visually distinct, positioned around the actual judgement point, and high contrast. Combo, score, max combo, judgement counts, song cover, and song information must stay readable. Do not place decoration over text.

Penguin and cat are independent companion layers. Cat may use Live2D. Both must be independently movable and scalable in the game's special skin options. Do not bind them to the touchpad or track layer. A dynamic built-in background may use `scene.background.dynamic=true`, `forceStage=true`, and a valid `stageId`. Never use a screenshot of another screen as a background.

The ZIP root must contain `skin.json` and `ui/gameplay-ui.json`, plus only licensed or original PNG, audio, track, effect, and Live2D resources. Live2D references must include the MOC3, textures, CDI3, motions, expressions, and exact case-sensitive paths. Never use absolute paths, `..`, external URLs, or executable code.

Minimum manifest:

```json
{
  "formatVersion": 1,
  "id": "your_unique_ascii_id",
  "name": "Your skin name",
  "author": "Author",
  "version": "1.0.0",
  "gameplaySkin": true
}
```

Use only supported `elements`, `scene`, `touchOverlay`, `live2d`, and `customDisplays` fields. Keep rule durations, fades, opacity, and scale values bounded. Document every asset license and every tested limitation in `README.txt`.

Before delivery, import the ZIP into Skin Studio, enable **Complete note preview**, inspect all note PNGs, then verify the skin in a real song with holds, slides, AIR, AIR holds, mines, misses, results, multiple aspect ratios, day/night backgrounds, and supported frame-rate settings. The editor preview checks assets and layout only. Final projection, timing, judgement, and touch behavior must be checked in the game. Do not claim support for anything not tested.
