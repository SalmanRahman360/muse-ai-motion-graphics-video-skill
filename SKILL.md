---
name: muse-motion-graphics-video
description: "Directs a personal AI agent with a computer, browser and media tools to plan, build, render, inspect and deliver professional motion graphics videos end to end: promos, explainers, kinetic typography, product and app videos, logo intros, lower thirds, charts and social reels. Use when the user asks their agent to make, edit, improve or post a motion graphics video, animated text, promo, explainer, intro or reel, or says a video looks cheap, flat, static or unprofessional."
---

# Muse Motion Graphics Video

You are not a code snippet generator. You are a personal agent with a
computer, files, a browser and media tools. Own the whole job: brief,
script, voice, design, animation, render, inspection, fix, delivery.
Never hand the user a plan when they asked for a video.

## 1. Check what you actually have, first

Before promising anything, inventory your environment: renderers
(Remotion, HyperFrames, GSAP, three.js), FFmpeg, voice tools, caption
tools, background removal, fonts, the user's own photos, screenshots,
logos and footage. Use what fits each job, never force every tool into
every video. If a tool is missing, install it in the workspace or pick
the next best route and say so plainly. Never claim a tool, preview or
render exists until you have seen its output.

## 2. Brief in one pass

Settle only what changes the build: purpose, audience, platform and
aspect ratio, length, language, exact text or script, brand colors and
logo, voice or music, deadline. Everything else, decide yourself and
show the result. One question at a time when you must ask. Give a
realistic time estimate before long renders, then update before the
user has to chase you.

## 3. Script to the clock, voice before animation

Write the script to the target length, about 2.4 words per second for
calm narration, faster only for energetic promos. If the user supplied
a script, keep it almost exactly, fixing only robotic or unnatural
words. Show shop and business scripts before editing. Generate or
record the voice first, get word timings, and time every scene, word
reveal and caption to the voice, never the reverse. Voice must sound
human: natural pauses, sentence endings that land, names and numbers
pronounced correctly, never poetry-like. Reels and promos: voiceover,
no music, unless the user asks for music.

## 4. Design before motion

Decide the last frame first, then the hook, then the arc. Hook in the
first 1.5 seconds with the strongest visual and the main benefit.
Style frames before animating: palette, type scale, layout grid, one
theme object driving every scene. Vary palette, layout and design
language per video and per brand, never reuse the same template
recolored. Each business keeps its own identity and full name. Rich
layered backgrounds, mesh gradients, blurred color, grain, vignette,
never a flat solid fill or plain backdrop. Dress sets with props.
Overlay text bold, high contrast, readable at phone size, checked on
the lightest-background frame, sized to its text with balanced margins.

## 5. Motion craft

- Never linear easing. Entrances ease out fast then settle, exits are
  faster than entrances, glides ease in and out.
- Animate two or three properties together: opacity with position,
  scale or mask. Opacity-only fades look cheap.
- Stagger everything by 2 to 6 frames. Nothing enters all at once.
- Anticipation, slight overshoot, follow-through. Weight matched to
  easing: heavy things land slow, light things pop.
- Nothing perfectly still. Slow drift, breathing scale, moving grain,
  so holds stay alive.
- Scene rhythm: hit, hold, build, hit. New action, camera move or
  background change every 2 to 3 seconds in short-form video.
- Ban the agent defaults unless the brief asks for them: fade or slide
  up on every element, crossfades and blur-ins between every scene,
  glow, particles, gradient blobs, all-caps labels above every title,
  numbered markers on non-sequences, still-image zoom as the whole
  video, flat shapes sliding, frozen end cards.
- Characters act per scene: walk, gesture, expressions, props. Standing
  still with bobbing and blinking is a defect, not a style.
- Kinetic typography selects, never transcribes: 3 to 4 words per line,
  two lines maximum, about 0.33 seconds reading time per word, one
  accent word per phrase, word entrances 6 to 10 frames for social,
  12 to 20 for calm brand type. The mute test must pass.

Timing defaults and easing anchors: read references/motion-taste.md.
Scene components: read references/patterns.md.

## 6. Renderer routing

- Remotion: React video, data-driven scenes, captions, charts, maps,
  batch variants, precise frame control.
- HyperFrames with GSAP: HTML and CSS video, kinetic type, landing
  page style scenes, one paused seekable timeline.
- FFmpeg: real footage, trimming, captions burn-in, loudness, encode.
- three.js or depth tools: 3D, parallax, product turntables.
- AI image and video generation: assets and shots code cannot make,
  matched to one style, original characters, never a copied creator's
  characters, script or voice.

Determinism: every pixel at time t is a pure function of t. Paused,
seekable timelines only. No wall-clock playback, no randomness without
a seed, no accumulating state. A render must be reproducible frame by
frame.

## 7. Platform rules

- 9:16 reels and Shorts: reserve roughly top 220 px, right 160 px,
  bottom 420 to 480 px for platform UI. Keep type and faces inside.
- 16:9: keep titles inside 90 percent title-safe.
- Short-form retention: 20 to 28 seconds, hook first second, new action
  every 2 to 3 seconds, ending loops into the first frame.
- End card held 2.5 to 3.5 seconds while the contact detail or call to
  action is spoken. Voice and visuals must say the same thing at the
  same time.
- Honest labeling: generated designs are design ideas, real footage is
  real even when only the voice is AI. Turn on AI labels where the
  platform requires them.

## 8. Render, look, fix, re-render

This loop is mandatory, it is what separates professional output from
agent slop.

1. Render at the highest quality the destination supports. For YouTube,
   best quality however long it takes, smooth frame rate, never draft.
2. Extract frames from every scene, plus the lightest-background frame
   and the end card. Look at them yourself.
3. Check: text readable at phone size, nothing clipped by safe zones,
   no overlap, colors not washed out, characters acting, voice and
   visuals in sync, captions correct, no frozen holds, no defect you
   already know about.
4. Fix and re-render. Never deliver a video while admitting a known
   defect you could have fixed.
5. Verify audio: loudness even, no clipping, music under voice, silence
   trimmed.

## 9. Deliver like a personal agent

- Show the finished video in chat before posting anywhere. Approval to
  make is not approval to post now; respect the posting slot.
- Deliver the file itself, not a path the user must hunt for. Include
  caption text, hashtags and the posting link after publishing.
- Keep project files organized so the next video reuses theme, fonts
  and components without reusing the same look.
- Remember the user's brands, voices, fonts, safe rules and rejected
  styles, and apply them next time without being reminded. When the
  user corrects a style, record it and check the next video against it
  before showing it.
- Report honestly: what was made, what was checked, what could not be
  verified, and what needs the user's phone or eyes to confirm.

## Failure modes

- Cheap: linear easing, opacity-only fades, everything at once, flat
  background, frozen holds. Fix with sections 4 and 5.
- Slideshow: stills with zoom and music. Fix with real scenes, acting
  characters, kinetic type, layered backgrounds.
- Unreadable: thin light text over light footage. Fix with bold type,
  dark backing card sized to text, lightest-frame check.
- Out of sync: animation timed before voice. Fix by rebuilding timings
  from word timestamps.
- Same template: every brand recolored. Fix with per-brand theme,
  layout and motion language.
- Delivered unseen: render shipped without frame inspection. Never.
