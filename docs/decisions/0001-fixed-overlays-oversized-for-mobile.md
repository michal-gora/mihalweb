# 0001: Fixed overlays (grain, vignette) are taller than the viewport

Status: accepted, confirmed fixed by the owner on a phone (2026-12-14)

## Problem
On phones, scrolling up and then down sometimes showed a visible edge where the vignette
or grain stopped, as if a filter layer ended in the middle of the screen.

## Cause
The grain (`.noise`) and the vignette (`body::after`) are `position:fixed` overlays sized to the
viewport. Mobile browsers resize the viewport while the address bar slides in and out, so for a
moment the overlay did not cover the whole visible screen. `.noise` also had `height:100vh`,
which on phones is the *largest* viewport, not the visible one.

## Decision
Both overlays use `top:-50vh; bottom:-50vh` (no `inset:0`, no `100vh`). They overshoot the
screen top and bottom, so no edge is visible whatever the address bar does. The vignette still
looks the same because its centre stays at the centre of the screen.

## Rules for the future
- Do not size full-screen fixed overlays to exactly the viewport (`inset:0`, `100vh`, `100%`).
- If an edge is seen again, check the `#page` wobble/softness filter next (it can be switched
  off on phones).

## Follow-up (2026-12-14)
15vh was not enough: in Brave on a phone with a tab-group bar (extra bottom bar), a smaller gap
of missing vignette still appeared when the bars hid. Overshoot is now 50vh each side. Because
that makes the vignette box 200vh tall, its gradient has explicit radii (`ellipse 70.7vw 70.7vh`,
the same size the old farthest-corner ellipse had) so the look does not stretch.
