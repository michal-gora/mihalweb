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
Both overlays use `top:-15vh; bottom:-15vh` (no `inset:0`, no `100vh`). They overshoot the
screen top and bottom, so no edge is visible whatever the address bar does. The vignette still
looks the same because its centre stays at the centre of the screen.

## Rules for the future
- Do not size full-screen fixed overlays to exactly the viewport (`inset:0`, `100vh`, `100%`).
- If an edge is seen again, check the `#page` wobble/softness filter next (it can be switched
  off on phones).
