[简体中文](README.md) · **English**

# Barry

![Barry standing, seen from three sides, and three of his animations: walking, sitting, giving a paw.](preview.png)

Barry was a dog who died in 2026. His owner wanted to see him walk again, so a team of four students built PetFlow — a pipeline that turns a dog's photographs into a 3D dog that walks, sits, gives a paw and comes when called. This is Barry's model, the first dog the pipeline brought home. It is shared for anyone who has lost a dog and would like a place to start.

## What is here

| File | What it holds |
|---|---|
| `barry.glb` | Barry: one mesh (about 40,000 triangles), two textures, a 42-bone skeleton and 21 animations. 7.8 MB, glTF 2.0 |
| `preview.png` | The model itself, rendered in Blender: standing from three sides, then walking, sitting and giving a paw |
| `LICENSE` | Creative Commons Attribution 4.0 (CC BY 4.0), the licence in English |

The 21 animations: idle, look at owner, curious, look left, look right, tail wag, walk, trot, gallop, sit down, sit, stand up, give paw (left and right), lie down, sleep, get up, blink, mouth open, tongue out, pant.

## Using it

`barry.glb` is a standard glTF 2.0 file, so any program that reads glTF can open it — Blender, a game engine, a web viewer.

- **Blender**: File → Import → glTF 2.0. Each animation arrives on its own NLA track.
- **Godot, Unity, three.js**: import it as you would any glTF file; it comes in as a rigged mesh with its animations.
- **To only look at it**: drop the file on an online glTF viewer.

## How it was made

Photographs of Barry → one four-view sheet drawn by an image model → a 3D model from [Tripo](https://www.tripo3d.ai) → the motions of a reference dog, transferred and repaired in Blender by scripts → measured against fixed limits before release. The method is described in our final report for COMP7607 at the University of Hong Kong, *PetFlow — Bring Your Dog Home Again*. The PetFlow code itself is not published.

## More about Barry

If you want to know more about Barry, please follow him on Instagram: [@barryinthewonderland](https://www.instagram.com/barryinthewonderland).

## Licence

The model and its animations are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use them, change them and share them, including for commercial purposes, as long as you credit "Barry — PetFlow team, the University of Hong Kong".

Barry's photographs are not part of this release.

For Barry — and for every dog waiting beyond the rainbow.
