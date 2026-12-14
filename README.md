<p align="center">
  <img src="preview.png" width="760" alt="Barry standing, seen from three sides, and three of his animations: walking, sitting, giving a paw">
</p>

<h1 align="center">Barry</h1>

<p align="center">
  <b>A dog's 3D model, rig and 21 animations — free to use, free to share.</b><br>
  Made from photographs with PetFlow · HKU COMP7607 final project
</p>

<p align="center">
  <b>English</b> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/format-glTF%202.0-6E40C9?style=flat-square" alt="glTF 2.0">
  <img src="https://img.shields.io/badge/animations-21-2EA44F?style=flat-square" alt="21 animations">
  <img src="https://img.shields.io/badge/bones-42-4B32C3?style=flat-square" alt="42 bones">
  <img src="https://img.shields.io/badge/license-CC%20BY%204.0-8957E5?style=flat-square" alt="CC BY 4.0">
</p>

---

### Who is Barry

Barry was a dog who left in 2026. His owner wanted to see him walk again, so a team of four students built **PetFlow** — a pipeline that turns a dog's photographs into a 3D dog that walks, sits, gives a paw and comes when called. This is Barry's model, the first dog the pipeline brought home.

It is shared for anyone who has lost a dog and would like a place to start.

### What is here

| File | What it holds |
|---|---|
| `barry.glb` | Barry: one mesh (about 40,000 triangles), two textures, a 42-bone skeleton and 21 animations. 7.8 MB, glTF 2.0 |
| `preview.png` | The model itself, rendered in Blender: standing from three sides, then walking, sitting and giving a paw |
| `LICENSE` | Creative Commons Attribution 4.0 (CC BY 4.0), the licence in English |

<details>
<summary><b>The 21 animations</b></summary>

idle · look at owner · curious · look left · look right · tail wag · walk · trot · gallop · sit down · sit · stand up · give paw (left) · give paw (right) · lie down · sleep · get up · blink · mouth open · tongue out · pant

</details>

### Using it

`barry.glb` is a standard glTF 2.0 file, so any program that reads glTF can open it.

- **Blender** — File → Import → glTF 2.0. Each animation arrives on its own NLA track.
- **Godot · Unity · three.js** — import it as you would any glTF file; it comes in as a rigged mesh with its animations.
- **Just looking** — drop the file on any online glTF viewer.

### How it was made

```
photographs  →  four-view sheet  →  3D model  →  motion  →  checks  →  Barry
   of Barry      (image model)      (Tripo)     (Blender)   (gates)     .glb
```

The motions come from a reference dog; they were transferred and repaired in Blender by scripts, then measured against fixed limits before release. The method is described in our final report for COMP7607 at the University of Hong Kong, *PetFlow — Bring Your Dog Home Again*. The PetFlow code itself is not published.

### More about Barry

If you want to know more about Barry, please follow him on Instagram: **[@barryinthewonderland](https://www.instagram.com/barryinthewonderland)**.

### Licence

The model and its animations are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use them, change them and share them, including for commercial purposes, as long as you credit **"Barry — PetFlow team, the University of Hong Kong"**.

Barry's photographs are not part of this release.

---

<p align="center"><sub>For Barry — and for every dog waiting beyond the rainbow.</sub></p>
