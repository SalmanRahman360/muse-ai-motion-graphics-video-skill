# Motion Taste: Easing Anchors and Timing Defaults

Stage motion in readable beats: anticipation, action or reveal, settle.
Give the primary subject the clearest timing, secondary elements support.

## Easing anchors

Derive from these, they describe behavior, not layer type.
Bezier is x1, y1, x2, y2.

| Anchor | Behavior | Cubic bezier | Feel |
|--------|----------|--------------|------|
| entrance-sharp | entering, mask-wipe decel | .20,.75,.34,.94 | fast in, soft land |
| settle-soft | settling, count-up landing, logo lockup | .00,.65,.51,.99 | deep ease-out, no bounce |
| kinetic-ui | expressive small state move | .85,.46,.14,.53 | lively, not every move |
| expressive-pop | active kinetic word, brand flourish | .94,.75,.34,.94 | fast out, soft settle |

Typography: support text settle-soft, active word expressive-pop or
entrance-sharp. Count-up near-linear digits, settle-soft landing.
Mask-wipe entrance-sharp, revealed content settle-soft.
GSAP equivalents: power2 and power3 out for entrances, back.out(1.4)
for playful pops, sine.inOut for calm glides. Remotion: spring with
damping 12 to 20, stiffness 80 to 160 for entrances.

## Timing defaults at 30 fps

- Microinteraction: 6 to 15 frames
- State feedback icon: 15 to 38 frames with short hold
- Logo mark: 23 to 60 frames by complexity
- Lower third: 23 to 45 frames in, 15 to 30 out, hold 65 to 90
- Typography reveal: 23 to 75 frames by text length
- Kinetic entrance: 12 to 16 frames, hold at least 45, exit 8 to 12
- Transition: 9 to 24 frames, 0.3 to 0.8 seconds
- Glide move: at least 18 frames. Opacity fade at least 8 frames.
- Type rise: 12 to 40 px over 10 to 16 frames, fading as it rises.
- Big glides under about 24 px per frame on a 1080 px frame without
  motion blur. Scale change 3 percent or less, rotation 2 degrees
  or less in premium work.

## Choreography

Offset opacity, position, scale and mask timing so elements relate to
the phrase instead of sharing identical timing. Semantic easing: sharp
words hit harder, soft words settle gently, heavy words land lower,
flowing words travel continuously.
