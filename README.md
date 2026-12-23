# Stellar object explorer

An interactive map of how stars live and die. Tap any of 16 real objects, from the Orion Nebula to Sagittarius A*, to see a moving picture, a short explanation, its key figures and a three-question quiz.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## What's inside

- 16 objects: nebulae, stars, neutron stars and black holes, joined by lines that show what turns into what
- 48 quiz questions, with an explanation after each answer
- Pictures drawn live with WebGL shaders, including light bending around the black holes
- Layouts for phone and desktop
- Reduced motion support: the pictures stay still if your device asks for it

Everything is in one file, `index.html`. Quiz answers are saved in your browser only. The fonts load from Google Fonts, with fallbacks when you are offline.

## Change or add an object

The objects are in the `OBJ` array in `index.html`. Each one has its texts, facts, map position and questions. In every question the first answer is the right one; the page shuffles them.

The `LOOK` object sets which shader draws each object, and in which colours.

## About the figures

Sizes, masses, distances and ages are rounded, and many are still being refined by astronomers. The pictures are illustrations, not photos, and the map is not to scale.
