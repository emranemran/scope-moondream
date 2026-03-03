# Scope-Moondream

[![View on Daydream](https://img.shields.io/badge/Daydream-View%20Plugin-orange)](https://app.daydream.live/nodes/moondream)

Real-time vision language model plugin for [Daydream Scope](https://github.com/daydreamlive/scope), powered by [Moondream2](https://github.com/m87-labs/moondream). Processes live video frames through Moondream's vision capabilities and overlays results directly on the output stream.

## Features

- **Caption** — Generate image descriptions at short, normal, or long detail levels
- **Query** — Ask open-ended questions about what's in the video frame
- **Detect** — Locate objects with bounding boxes drawn on the output
- **Point** — Pinpoint object locations with markers on the output

All features run in real-time on a video stream with configurable inference intervals for performance tuning. See the [Moondream documentation](https://docs.moondream.ai/transformers/) for more details on each capability.

## Installation

```bash
uv pip install git+https://github.com/emranemran/scope-moondream.git
```

The [Moondream2 model](https://huggingface.co/vikhyatk/moondream2) (~1.7 GB) downloads automatically on first load.

## Usage

1. Select **Moondream** from the pipeline dropdown
2. Choose a **Feature** (caption, query, detect, or point) in the Settings panel
3. For **query** mode, type your question in the Input & Controls panel
4. For **detect/point** modes, type the object to find in the Input & Controls panel
5. Start streaming

## Parameters

### Settings Panel

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Feature | enum | caption | Vision feature to run (caption, query, detect, point) |
| Caption Length | enum | short | Detail level for captions (caption mode only) |
| Temperature | float | 0.3 | Sampling temperature for text generation (caption/query) |
| Max Objects | int | 25 | Maximum detections to return (detect/point) |
| Inference Interval | int | 4 | Run inference every N frames (higher = faster) |
| Overlay Opacity | float | 0.6 | Annotation overlay visibility |
| Font Scale | float | 1.5 | Text size multiplier for overlay labels |
| Compile Model | bool | false | torch.compile on load (slower startup, faster inference) |

### Input & Controls Panel

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Question | string | What is in this image? | Question for query mode |
| Object | string | person | Object to find for detect/point modes |

## Requirements

- [Daydream Scope](https://github.com/daydreamlive/scope)
- ~3 GB VRAM (CUDA or MPS)

## License

[Apache-2.0](LICENSE)
