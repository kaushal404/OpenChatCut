# Voice + Screen Recording Auto-Edit Workflow

This folder contains an importable Creative Mode workflow for editing a tutorial from a screen recording and a separate narration file.

## What it does

The workflow guides the OpenChatCut agent to inspect both source files, place them on an editable timeline, transcribe and align narration, remove unnecessary pauses, add evidence-based zooms/callouts/captions, check the timeline, and prepare a review export. It explicitly requires user approval before the final export or publishing.

## How to use

1. Import the screen recording and voice recording into the active project's media pool.
2. Open the Creative Mode / Skills picker and create a custom skill.
3. Use the display name **Auto Edit — Voice + Screen Recording**.
4. Paste the contents of `SKILL.md` as the skill body and save it.
5. Activate that skill, then ask the editor agent to make a complete tutorial edit from the two imported files.

If your build exposes skill import directly, import this folder instead of creating the skill manually.

## Requirements and limitations

- The app must have working media import, transcription, timeline editing, and rendering available.
- Local Whisper can be used for transcription when its model is installed; cloud providers may require their own API keys.
- The workflow does not claim frame-perfect automatic synchronization when the source recordings contain no reliable common sync signal. It aligns narration to visible screen actions using available transcript and frame evidence.
- The skill guides the existing agent tools; it does not add a new dedicated one-click button or new synchronization engine by itself.
- The original source recordings remain untouched. Final export and publishing require user approval.
