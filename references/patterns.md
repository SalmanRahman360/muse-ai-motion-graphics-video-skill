# Scene Patterns

Reusable components for Remotion and HyperFrames motion graphics.

- **BgMesh**: layered gradient mesh, blurred color blobs drifting slowly,
  fine grain. The base of the five-layer stack.
- **Grade and Vignette**: color grade overlay plus soft vignette, keeps
  type readable over busy assets.
- **KenBurns**: still image slow scale 1 to 1.08 with pan, inside a
  designed scene with type and graphics, never alone.
- **WordReveal**: mask-clipped word rising into place, staggered by word,
  one accent word in brand color.
- **StaggerList**: cards or rows entering with 3 to 6 frame offsets,
  opacity plus translate plus scale together.
- **Counter**: number count-up, near-linear digits, settle-soft landing,
  label fades in after the number lands.
- **LowerThird**: name and title slide plus fade, 12 frames in, hold
  65 to 90, 10 out, placed above platform safe zones.
- **LogoLockup**: mark draws or scales in, wordmark mask-reveals,
  settle-soft, hold while contact detail is spoken.
- **Parallax**: foreground, midground, background layers moving at
  different speeds, depth map where a photo needs it.
- **ChartBuild**: bars or line grow with ease-out, values count up,
  axis labels stagger in, one highlighted series.
- **Transition set**: mask wipe, shape wipe, zoom through, match cut on
  a shape. Backgrounds change only inside a transition, never as a pop.
  Hard cuts between moving live shots, short dissolve or soft wipe
  between footage and graphic ground, 10 to 18 frames.
- **EndCard**: logo, one call to action, contact detail large and held
  2.5 to 3.5 seconds, calm drift so it never freezes.

## Troubleshooting

- Video looks cheap: check easing first, then stagger, then background
  layers. Linear easing and opacity-only fades cause most of it.
- Text unreadable: bold type, dark backing card, check the lightest
  frame at phone size before re-rendering.
- Voice and visuals drift: rebuild scene timings from word timestamps,
  never stretch animation to fit.
- Render differs between runs: find the randomness or wall-clock code
  and seed or remove it. Every frame must be a function of time.
- Captions wrong: transcribe the final audio, fix names and numbers by
  hand, burn in only after checking.
- File too large: H.264, CRF 18 to 20, faststart, audio AAC 128k.
