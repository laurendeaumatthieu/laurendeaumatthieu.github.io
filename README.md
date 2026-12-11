# laurendeaumatthieu.github.io

Personal website, served by GitHub Pages at https://laurendeaumatthieu.com.

## Layout
- `index.html`, `about.html`, `assets/`: the site (plain HTML/CSS/JS, no build step, libraries from CDNs).
- `game/`: the browser game engine; `game/story.js` is the encrypted story file (format in `game/FORMAT.md`).
- `tools/build_story.py`: rebuilds `game/story.js` from the private story repository.

## Run
- Local preview: `python3 -m http.server` at the repository root, then open http://localhost:8000.
- Story rebuild: `python3 tools/build_story.py <story_dir> game/story.js`.

## Deploy
Push to `main`: GitHub Pages serves the repository root (`CNAME` sets the domain).
