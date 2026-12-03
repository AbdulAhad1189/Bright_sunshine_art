# Bright_sunshine_art

An animated mountain meadow at sunrise, painted entirely with Python code.
No photo, no AI image model, no machine learning: just NumPy, noise, and math.

![demo](demo.gif)

## What it does

- Generates a full landscape from scratch: sky, sun, mountains, pine trees, meadow, and a winding path
- Adds photo-style touches: atmospheric haze, light rays, lens-flare circles, soft bloom, depth of field, vignette, and film grain
- Animates a gentle sun glow with shifting light rays
- Sways the meadow grass with a soft wind, while the trees, mountains, and path stay still
- Exports a seamless looping MP4

## How it works

1. **Sky:** a color gradient with a bright sun disc and glow.
2. **Mountains:** ridgelines built from layered noise (fractal Brownian motion), with hazy distant peaks and a dark forested slope lit along its edge.
3. **Meadow:** a gradient with noise texture, warmer toward the sun.
4. **Pine trees:** drawn tier by tier, shaded on one side and lit on the other, with distant trees fading into haze.
5. **Path:** a perspective polygon with pebble-like texture and soft edges.
6. **Grass:** about 50,000 individual blades drawn far to near, taller and backlit on the sun side.
7. **Light and finish:** rays, flares, bloom, a slightly blurred foreground, a warm color grade, vignette, and grain.
8. **Animation:** the sun's glow breathes and its rays shimmer. Wind bends the meadow by shifting pixels with sine waves, using a mask that leaves the sky, trees, and path alone.

The frequencies are whole numbers, so the last frame flows back into the first and the video loops without a jump.

## Run it

**In Google Colab (easiest)**
1. Open `procedural-sunrise.ipynb` in Colab.
2. Run the cells in order: imports, scene generation, then animation.
3. The video plays below the last cell and downloads as `sunshine_wind.mp4`.

**Locally**
```bash
pip install -r requirements.txt
```
The notebook uses Colab helpers (`google.colab.files` and `IPython.display`). To run it as a plain script, remove the `files.download(...)` line and the `display(...)` calls, and open the saved MP4 yourself.

## Settings to play with

| Setting | What it changes |
|---|---|
| `W, H` | Image size of the generated scene |
| `SX, SY` | Sun position |
| sky colors (first two arrays) | Time of day, for example sunrise vs noon |
| `range(26)` and `range(8)` | Number of pine trees |
| `52000` | Grass density |
| `GLOW`, `RAYS`, `PULSE` | Strength of the sun shine |
| `WIND` | How much the grass sways |
| `FRAMES`, `FPS` | Length and smoothness of the loop |

## Built with

Python, NumPy, SciPy, Pillow, imageio

## License

MIT
