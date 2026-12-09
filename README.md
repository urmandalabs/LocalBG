# LocalBG

Offline background removal for images, videos, and GIFs. Runs entirely on your machine - no uploads, no credits, no watermarks.

**[Download](https://localbg.app/download) · [Website](https://localbg.app) · [Pricing](https://localbg.app/pricing)**

---

<img width="1010" height="800" alt="LocalBG 1 2 0 startupscreen" src="https://github.com/user-attachments/assets/49491053-baf5-4e93-9204-54abd40486f5" />


## What it does

LocalBG removes backgrounds locally using AI segmentation models that run on your own hardware. No image ever leaves your machine. It ships with both a desktop GUI and a full CLI for processing images, videos, and GIFs.

- Drag and drop images, with support for JPG, JPEG, PNG, WebP, AVIF, BMP, HEIC, and HEIF
- Choose between two built-in segmentation models: InSPyReNet (SwinB Plus Ultra) for high-quality results and ISNet FP16 for faster processing
- Keep backgrounds transparent, replace them with a solid color or custom image, or blur the original or replacement background
- Hardware acceleration on supported Windows, macOS, and Linux systems, with automatic CPU fallback

## Features

- Unlimited single-image and bulk processing of files and folders, including subfolders
- Full-resolution PNG exports
- No watermarks
- No file size limits
- Fully offline processing
- Video and GIF background removal with adjustable frame processing speed
- MP4 and MOV (ProRes 4444) video exports, including a real alpha channel with ProRes 4444
- Commercial use allowed
- Custom backgrounds and background blur
- Resizing and compression
- Sticker export with adjustable border color and thickness
- Separate alpha mask export
- Strip metadata from exported images
- GPU acceleration on supported systems
- CLI support
- WebP export and layered PSD export
- Import your own compatible ONNX segmentation models
- Edge despill to remove residual background color from fine details like hair and fur
- Multiple shadow styles, including ground shadows, and floor reflections
- Automatic subject centering, straightening, and margin control
- Custom watermarks and export naming, including numbered filenames
- Save and reuse processing presets

Bulk workflows can preserve the original folder structure and skip previously exported files when the source and settings are unchanged (with source-based naming patterns).

## CLI

The CLI is included in both plans and supports headless processing, automation, and integration into Docker or self-hosted workflows. The same feature access applies as in the desktop app.

```bash
# Remove a background from a single image (Free)
LocalBG photo.jpg -o ./output --gpu

# Export a sticker and a separate alpha mask (Free)
LocalBG photo.jpg -o ./output --sticker --alpha-mask --strip-metadata

# Process a folder (Pro)
LocalBG ./photos -o ./output

# Composite a video onto a custom background (Pro)
LocalBG clip.mp4 -o ./out --background image --bg-image bg.jpg

# With despill, shadow, and WebP export (Pro)
LocalBG "$INPUT" -o "$OUT_DIR" --despill 80 --shadow 30 --format webp
```

Full CLI reference: [localbg.app/guide](https://localbg.app/guide)

## Platforms

LocalBG is available for Windows, macOS, and Linux. Hardware acceleration is supported on compatible systems:

- **Windows:** DirectML (NVIDIA, AMD, and Intel GPUs)
- **macOS:** Core ML on Apple Silicon (GPU or Apple Neural Engine)
- **Linux:** NVIDIA CUDA in the x86-64 AppImage (requires a compatible driver, CUDA 12.8 or later in the CUDA 12 series, and cuDNN 9)

CPU processing is available on all three platforms, with automatic fallback if hardware acceleration is unavailable. Use `LocalBG --list-providers` to see which ONNX Runtime providers are included in your build.

Headless Linux server use is supported - see the [Linux server guide](https://localbg.app/blog/background-removal-cli-linux-server.html).

## Contact

[contact@localbg.app](mailto:contact@localbg.app)
