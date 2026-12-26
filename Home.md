[![Rocko Talking Studio](https://raw.githubusercontent.com/aivrar/rocko-talking-studio/main/docs/assets/hero.png)](https://agentrocko.com/)

# Rocko Talking Studio Wiki

**Rocko Talking Studio** is a community **Rocko App** (`agent-rocko-app`) wrapping [`TMElyralab/MuseTalk`](https://github.com/TMElyralab/MuseTalk) (MIT) for audio-driven lip-sync talking-head video generation paired with Agent Rocko's native TTS engines and Video Media Editor (VME).

---

## What's New in `v0.2.0` (LivePortrait + Combined Pipeline)
- **Portrait Expression & Head-Pose Animation (`portrait_animate`):** Single-photo `LivePortrait` facial expression, eye-gaze, blink, and head-pose driving alongside `MuseTalk` audio lip-sync.
- **Combined `LivePortrait → MuseTalk` Workflow:** End-to-end GPU-leased portrait animation + lip-sync dispatch (`8` tools total).
- **Verified Live:** `15/15` Linux Python 3.14 tests (`0` `ResourceWarning`s), [`docs/SKILL.md`](https://github.com/aivrar/rocko-talking-studio/blob/main/docs/SKILL.md).

---

## Install in Agent Rocko
1. Open **Apps** in Agent Rocko (or **Rocko App Manager**).
2. Search GitHub for `rocko-talking-studio` or paste `https://github.com/aivrar/rocko-talking-studio`.
3. Review permissions (`data.read`, `data.write`, `gpu.use`) and click **Install**.

---

## Setting Up the Optional MuseTalk GPU Runtime
Nothing auto-downloads during use. To enable GPU lip-sync rendering (~8 GB+ VRAM):
1. Install `TMElyralab/MuseTalk` and its isolated Python venv under `<app_dir>/data/runtime/`.
2. Place local MuseTalk model weights under `<app_dir>/data/models/` (offline-only).
3. Click **MuseTalk Setup** in the app header to check `runtime_status` and exact missing paths.

---

## Workflow (Native TTS → Talking Studio → VME)
1. Generate speech audio with Agent Rocko's native **Chatterbox**, **F5-TTS**, or **Fish Speech** (or use Voice Conversion) and stage the avatar video/image + audio into `data/inbox/`.
2. Create a session in **Rocko Talking Studio** with `avatar_ref` (`sha256:...`), `audio_ref` (`sha256:...`), script notes, `bbox_shift` (`-50..50`), and `fps` (`1..60`).
3. Click **Run Preflight** to verify SHA-256 hashes and runtime readiness.
4. Launch `lipsync_render` as a GPU-leased background job — finished MP4 clips are saved with SHA-256 digests under `data/outputs/` ready to ingest into VME (and optionally upscaled with native **SeedVR2**).

---

## Tool Reference
`session_list`, `session_get`, `session_save`, `preflight`, `lipsync_render`, `portrait_animate`, `render_list`, `runtime_status`.

---

## Agent Rocko Ecosystem

- **Core Workspace:** [Agent Rocko](https://github.com/aivrar/AgentRocko) · [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [Windows `.exe` Releases](https://github.com/aivrar/AgentRocko/releases/latest)
- **All 11 Official MIT Rocko Apps:** [Rocko App Manager](https://github.com/aivrar/rocko-app-manager) · [Rocko DAW](https://github.com/aivrar/rocko-daw) · [Rocko 3D Studio](https://github.com/aivrar/rocko-3d-studio) · [Rocko Game Studio](https://github.com/aivrar/rocko-game-studio) · [Rocko CAD Studio](https://github.com/aivrar/rocko-cad-studio) · [Rocko Motion Studio](https://github.com/aivrar/rocko-motion-studio) · [Rocko Code IDE](https://github.com/aivrar/rocko-code-ide) · [Rocko LoRA Studio](https://github.com/aivrar/rocko-lora-studio) · [Rocko Talking Studio](https://github.com/aivrar/rocko-talking-studio) · [Rocko Torrent](https://github.com/aivrar/rocko-torrent) · [Rocko Train Studio](https://github.com/aivrar/rocko-train-studio)
- **5 Official Curated MIT Skill Packs ([`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill)):** [Rocko GameDev Skills](https://github.com/aivrar/rocko-gamedev-skills) · [Rocko 3D Blender Skills](https://github.com/aivrar/rocko-3d-blender-skills) · [Rocko Motion Video Skills](https://github.com/aivrar/rocko-motion-video-skills) · [Rocko UI Craft Skills](https://github.com/aivrar/rocko-ui-craft-skills) · [Rocko Gemini Dev Skills](https://github.com/aivrar/rocko-gemini-dev-skills)
