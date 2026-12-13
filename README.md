# Blast & Topple — Structural Demolition

A level-based **2D physics structural demolition puzzle** web game for CrazyGames (Desktop Web &
Mobile Web, landscape first, portrait supported). Place a handful of charges — TNT, a directional
shaped charge, a delayed fuse and an implosion core — on a structure's real weak points, press
`DETONATE`, and bring the target down below the baseline without touching the protected
flower cart next door.

- **Stack:** TypeScript 5 + Vite 5 (`base: './'`), HTML5 Canvas 2D, Web Audio API (every sound
  synthesised at runtime — no audio or texture assets), CrazyGames HTML5 SDK v3.
- **Physics:** custom deterministic 60 Hz fixed-timestep rigid bodies (convex polygons, breakable
  welds, material fracture) with blast impulse falloff and shockwave occlusion; same seed = same
  collapse, for a fair daily demolition.
- **Content:** 60 hand-authored levels over 5 districts, 5 materials, 4 charge types, and a
  seeded `Today's Demolition`, in a single self-contained bundle.
- **Rating / platform target:** PEGI 3, initial download ≤ 1.5 MB, 400 bodies at 60 fps.

> Status: **specification only** — implementation pending. This repository currently holds the
> product requirements document; the game source has not been written or submitted to the
> CrazyGames portal yet.

## Core loop

**Inspect → Place → Detonate → Collapse**

1. **Inspect** — the camera sweeps the site and highlights the **core blocks** (red target icon),
   the **protected blocks** (blue shield icon) and the red dashed **baseline**. The card reads
   `CORE 3 · CHARGES 4 · PROTECT 1`.
2. **Place** — drag a charge from the tray onto a surface. Green faces accept it, grey ones do not;
   a `WEAK POINT ★★☆` label shows where the structure actually gives way. Only the shaped charge
   needs aiming.
3. **Detonate** — one button lights every fuse at once; `DELAY` charges burn for 0.5–2.0 s, so the
   order of the collapse is decided by fuse length, and a charge can be tapped mid-collapse for an
   early trigger.
4. **Collapse** — welds snap, materials break their own way (concrete crumbles, steel cuts, wood
   splinters and flies, glass shatters into shrapnel, rubber absorbs the shockwave and refuses to
   break). When the last core block drops below the baseline: 0.25 s slow-motion and
   `COLLAPSED!`.

A session is 6–9 levels (roughly 7–11 minutes): ten levels of scrap-yard sheds, then old-town
concrete with the first protected props and delay fuses, steelworks joints that only a shaped
charge will cut, a glass district where implosion keeps the debris inside the footprint, and a
skyline of mixed-material towers — plus a daily site that plays the same for everyone.

## The PRD

[`PRD.md`](PRD.md) is the full specification. Where to look:

| Section | Covers |
| --- | --- |
| §1 Product overview | high-concept pitch, CrazyGames market evidence (TNT Demolition, Bridge Disaster, Build and Crush), differentiation from all nine other titles |
| §2 Core loop | Inspect → Place → Detonate → Collapse → Star, district curve (Lv 1–60 + daily), session shape, desktop and touch controls |
| §3 Collapse physics | fixed-timestep rigid bodies and breakable welds, the five materials with numbers, baseline and core-block rules, protected-block rules and formulas, performance budget |
| §4 Charges | TNT / CUTTER / DELAY / VACUUM with radii and impulses, fuse timing design, placement rules, chain detonation, failure handling |
| §5 Content | the five districts, all 60 level beats, Today's Demolition rules, level JSON schema, prefab volume plan |
| §6 Stars & meta | star and coin formulas, seven coin upgrades, Before/After Wreck Book, retention plan |
| §7 Audio & juice | synthesised SFX table, music and ducking, the eight juice beats |
| §8 Onboarding, SDK, QA | second-by-second first 30 seconds, SDK v3 lifecycle, ad matrix with non-ad alternatives, cloud save schema, QA rejection checklist |
| §9 Art & covers | palette and material rendering, the three cover formats (title only, no subtitle), preview-video beats |
| §10 Tech | stack, directory layout, implementation notes, performance targets, milestones (about 17 days solo), launch metrics |
