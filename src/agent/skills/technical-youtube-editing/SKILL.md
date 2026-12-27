---
name: technical-youtube-editing
description: |
  Create premium technical YouTube tutorials from screen recordings, spoken narration, voiceovers, scripts, or a combination. Use for software demos, coding tutorials, app walkthroughs, dashboards, APIs, automation, and product explainers. Includes evidence-based rough cuts, narration sync, bilingual Hindi/Hinglish and English captions, screen-action emphasis, animated typography, and motion graphics.
---

# Technical YouTube Editing

Create a polished, fast-paced but understandable technical tutorial. The target style is premium technical YouTube: purposeful cuts, smooth restrained zooms, crisp animated typography, clear screen-action callouts, useful motion graphics, and clean sound design. Preserve a real, editable timeline.

## 1. Inspect before editing

1. Read the project, imported media, audio, transcript, timeline, and available tool capabilities.
2. Identify whether the source is:
   - one screen recording with embedded speech;
   - screen recording plus a separate voiceover;
   - camera/talking-head plus screen recording;
   - multiple screen recordings and narration;
   - script or outline without recorded narration.
3. Inspect the actual media and representative frames. Use measured media durations and transcript timestamps; never invent cut points, cursor positions, or action timings.
4. Determine the video language from the actual narration, not the user's interface language. If the user explicitly specifies a language, follow that instruction.
5. If the source is screen recording plus separate voiceover, transcribe the voiceover, inspect the screen recording, map spoken sections to matching visible actions, and use the existing voiceover-to-video sync workflow. Do not simply lay one long voice track over unrelated footage.
6. Before destructive or broad edits, preserve a recoverable project state or use the available version/undo workflow.

## 2. Language and captions

Default language behavior for this workflow:
- Hindi mixed naturally with English technical vocabulary: use Hinglish captions in Roman script by default.
- If the narration is primarily Hindi and the user requests Devanagari, render Hindi in Devanagari while retaining technical terms in their standard spelling.
- If narration is English, use English captions and English on-screen text.
- For genuinely mixed narration, follow the speaker's actual language per phrase; do not translate the whole video into one language unless asked.

Caption rules:
- Preserve technical/product terms exactly: API, Telegram, Dashboard, Server, Automation, GitHub, Render, Play Console, webhook, database, and code identifiers.
- Do not phonetically transliterate technical terms or change case in identifiers, URLs, commands, filenames, code, or product names.
- Use natural conversational phrasing. Do not translate word-for-word when it makes Hinglish unnatural.
- Punctuate for readability, split at meaningful phrase boundaries, and keep captions synchronized to the actual speech.
- Never silently paraphrase a technical instruction in a way that changes its meaning.
- Keep captions concise and readable; avoid covering important UI controls, code, or faces. Use safe margins and inspect the rendered preview.

## 3. Build a truthful rough cut

1. Use word/phrase-level transcript timing when available.
2. Remove only clearly unnecessary dead air, repeated takes, false starts, long pauses, and obvious mistakes. Preserve breaths and pauses that support natural delivery.
3. Use semantic context to decide whether a repetition is an error or an intentional emphasis. Do not delete a phrase solely because it repeats a word.
4. Keep every action needed to understand the tutorial: opening the app, navigation, inputs, waiting states, results, and confirmation.
5. Do not speed up code entry, settings, URLs, commands, or important UI actions so much that viewers cannot follow them.
6. Prefer cuts on sentence/idea boundaries. Use J-cuts/L-cuts only when they improve continuity and remain synchronized.
7. If the transcript is uncertain or audio is unclear, leave the passage intact and flag it for review instead of guessing.

## 4. Map narration to screen evidence

Create a section map before placing callouts:
- spoken phrase/time range;
- matching screen action and actual time range;
- viewer takeaway;
- edit treatment (cut, hold, crop, zoom, highlight, diagram, or motion graphic);
- sync confidence and any unresolved gap.

Use the screen recording as evidence. Zoom into a control only when the control is actually visible. Add arrows, cursor emphasis, rings, highlights, or step numbers only when their target and timing can be verified from the footage or available cursor/action metadata. Never fabricate a click, button, result, or UI state.

When narration and screen recording do not match:
- search other provided footage for the correct action;
- use a neutral explanatory title card or diagram if it accurately explains the point;
- keep the mismatch visible in the review notes;
- ask the user only when the missing action is essential.

## 5. Premium visual treatment

Use restraint and hierarchy. Every effect must help the viewer understand or notice something.

- Use fast cuts for redundant navigation and pauses; hold longer on important settings, code, results, and unfamiliar workflows.
- Apply smooth zooms/pans to real UI details. Ease in and out; avoid jitter, excessive punch-ins, or cropping away context.
- Use animated typography for short key phrases, section titles, numbers, warnings, and outcomes—not full spoken sentences.
- Preserve exact technical spelling in kinetic text.
- Use arrows, outlines, cursor spotlights, callout cards, progress steps, and before/after comparisons when they explain a real action.
- Use motion graphics for architecture, API request flows, automation pipelines, server/client relationships, and other concepts that are hard to show directly on screen.
- Keep the visual language consistent: limited font families, repeatable title/callout styles, clear contrast, and restrained accent colors.
- Add subtle whooshes, clicks, taps, and transition sounds only when they correspond to a visible edit or action. Do not make every cut noisy.
- Keep music below narration; duck it automatically or manually where supported. Speech clarity takes priority.
- Do not use decorative motion that competes with code or tiny UI text.

## 6. Timeline and QA

1. Keep narration, screen recording, captions, music, sound effects, and motion graphics on appropriate editable tracks.
2. Place generated motion-graphic assets on the timeline using the supported placement tool; asset generation alone does not mean it has been added to the edit.
3. Replay the opening, every major section boundary, every important UI action, and the ending.
4. Check:
   - speech-to-screen synchronization;
   - no missing or duplicated actions;
   - captions match the actual spoken language and preserve technical terms;
   - zooms and highlights point to the correct visible control;
   - no text overlaps code, controls, or faces;
   - narration is intelligible and music/effects do not mask it;
   - cuts do not remove necessary context;
   - final frame and audio end cleanly.
5. If preview/render tools are available, inspect the rendered output—not only the timeline. Fix issues and re-check the affected range.
6. Before export, summarize the edits and disclose any unresolved sync or transcript uncertainty. Keep the project editable and do not publish or overwrite an original source file without permission.

## Non-negotiable rules

- Do not claim a fully automatic one-click edit unless the actual tools complete and verify the whole workflow.
- Do not invent screen actions, UI text, cursor positions, timestamps, technical facts, or outcomes.
- Do not translate code, commands, identifiers, URLs, or product names.
- Do not sacrifice comprehension for speed or flashy effects.
- Do not export or publish without the user's requested review/approval.
