# Classic X

**iPhone-inspired design. Native Gboard intelligence. A keyboard built around fluid motion.**

Classic X is a personal Gboard Morphe customization project, evolving from simple light/dark themes into a tailored Android keyboard experience. The latest delivered prototype is **V10.9** (27 December 2026). This repository is a design and development showcase, not an official Google or Apple product.

## Highlights

| Feature | Experience |
| --- | --- |
| Liquid Glass design | Classic Light, Ivory, Classic Dark and Midnight OLED; rounded keys, restrained frosted surfaces, soft shadows, clear typography and automatic system appearance switching. |
| iPhone-inspired layout | Rectangular 123 and Return keys, balanced emoji/spacebar widths, lowercase space label, custom Shift/Delete/Return, no unwanted punctuation keys or wallpaper. |
| Bottom controls | iPhone-inspired outline globe and microphone, carefully reduced bottom spacing, native Pixel Rambler voice interaction. |
| Predictive strip | Hides when idle, returns when typing, with adaptive upward letter transitions, unchanged letters preserved and feedback when a suggestion is selected. |
| Dynamic Island | A contextual capsule that appears and disappears, changes size and content smoothly, and stays out of the way when idle. |
| Rambler | Native bottom glow, live timer, frosted wide Cancel and Done controls, processing and completion states; native glow remains visually dominant. |
| AI Writing | Permanent pencil-and-sparkles shortcut with theme-aware contrast, writing styles, comparison, undo, selective review and apply. |
| Editing | Select all, partial selection and word counter, copy/cut/paste, undo/redo, optional WPM, language switch and caps-lock feedback. |
| Trackpad and key motion | Hold space to move the cursor; smoother shift/symbol changes, key compression, spring release, Return ripple and corrected long-press overlap. |
| Sounds and haptics | Configurable sound profiles (Classic, Soft, Bright and Muted); seven adjustable feedback categories. |
| Personalization | Adjustable island width, pill/text scale, Minimal/Smooth/Expressive motion, live previews, optional word count, adjustable glow position, backup/import of customization settings. |

## Animation gallery

The following are **simulated project previews**, not claims of physical-device performance. Earlier concepts are included to show the design evolution; the latest design intentionally uses softer, less distracting colour.

| Preview | What it illustrates |
| --- | --- |
| [V10.9 — Rambler and selective corrections](Classic-X-10.9-Preview.mp4) | Wide frosted Cancel/Done pills, timer morphing, and keep/reject corrections. Light/dark. |
| [V10.8 — Frosted Review](Classic-X-10.8-Review.mp4) | Keyboard fades into a review panel; Changes, Original, Current tabs and animated return. |
| [V10.7.1 — Pill proportions](Classic-X-10.7.1-Pill.mp4) | Larger capsule, text and icons; 140% default scale. |
| [V10.7 — Dock & Frost](Classic-X-10.7-Dock-Frost.mp4) | Timer docked beside Done, neutral frosted capsule and subtle animation. |
| [Four Rambler design directions](Rambler-Four-Designs.mp4) | Frost, Hairline, Dock and Reveal; the chosen Dock + Frost direction. |
| V10.6 — Living Island (preview transfer pending) | Elastic state transitions, waveform concepts and expressive accents; subsequently toned down. |
| [V10.5 — Live Island](Classic-X-10.5-Live-Island.mp4) | Material-inspired colours and status transitions for selection, editing and AI. |
| [Island ideas](Classic-X-Island-Ideas.mp4) | Earlier exploration of the contextual island. |
| [Motion concept](Classic-X-Motion-Concept.mp4) | Early motion design inspiration. |

## An interaction walkthrough

1. Open a text field: the keyboard is clean and the contextual strip is initially hidden.
2. Start typing: predictions appear organically. The previously preferred upward motion was restored in V10.3.1 after the alternate left-to-right experiment.
3. Tap the bottom microphone to start native Rambler. The globe becomes Cancel and the microphone becomes Done; glass controls animate around the unobstructed native glow.
4. Finish speaking: transcription completes, controls return to idle, and the pencil opens Writing Tools.
5. Apply a rewrite or correction: review original/current text and individual changes. Keep or reject corrections, preview the result, then Apply.
6. Select or copy text: a transient island shows the selection count or confirmation before gracefully dismissing.

## Development history

| Version | Milestone |
| --- | --- |
| Early Liquid Glass | Light/dark theme ZIPs; wallpaper removed; no expensive live blur on affected Pixel devices. |
| Classic V4-V7 | Refined key geometry, emoji icon, 123/Return widths, typography and bottom row. Theme-only limitations led to layout customization. |
| V8-V8.3 | Dynamic predictions, bottom iOS-style globe/mic, Rambler integration, diagnostics, improved strip animations and spacing. |
| V8.7-V9.7 | Iterative suggestion motion and bottom placement of the native Rambler glow; enlarged glow and checkmark. |
| V9.8-V9.9 | Post-dictation toolbar (Toolbar, Undo, Writing Tools), light/dark-aware pencil tint. V9.9 was confirmed working. |
| V10.0 | Classic X, four themes, configurable sound/haptics, trackpad, shortcuts, settings control centre and backup. |
| V10.1 | Live Island for selection, editing, language, cursor and AI actions; adjustable Rambler glow. |
| V10.2 | Wider responsive island, fade/slide motion, adjustable width, live preview. |
| V10.3 | Comparison 2.0 for both entry points; experimental suggestion animation and Rambler controls. |
| V10.3.1 | Restored preferred upward suggestion animation, kept comparison and Rambler improvements. |
| V10.4 | Long-press popup fix, intelligent key animations and automatic light/dark themes. |
| V10.5 | Live Island 2.0 with Material Expressive-inspired activity colours and inline AI comparison. |
| V10.6 | Living Island morphs, optional WPM/word count/haptic and voice response concepts. |
| V10.7 | Dock & Frost: minimize distraction during recording and preserve native glow. |
| V10.7.1 | 40% larger capsule/text/icon proportions and live sizing slider; user approved the shape. |
| V10.8 | Frosted Review and permanent top-right pencil shortcut. |
| V10.9 | Wider frosted voice controls and selective AI corrections; latest delivered prototype. |

## Design principles

- Prioritize typing responsiveness, predictable interactions and restrained motion.
- The native Rambler glow should remain the star; avoid visually competing animation, heavy blur and solid punchy colours.
- Maintain consistent light/dark contrast and spacing without sacrificing Gboard's native functionality.
- Preserve settings across same-signature in-place upgrades; keep a known-good fallback and never uninstall just to update unless explicitly necessary.
- No extra permanent buttons unless they solve a concrete interaction need.

## Verification and next steps

Project conversation records reported archive/signature checks, compatibility checks and simulated tests. V10.9 reported 12,016 simulated editing cases and 960 recording-control checks; these have **not** been independently rerun for this repository. Verify on physical Pixel hardware: light/dark rendering, native recording and cancel/finish, no late transcription in another field, mixed keep/reject corrections, keyboard return, and settings persistence across updates. Native features depend on device, Gboard version and editor support.

This first repository is documentation and animation previews only. Original APKs, signing material, private settings, chat transcripts and personal screen recordings are deliberately excluded. Gboard, Pixel and iPhone are third-party products and names; all underlying third-party rights remain with their respective owners. A license and distribution approach for any future source or patches must be reviewed separately.

*Created as a personal design showcase. Refinements will be tracked in subsequent commits.*
