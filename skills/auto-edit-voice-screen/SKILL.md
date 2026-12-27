---
name: auto-edit-voice-screen
description: Turn a screen recording plus a separate voice recording into a polished, editable tutorial video.
---

# Auto Edit — Voice + Screen Recording

## Goal

Create a complete, editable tutorial from the user's screen recording and separately recorded narration. Use the real screen capture as the visual source and the supplied voice recording as the narration master. Do not invent UI actions, labels, results, or on-screen content.

This is an editing workflow, not permission to publish. Always leave the final export for the user to approve.

## Inputs and assumptions

- The user supplies one screen recording and one narration/voice recording.
- Ask one concise question only if the target platform/aspect ratio or language is essential and cannot be inferred. Otherwise preserve the source aspect ratio and spoken language.
- If either file is missing, ask for it; do not generate substitute footage or narration.
- Import both files into the active project's media pool first. Use the app's upload/import flow; verify both assets by listing the media pool before editing.
- Never overwrite or delete the originals. Work with timeline clips referencing the imported assets.

## Workflow

### 1. Inspect and prepare

1. Read the active project and timeline before making changes.
2. List media-pool assets and identify the exact screen-recording and narration assets by filename, type, and duration. If ambiguous, ask the user to identify them.
3. Inspect the screen recording at representative frames and detect scene changes. Build a short map of major app states/actions in chronological order. Use only visible evidence.
4. Place the screen recording on the primary video track and the narration on a dedicated audio track, both starting at frame zero initially. Use exact asset durations and the timeline FPS; do not guess frame counts.
5. Preserve the original screen recording audio as a separate optional source. Do not let it compete with narration; mute it by default only when the user clearly intends voiceover-only audio.

### 2. Transcribe and synchronize

1. Transcribe the narration track using the configured transcription provider (local Whisper is acceptable when available). Do not transcribe a silent video track unnecessarily.
2. Read the transcript with word timestamps where available. Identify sentence/phrase boundaries, pauses, repeated takes, and obvious mistakes.
3. Compare narration duration with the visible screen-recording duration. Never stretch or time-warp speech to force a match.
4. Build a narration-led edit map. Keep screen actions in chronological order. Use cuts, source in/out points, and gentle holds to make the visible action match the words being spoken.
5. If the recording contains identifiable matching speech/system audio, use it only as corroborating sync evidence. If exact action-to-word sync cannot be established from the files, preserve chronology and state the limitation rather than fabricating synchronization.

### 3. Clean the edit

1. Remove only clearly unnecessary long silences and repeated/failed takes. Keep natural breathing and intentional pauses.
2. Prefer transcript-aware word/phrase edits when transcript data exists. Use silence removal only for non-transcribed clips or where word-level edits do not apply.
3. Keep a little lead-in and tail room around important clicks, menus, and UI state changes. Do not cut away before the viewer can read a label or understand a result.
4. Do not remove a mistake if doing so would make the visible UI jump to a state that the narration has not explained.

### 4. Add professional polish

- Use restrained punch-in zooms on important controls, fields, buttons, settings, and results. Never crop away context needed to understand the UI.
- Add short callouts, arrows, highlights, or lower-thirds only when they point to something actually visible in the recording.
- Use motion graphics sparingly; avoid decorative overlays over dense UI.
- Add captions in the language actually spoken. Preserve technical terms and product names (for example API, Dashboard, Server, Telegram, Automation). Do not translate product labels visible in the interface.
- Use readable phrase-based captions by default, not one-word-at-a-time karaoke unless requested.
- Normalize narration loudness and use subtle fades. Add background music/SFX only when the user requests them or the project's creative direction clearly calls for them; keep them below narration.
- Avoid transitions that obscure screen details. Prefer clean cuts and short fades.

### 5. Quality assurance

1. Read the timeline and verify there are no unintended overlaps, gaps, missing media, or accidental track shifts.
2. Review representative timeline frames around the beginning, middle, end, and every major section boundary.
3. Listen to the narration mix and check that captions match the spoken words.
4. Confirm that no original source files were overwritten and that the project remains editable.
5. If any source file is missing/offline, stop and report it rather than exporting a broken video.

### 6. Preview and export

1. Prepare a review-ready timeline and render a low-cost preview or full-resolution review export as supported.
2. Report what was edited, what was intentionally preserved, any sync uncertainties, and the output settings.
3. Show the preview/download result and wait for explicit user approval before making the final export or publishing. Never upload or publish to YouTube/social platforms without separate explicit approval.

## Editing safety rules

- Use exact timeline frame coordinates derived from the project FPS and measured media durations.
- Use atomic timeline edit operations; validate complex batches before applying them.
- Do not use generated footage to replace real product UI unless the user explicitly asks.
- Do not invent cursor movements, button clicks, menu states, app features, metrics, or outcomes.
- Keep the edit reversible and the original media untouched.
- A polished edit is not automatically a fact-checked tutorial: flag any narration claim that the supplied screen recording does not visibly demonstrate.
