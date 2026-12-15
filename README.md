# Vein grove

A 1.00-gigapixel (42,240 × 23,760) path-traced still: a vascular tree grown in three dimensions inside the outline of a
standing body, 21.6 million triangles of clear and smoked glass branching by Murray's law down to capillaries, with
one amber light at the heart.

- **View it:** https://trylen22.github.io/vein-grove/ (scroll to zoom, drag to pan; every tile is lossless WebP)
- **Full image:** lossless PNG (233 MB) under [Releases](https://github.com/Trylen22/vein-grove/releases/tag/v1)

Rendered in Mitsuba 3 (GPU, OptiX) at 2,048 samples per pixel, about 2.06 trillion light paths, across 5 NVIDIA DGX
Sparks in 7 min 24 s; one Spark alone would take about 35 minutes. The scene is procedural code written by Astra.
The body's outline is taken from Andreas Vesalius, *De humani corporis fabrica* (1543), via Wellcome Collection, CC BY 4.0.
