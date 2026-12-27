# Animation Reference Recreation

Recreate the *motion language* of a reference animation (a video, GIF, screen
recording or link the user provides from Instagram, Pinterest or any site) as
original code for web or motion graphics. This is analysis and re-implementation,
not copying: no tool can extract someone else's animation as reusable code, and
assets, characters, logos, music and exact artwork from the reference are never
reused without a license.

## Workflow

1. **Watch the whole reference first.** Note duration, loop point, aspect ratio,
   frame rate feel, and where the eye is led. Extract key frames (start, extremes,
   overshoot, settle, loop seam) with ffmpeg frame grabs when a file is available.
2. **Break the motion down per element:** entry/exit direction, distance,
   scale/rotation/opacity ranges, stagger order and delay between elements,
   easing curve (ease-out, spring, elastic, back), anticipation, overshoot and
   settle time. Write a timing table in milliseconds before coding.
3. **Identify the technique, not the asset:** mask reveal, morph, path draw-on,
   parallax layers, kinetic type, liquid/blob, particle burst, camera move.
   Techniques and timing are reusable; the reference's artwork is not.
4. **Rebuild with original assets** in the target stack:
   - Web: CSS keyframes / WAAPI for simple loops, GSAP timelines for sequenced
     scenes, SVG path animation for draw-on/morph, Lottie only from own artwork.
   - Motion graphics / video: Remotion, HyperFrames or ffmpeg-composited layers,
     matching the timing table frame by frame.
   - Math/SVG explainers: a code-driven SVG renderer (e.g. the Haskell
     `reanimate` library) only when that toolchain is already justified.
5. **Match, then adapt:** first pass matches timing/easing of the reference with
   placeholder shapes; then swap in the user's own product, text (Persian RTL
   staging where relevant) and brand colors. Never ship the placeholder pass as
   the final.
6. **Verify side by side:** render the recreation, compare key frames and loop
   seam against the reference, check mobile size readability and reduced-motion
   fallback on web (`prefers-reduced-motion`), and confirm no reference asset,
   watermark or audio remains.
7. **Rights check before publishing:** if the result is still recognizably the
   reference's artwork/character rather than just its motion technique, stop and
   get the user's decision; publishing stays approval-gated.

## Honest limits

- A reference video/GIF contains pixels, not source code, layers or easing
  curves; recreation is always an approximation tuned by eye.
- Complex 3D, character rigs and physics simulations cannot be faithfully
  recreated from a flat reference without the original project files.
- Downloading from Instagram/Pinterest may violate those platforms' terms;
  prefer references the user supplies as files or public links for analysis.
