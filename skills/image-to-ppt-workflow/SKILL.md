---
name: image-to-ppt-workflow
description: use when the user wants to convert an image, screenshot, poster, infographic, diagram, or academic figure into PowerPoint, PPT, or PPTX; also use for requests like 图片转PPT, 图片做成PPT, 图片生成PPTX, image to ppt, screenshot to powerpoint, 海报转幻灯片, or 把这张图做成可编辑PPT. Prefer the installed xiaobei-skill-image-to-vba workflow for reconstruction and deliver editable PPTX output whenever feasible.
---

# Image To PPT Workflow

Use this skill whenever the user's real goal is "turn image(s) into editable PowerPoint content", even if they do not name any skill.

## Default Behavior

- Treat PowerPoint as the default target unless the user explicitly asks for Excel or Word.
- Prefer editable reconstruction over placing the full image as a background.
- Prefer the installed `xiaobei-skill-image-to-vba` workflow for image parsing, manifesting, coordinate modeling, VBA generation, and PPTX fallback generation.
- Produce a `.pptx` whenever feasible.
- Also produce `.bas` VBA when the reconstruction path is based on Office shapes/VBA.
- If the `.pptx` is produced through a non-VBA fallback generator such as `python-pptx` or `pptxgenjs`, state whether the `.bas` is a complete runnable reconstruction macro or only a simplified companion/archive macro.

## Routing Rules

If the user asks for any of the following, trigger this workflow:

- 图片转 PPT / PPTX / 幻灯片
- 图片做成可编辑 PPT
- 海报、截图、长图、论文配图、信息图转 PowerPoint
- image to ppt / screenshot to powerpoint / convert image into slides

If the image is simple and highly structured, continue with editable-shape reconstruction.

If the image contains complex photo-like or branded artwork, still use the XiaoBei workflow but allow hybrid preservation mode instead of forcing everything editable.

## Working Sequence

1. Detect the local Office runtime when local shell access is available.
2. Inspect the source image and classify whether it is:
   - structured/editable-first
   - hybrid-preservation
   - background-assisted only if the user explicitly allows it
3. Build or confirm an element manifest before code generation.
4. Generate the editable reconstruction output.
5. Save results next to the user's source image or inside the user's requested project folder.
6. Verify the produced `.pptx` is non-empty and renderable.
7. Visually inspect the rendered preview before final delivery. At minimum check that:
   - titles are not covered by preserved raster crops
   - long text does not wrap or overflow unexpectedly
   - preserved crops do not include stray neighboring title/table/body regions
   - tables, charts, diagrams, and task boxes do not overlap incoherently
8. Report output paths clearly.

## Response Style

- Use简体中文 unless the user asks for another language.
- Be explicit about whether the result is:
  - fully editable shape reconstruction
  - hybrid editable + raster preservation
  - PPTX fallback because local PowerPoint automation was unavailable
- If `.bas` is delivered, explicitly say whether it is complete runnable VBA for the whole slide or a simplified companion file generated alongside a PPTX fallback.
- Do not imply that a successful preview render means full editability; separately describe which parts are editable and which parts are preserved raster.

## Important Constraint

This skill is a router and workflow preference. For the detailed reconstruction rules, rely on `xiaobei-skill-image-to-vba` rather than re-inventing a second image-to-VBA policy.
