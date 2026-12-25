# Garden Gift 3D

A walk-through 3D garden that works as a personalised digital gift. It opens in the browser on a phone or a computer, with nothing to install.

**Live demo:** https://iinoufshahii.github.io/garden-gift-3d/

[![The garden in the morning: a stone path winding through flowers towards a river and mountains](docs/garden.webp)](https://iinoufshahii.github.io/garden-gift-3d/)

This is a portfolio sample. Every name, note and message in it is made up.

## What happens in it

- Type a first name and the garden is titled for that person. The name stays on the page and is never saved or sent.
- Walk a stone path through short story chapters while the day moves from morning to sunset.
- Pick twelve roses, each with a note, and find seven surprises along the way.
- Blow out the cake candles for a moonlit sky of lanterns, heart fireworks and a letter.

## What changes in a real gift

The names, chapters, rose notes, letter and hidden voucher, plus the objects along the path, the season, the colours and the time of day.

## When 3D isn't available

Some browsers have 3D graphics turned off. They get a picture version instead: the same walk, notes, surprises and letter over stills of the garden. On slower computers the 3D garden lowers its own detail to keep moving smoothly.

Add `?view=pictures` to the address to see the picture version, or `?view=3d` to insist on 3D.

## Run it on your computer

The page is `index.html`, and `pictures/` holds the stills for the picture version. Start a small local server in this folder and open the address it prints:

```
npx serve
```

An internet connection is needed, because Three.js and the fonts load from the web.

## Built with

HTML, CSS, JavaScript and [Three.js](https://threejs.org). The scene is made in code, with no photos or downloaded 3D models. The stills are captures of that scene.

## Status

Finished sample. Next step: collect feedback and try a second theme.
