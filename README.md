# Neon Breakout

Modern single-file HTML breakout — canvas only, no dependencies, no build step.

**[▶ Play online](http://oracle.inetd.com/games/breakout-neon.html)**

Part of the [Chateau Lake game collection](http://oracle.inetd.com/games/) — coded by Qwen4 on a home PC using Basalt and Strata.

## Features

- Dynamic lighting: the ball is a light source — bricks brighten and glow by proximity, additive light pools sweep the board
- Glow shadows on bricks, paddle, and ball; glossy bevels and starfield backdrop with vignette
- Reactive animations: brick wobble/flash, particle bursts, paddle squash, screen shake scaled to combo, ball trails, floating combo text
- Combo multiplier, escalating levels with new patterns/hues/speed, 3 lives
- Power-up drops: Wide paddle, Slow-mo, Multiball
- WebAudio sound effects, mouse/touch control, pause with P

## Controls

| Input | Action |
|---|---|
| Mouse / touch | Move paddle |
| Click / Space | Launch ball |
| P | Pause |

## Run

Open `breakout-neon.html` in any browser, or serve the folder:

```
python3 -m http.server 8080
```

## Deploy

Push to GitHub, pull on the Oracle server into `/home/joe/HTML/games/`, then rebuild the index with `python3 autoindex.python`.