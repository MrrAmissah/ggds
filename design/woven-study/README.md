# GGDS woven homepage study

This folder holds an early visual study for the GGDS documentation homepage. It is not part of the built site.

## Files

- `prototype.html` and `prototype.css`: a local, responsive homepage mockup using the woven studies.
- `homepage-concept.png`: a visual reference for the same direction.
- `woven-panel.png`: a tactile woven panel for review, 1100 × 550 pixels.
- `woven-divider.png`: a narrow woven divider for review, 1600 × 533 pixels.
- `proposal-issue.md`: the proposal text linked from issue #3.

## Design intent

The GGDS homepage already explains the system through its “Woven for everyone” story. The proposed use is a small, contained textile detail within that story, with white space and readable content kept dominant. It is not a header background or page wallpaper.

The prototype reuses the headline, paragraph and link wording from the existing “Woven for everyone” section in `docs/woven.mjs`; it does not propose new product copy. Its standalone stylesheet mirrors the font family, sizes, weights and line heights defined in `packages/tokens/tokens.json`.

The artwork is AI-generated and exploratory. It does not reproduce a named Kente or Fugu pattern, and it has not been reviewed by Ghanaian weavers or designers. The repository describes its current weave as a placeholder for artwork from Ghanaian weavers and designers; these files should remain studies until maintainers and Ghanaian design contributors review the direction.

The blue tones follow the GGDS palette. The muted natural-fibre tone is not a current token, so maintainers would need to approve its use or ask for a token-only version. The artwork contains no national flag, coat of arms, Adinkra symbol or other emblem.

The PNGs are review files, not optimized delivery assets. Before any live use, prepare AVIF or WebP versions and check their size against GGDS's performance goals.
