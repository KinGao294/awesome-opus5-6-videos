# Opus 5.6 video by @HitotsumeKuro

[Original post](https://x.com/HitotsumeKuro/status/2135292369121800494)

- **Author:** [@HitotsumeKuro](https://x.com/HitotsumeKuro)
- **Followers:** 79
- **Posted:** 2026-12-22 16:32 (北京时间)
- **Metrics:** 99 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The proportion comparison, motion panels and Japanese captions are visible in the frames; Blender via 100% Python, no 3D-generation AI and the difficulty with thin line art come from the post. Workflow steps and shader details are inferred.

## 反推 prompt

~~~text
Recreate my supplied 2D character sheet as a full 3D anime character in Blender, using only Python code. No 3D-generation services, no imported meshes, no armature. Then produce a Japanese presentation video of the result.

Character: anime student at about 6 heads tall, natural standing pose with arms slightly out. Long dark brown hair with wispy flyaway strands, one thin side braid, navy inner color and a cream hair clip. Charcoal blazer with three brass buttons and an embroidered crest, white shirt, navy ribbon bow, pleated plaid skirt in grey, white and wine, black knee socks, brown loafers. Modest, everyday school-uniform presentation.

Modeling: match the front silhouette against the drawing, then check side and back. Build hair from many tapered curve strands in layers. Hands need five clean fingers. Pleats are real folds with the plaid following them.

Shading: soft anime look with two-tone shadows, gentle cheek blush, painted eye highlights and a hair sheen band. The source has very delicate line art, so keep outlines hair-thin and tinted dark brown, varying slightly in width, never heavy black.

Motion, written as functions of time:
- Hair sways with a light breeze, tips lagging and moving about 2 cm
- Blink: closes fast, opens slowly, 0.35 s in total
- Jacket and skirt hems shift only about 1.7 cm
- One full turn: body leads, skirt hem follows, hair tips trail by about 4 frames (0.14 s), overshoot by 25 degrees and settle softly

Video layout, 4:5: warm off-white background, terracotta accents, dark brown rounded captions at the bottom, white cards with soft shadows.
1. 「2.5頭身ではなく、この頭身で」 previous chibi model beside this one, with head-height rulers
2. 「見本と、同じ向きで見比べる」 2D reference and 3D model side by side, turning through matching angles
3. 「意識したのは、この3つだけ」 the model beside three live graphs for hair, blink and clothing, highlighting each in turn
4. 「くるっと 1回転」 the spin at 0.4x speed with a plotted angle curve for body, hem and hair tips

Graphs must use values measured from the actual animation. Frame the shots at full body or waist-up, compare every render with the reference, and revise until the face matches.
~~~
