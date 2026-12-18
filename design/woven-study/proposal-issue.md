## Proposal

The GGDS homepage already explains the system through its “Woven for everyone” story. Would maintainers be open to reviewing a small, tactile woven detail as a possible refinement to that existing story, while keeping the page calm and easy to read?

## Design study

This is an early AI-generated concept, shared to ask for direction before a code change. The wording in the mockup is AI-generated placeholder copy for showing layout and hierarchy; it is not proposed GGDS content. Any production wording should be written or approved by maintainers. The artwork is not final cultural artwork and does not claim to reproduce a named textile pattern.

![Homepage concept: white page with a contained woven panel and narrow divider](https://raw.githubusercontent.com/MrrAmissah/ggds/proposal-woven-texture-study/design/woven-study/homepage-concept.png)

- [Woven panel PNG](https://github.com/MrrAmissah/ggds/blob/proposal-woven-texture-study/design/woven-study/woven-panel.png)
- [Woven divider PNG](https://github.com/MrrAmissah/ggds/blob/proposal-woven-texture-study/design/woven-study/woven-divider.png)
- [Prototype source](https://github.com/MrrAmissah/ggds/tree/proposal-woven-texture-study/design/woven-study)

## Suggested direction

- Keep the white page background and existing content structure.
- Try one contained woven texture within the existing homepage story, plus a narrow divider.
- Keep the header free of background artwork; do not use a full-page pattern.
- Preserve the current CSS/SVG weave as a fallback if raster artwork does not meet performance goals.

## Questions for maintainers

1. Would this visual direction be useful to explore in a focused homepage-only pull request?
2. Would a small, optimized raster texture fit the documentation site's performance goals?
3. Should the artwork use only existing GGDS colour tokens, including for decorative pixels, or can a muted natural-fibre tone be used in an illustration?
4. The source describes the current weave as a placeholder for artwork by Ghanaian weavers and designers. Should final artwork be created or reviewed with Ghanaian design contributors?

## Constraints and status

The study uses blue, pale blue, ink and a muted natural-fibre tone. It contains no national flag, coat of arms, Adinkra symbol or other emblem. Its prototype wording is placeholder copy only. The study has not been tested with website users or Ghanaian designers/weavers, and its image size has not been optimized or measured. No production code change is proposed before maintainer feedback.
