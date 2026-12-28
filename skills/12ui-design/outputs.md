# Outputs and execution

LayerDoc, fixed HTML, SVG, PSD, PPTX, and Sketch come from a hosted conversion of the original source image, never from local HTML:

    12ui convert <source-image> --output layerdoc|html_fixed|svg|psd|pptx|sketch

Derive more formats from that conversion's ID without converting again:

    12ui convert <conversion-id> --output html_fixed,svg,pdf --out-dir <dir>

In a `psd` file every layer is a picture, text included. For text the person can edit, use `pptx` or `sketch`.

Local runs use native images through the person's Codex sign-in by default; external images run only with `--image-backend external`, which uses the person's own `OPENAI_API_KEY`; pass it only when they ask.

To redraw picture layers of a hosted LayerDoc as SVG, name them by `z` (each buys one redrawing; the picture stays beside it):

    12ui vectorize <layerdoc.json> --layers <z,z> --out-dir <dir>

It writes the new LayerDoc, a per-layer report and the page before and after. Nothing judges the drawing, and a redraw can change small text, numbers and fine data: open both pages and look before keeping it; otherwise keep the original LayerDoc. Keep the inline `<svg>` the HTML build paints; never rasterize it.
