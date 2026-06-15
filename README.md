# Codex Image to PPTX Skills

This repository contains two Codex skills for converting images, screenshots, academic figures, posters, and diagrams into editable PowerPoint content.

## Included Skills

- `image-to-ppt-workflow`: A routing workflow for image-to-PPT/PPTX requests. It prefers editable reconstruction and delegates detailed image parsing and VBA generation to the XiaoBei skill.
- `xiaobei-skill-image-to-vba`: The core reconstruction skill. It converts a visual reference into editable Office Shapes through a manifest-driven workflow, with optional preserved raster crops for complex artwork.

## What It Does

The workflow is designed to avoid simply placing the source image as a slide background. It instead:

1. Inspects the image and builds an element manifest.
2. Classifies elements as editable shapes, preserved raster crops, or background/base.
3. Converts source pixel coordinates into Office point coordinates.
4. Generates complete runnable VBA for PowerPoint when possible.
5. Crops complex elements such as logos, icons, microscopy images, or photo-like artwork when preserving them gives better fidelity.
6. Attempts local PowerPoint materialization when a supported runtime is available.
7. Verifies generated output through linting and rendered image comparison where possible.

## Repository Layout

```text
skills/
  image-to-ppt-workflow/
    SKILL.md
    agents/
  xiaobei-skill-image-to-vba/
    SKILL.md
    agents/
    assets/
    references/
    scripts/
```

## Installation

Copy the skill directories into your Codex skills directory:

```sh
mkdir -p ~/.codex/skills
cp -R skills/image-to-ppt-workflow ~/.codex/skills/
cp -R skills/xiaobei-skill-image-to-vba ~/.codex/skills/
```

Restart Codex after installing so it can discover the skills.

## Usage

Ask Codex to convert an image into editable PowerPoint content, for example:

```text
把这张图做成可编辑 PPTX
```

or:

```text
Use $image-to-ppt-workflow to convert this screenshot into an editable PPTX.
```

The expected outputs depend on the local environment:

- `.bas` or `.vba` source for the generated Office macro.
- `.pptx` or `.pptm` when local PowerPoint automation or a fallback generator is available.
- Cropped raster assets for complex preserved elements.
- Render/compare reports when visual verification can run locally.

## Requirements

The bundled helper scripts use Python 3. Optional Python packages improve verification and image processing:

- `Pillow` for image loading and cropping.
- `scikit-image` and `numpy` for SSIM comparison.

On macOS, Microsoft PowerPoint automation uses `osascript` and requires PowerPoint to be installed. On Windows, PowerPoint automation uses PowerShell and COM automation. WPS workflows are treated as manual or compatibility-targeted unless verified locally.

## Design Notes

The skill favors editable reconstruction for text, arrows, panels, tables, chart scaffolds, and layout structure. It preserves complex raster elements only when editable recreation would be noisy or low fidelity. Preserved crops are inserted as local assets and should be clearly reported as non-editable image elements.

## License

MIT. See [LICENSE](LICENSE).
