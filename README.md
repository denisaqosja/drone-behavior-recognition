# Radar-Based Drone Behavior Recognition

A standalone academic project webpage for Denisa Qosja, covering radar
micro-Doppler preprocessing, multi-task architectures, a flight demonstration,
and Grad-CAM analysis. The experimental results use simulated radar returns.

Website: https://denisaqosja.github.io/drone-behavior-recognition/

## Preview locally

From this directory, run:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/. No build or dependencies are required.

## Edit the webpage

- `index.html`: content, captions, navigation and controls.
- `assets/css/style.css`: light academic styling and responsive layouts.
- `assets/js/main.js`: figure enlargement and video/prediction controls.
- `assets/figures/`: scientific figures and 39 original prediction frames.
- `assets/videos/`: original demonstration video and poster image.

All asset paths are relative to the project directory. Keep source figures,
labels and aspect ratios intact when editing. The video loads on demand; the
prediction slider maps to original frames at integer seconds from 0 to 38.

## Publish updates

GitHub Pages serves the `main` branch from `/ (root)`. Push changes to `main`
and wait for the Pages build and deployment to succeed. `.nojekyll` keeps the
site static. Source documents, private working files and review documentation
remain local and are excluded by `.gitignore`.

Path, asset and JavaScript interaction checks passed before publication.
Browser visual inspection and media playback verification were unavailable
in the authoring environment.
