# Prompt Recipes

Build a compact structured prompt. Keep the line instruction concrete and visual; do not stack many numeric constraints or name a living artist.

## Square feature tile

```text
Use case: Product feature tile.
Asset type: Original 1:1 conceptual illustration.
Primary request: Communicate [topic] through [single action] involving [one object or diagram].
Scene/backdrop: One perfectly flat muted [background color] field with no vignette, glow, blur, or tonal variation.
Subject: A compact, immediately legible symbolic subject.
Style/medium: Naive black ink gesture; bold rounded strokes; visibly uneven pressure inside the same stroke; continuous contours with small low-frequency wobble; imperfect joins; deliberate asymmetry; flat two-dimensional forms.
Composition/framing: Centered inside a softly rounded card with generous empty space.
Color palette: Muted [background color], near-black linework, warm ivory.
Materials/textures: Warm ivory paper-like forms; otherwise flat and texture-free.
Constraints: Long black strokes visibly swell and narrow within the body, aiming roughly for 2:1 thick-to-thin without endpoint-only taper. Keep repeated marks nonparallel and unequal. No text. Keep the composition original.
Avoid: Uniform monoline, polished vector Bézier arcs, bristles, furry or dotted edges, scratchiness, dry brush, grain, grunge, double lines, broken joins, logos, copied compositions, gradients, 3D, photorealism, heavy shadows, or clutter.
```

## Landscape concept card

```text
Use case: Editorial concept card or article header.
Asset type: Original [3:2 or 16:9] illustration.
Primary request: Communicate [topic] through [single action] and [one concept object].
Scene/backdrop: One flat muted [background color] field.
Subject: A sparse symbolic vignette with no extra objects.
Style/medium: Naive black ink gesture; bold rounded strokes; visibly uneven pressure inside the same stroke; continuous contours with small low-frequency wobble; imperfect joins; deliberate asymmetry; flat two-dimensional forms.
Composition/framing: Compact centered focal cluster with wide breathing room.
Color palette: Muted [background color], near-black linework, warm ivory.
Materials/textures: Irregular ivory paper or illuminated carrier shape; no surface noise.
Constraints: Long black strokes visibly swell and narrow within the body, aiming roughly for 2:1 thick-to-thin without endpoint-only taper. No text. Keep the composition original.
Avoid: Uniform monoline, polished vector arcs, bristles, furry or dotted edges, scratchiness, dry brush, grain, grunge, double lines, broken joins, logos, copied compositions, gradients, 3D, realism, or decorative filler.
```

## Object-and-gesture vignette

```text
Use case: Editorial vignette.
Asset type: Original hand-and-object conceptual illustration.
Primary request: Show [hand gesture] interacting with [object] to communicate [concept].
Scene/backdrop: One flat muted background.
Subject: One simplified hand gesture and one object, slightly surreal but immediately readable.
Style/medium: Naive black ink gesture; bold rounded strokes; visibly uneven pressure inside the same stroke; continuous contours with small low-frequency wobble; imperfect joins; deliberate asymmetry; flat two-dimensional forms.
Composition/framing: One centered interaction with generous negative space.
Color palette: Muted background, near-black linework, warm ivory.
Materials/textures: Warm ivory cut-paper carrier; clean flat edges.
Constraints: Long black strokes visibly swell and narrow within the body, aiming roughly for 2:1 thick-to-thin without endpoint-only taper. Make repeated fingers unequal in length, spacing, and curvature. No text. Keep the composition original.
Avoid: Uniform monoline, polished vector anatomy, bristles, furry or dotted edges, scratchiness, dry brush, grain, grunge, double lines, broken joins, faces, extra objects, typography, branding, copied compositions, gradients, 3D, or photorealism.
```

## Targeted line correction

Use at most once, only when the first image fails the line-quality gate:

```text
Edit only the near-black line character. Preserve the subject, composition, framing, background/carrier layers, palette, negative space, and all text and non-replication constraints exactly. Redraw the black marks as continuous naive ink gestures with rounded ends, visibly uneven internal pressure, and a few low-frequency direction changes. Long strokes should swell and narrow within their bodies, aiming roughly for 2:1 thick-to-thin rather than endpoint taper. Keep edges clean and flat. Remove uniform monoline polish without adding bristles, furry or dotted noise, scratchiness, dry brush, grain, grunge, double lines, or broken joins.
```
