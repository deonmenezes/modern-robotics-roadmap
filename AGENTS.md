# Modern Robotics Roadmap

A curated static reference site listing high-quality robotics lecture series, courses, and software resources from top universities and research groups. No build system — the site is plain HTML/CSS.

## Tech Stack

- **Languages:** HTML, CSS
- **Type:** Static website (no framework, no JavaScript build step)

## Setup

No dependencies to install.

## Build / Run / Test

Open `index.html` directly in a browser, or serve it with any static file server:

```bash
# Example: Python simple server
python3 -m http.server 8080
# then open http://localhost:8080
```

No build step, no tests.

## Project Structure

```
index.html          Main page listing all robotics resources
styles.css          Site styles
assets/             Images and SVGs (e.g. hero-grid.svg)
docs/
  proper-robotics-curriculum.md   Structured learning path / curriculum guide
LICENSE             License file
```

## Architecture & Key Files

- **`index.html`** — the entire site; all curated links live here.
- **`docs/proper-robotics-curriculum.md`** — a structured curriculum guide complementing the link list.
- **`assets/hero-grid.svg`** — hero graphic used in the README and potentially the page header.

## Conventions & Notes for Agents

- This is a purely static resource list — there is no backend, no API, and no JavaScript build pipeline.
- To add or update resources, edit `index.html` and/or `docs/proper-robotics-curriculum.md` directly.
- Keep resource links organized by topic section (Core, Advanced, ROS/Software, SLAM/Autonomy, Robot Learning, etc.) matching the existing structure.
- No linter, formatter, or test runner is configured.
