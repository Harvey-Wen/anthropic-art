---
name: anthropic-art
description: Use when creating original Anthropic-inspired conceptual illustrations, hand-drawn product icons, feature tiles, editorial concept cards, or prompts that need muted fields, expressive curved black linework, warm off-white shapes, and minimal human-centered technology metaphors.
---

# Anthropic Art

Create original conceptual art in the supplied visual language; reproduce its grammar, not its marks or compositions.

## Workflow

1. Read `references/visual-language.md`.
2. Read `references/prompt-recipes.md`.
3. Parse the topic, use, aspect ratio, and text requirement. If the request is usable, proceed without asking.
4. Choose 1:1 for an icon, feature tile, or unspecified compact concept. Choose 3:2 or 16:9 for a banner, article header, or wide request.
5. Express the idea through one action and one object or diagram. Prefer the approved hybrid composition and expressive hand-drawn curves.
6. For line-sensitive image requests, use the smallest useful local line-reference set—normally `AnthropicArtAssets14.png`, `AnthropicArtAssets28.png`, and `AnthropicArtAssets31.png`—as style references only. Never edit the references or copy their compositions.
7. Build a compact structured prompt from `references/prompt-recipes.md`. Keep the line instruction concrete: naive black ink gesture, bold rounded strokes, visibly uneven pressure inside the same stroke, continuous low-frequency wobble, imperfect joins, and deliberate asymmetry.
8. For an image request, call the image-generation tool directly. For a prompt-only request, return the prompt without generating.
9. Inspect the result at normal viewing size. Reject visibly uniform monoline strokes, endpoint-only taper, polished vector arcs, bristles, furry edges, dotted noise, dry brush, grunge, broken joins, or semantic damage.
10. If the line character fails, perform one targeted image-generation correction that changes only the black stroke character. Preserve the subject, composition, carrier/background layers, palette, negative space, text exclusions, and non-replication constraints. Never perform more than one correction.
11. Return the generated image and the concise reusable final prompt. If the correction still fails visually, report the residual limitation honestly.

## Defaults

- Inside every principal near-black stroke, aim for clearly visible internal pressure variation—on long strokes, the thickest body segment should look roughly twice the thinnest body segment—without relying on endpoint taper. Use rounded ends, continuous confident contours, low-frequency bends, imperfect joins, and deliberate asymmetry. Never accept a polished continuous arc, uniform monoline, bristle/furry edges, dotted noise, dry brush, or grunge.
- Use one muted background, near-black linework, and warm off-white forms.
- Keep the subject centered, sparse, symbolic, and legible at thumbnail size.
- Omit text unless the user explicitly requests it.
- Do not reproduce Anthropic logos, marks, characters, or a reference composition.

## Fallbacks

If the local reference directory is missing, continue from `references/visual-language.md`. If image generation is unavailable, return the complete prompt and state that no image was generated. Ask one short question only when competing interpretations would materially change the result.
