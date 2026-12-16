# DeRoute

An AI travel planner that feels like a friend who travels a lot. This is the preview, set on Mars:
you send one sentence, it asks 50 booking sites, explains what it rejected and why, and finds a
free stopover nobody else showed.

**Live:** https://flyingstraus.github.io/deroute-site/

## How it is built

- One page, `index.html`. No framework and no build step.
- Mars, its glow and the stars are drawn live in WebGL. The flight path and the satellite are canvas.
- Surface: NASA Mars Trek (Viking colour mosaic with HRSC and MOLA relief). Credit: NASA/JPL/USGS/ESA/DLR/FU Berlin.
- Pictures of the hotel, the cafe and the starship are AI-generated.
- Places, airlines, prices and times are made up.
- Built with Claude Code. Every commit is a real step of the design.

## Run it

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Add `#page2`, `#page3` or `#page4` to jump to the search, the
options or the last window.

## Change it

Edit `index.html`, check it locally, then:

```
git add -A
git commit -m "What you changed"
git push
```

The live page updates about a minute later.
