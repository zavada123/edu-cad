<h1 align="center">edu-cad</h1>

<p align="center">
  <b>«3D-майстерня»: a 3D modelling trainer for children, for the 3D printing course in grades 5–11.</b><br>
  Shapes, holes, groups, sizes in millimetres and an STL file for the printer. A fork of <a href="https://github.com/joachimhs/akse3d">Akse</a> (AGPL-3.0-only) with a Ukrainian interface and lessons that check every step.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: AGPL-3.0-only" src="https://img.shields.io/badge/license-AGPL--3.0--only-blue.svg"></a>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white">
  <img alt="Svelte 5" src="https://img.shields.io/badge/Svelte-5-ff3e00?logo=svelte&logoColor=white">
  <img alt="three.js" src="https://img.shields.io/badge/three.js-CSG-000000?logo=threedotjs&logoColor=white">
</p>

<p align="center">
  <a href="https://eduprostir.com/cad/"><b>On EduProstir</b></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#lessons">Lessons</a> ·
  <a href="README.upstream.md">Akse README</a>
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="edu-cad: the editor «3D-майстерня» with the Ukrainian list of shapes on the left and an empty work plane" width="800">
</p>

## Why

Children start 3D modelling with simple shapes: a box, a cylinder, a sphere, and a shape that cuts a hole. Professional CAD is too hard for grade 5, and many online editors need an account and are in English. `edu-cad` is a small 3D editor in a browser tab, in Ukrainian, with real millimetres and an STL file for the school printer.

It was built for [EduProstir](https://eduprostir.com) (the trainer «3D-майстерня» on `/cad/`). The STL file goes on to the slicer «3D-друк» ([edu-slicer](https://github.com/zavada123/edu-slicer)).

## Features

- **Primitive shapes** (cube, cylinder, sphere, cone, pyramid, wedge, torus), **holes** and **groups** with boolean cutting (three-bvh-csg).
- **Exact sizes in millimetres** and distance guides between shapes.
- **Blueprint editor:** draw a 2D outline and lift it into a 3D model; freehand drawing; 3D text.
- **STL import and export** for 3D printing.
- **Ukrainian interface** by default (`?lang=en` or `?lang=no` for other languages).
- **Lessons that check every step** (automatically or with the button «Зрозуміло, далі»), with ticks for solved lessons in the student account.
- **No CDN:** fonts and icons are served next to the trainer.

## Lessons

| Lesson | Teaches |
|---|---|
| Брелок для ключів | shapes, exact sizes in millimetres, a hole and a group |
| Іменна табличка | a blueprint with a rounded rectangle, thickness, a hole in the corner, 3D text |

The lessons are in `src/lib/edu/lessons.ts`. A lesson id goes to the student account, so it uses only Latin letters, digits and `-`.

## Installation

```sh
npm ci
npm run build    # static build in build/
```

Serve `build/` with any web server (on the site this is `/cad/`).

## Usage

The EduProstir page is `src/routes/+page.svelte`: the editor, the lesson list and the solved lessons (`src/lib/edu/solved.ts`). The editor itself is the Svelte component of Akse, which loads and saves projects through ports that the host implements. See [README.upstream.md](README.upstream.md) for its props, ports and guides.

## Development

```sh
npm run dev      # development server
npm test         # texts and lessons
npm run check    # svelte-check
```

The changes from Akse are listed in [NOTICE.md](NOTICE.md): the Ukrainian language (`UK_TEXTS` in `src/lib/texts.ts`), our own name in the editor header (`src/lib/brand.ts`), Norwegian texts from the code moved to the language dictionaries, the EduProstir page and lessons, local fonts and icons.

## License

[AGPL-3.0-only](LICENSE), as Akse (© 2026 Skaperiet, Joachim Haagen Skeie). The source code of every version that runs on eduprostir.com is open in this repository (AGPL-3.0, section 13).

The name «Akse», the Akse logo and the domains akse3d.no / akse3d.com are trademarks of Skaperiet and are not part of the AGPL. For this reason the fork has its own name, «3D-майстерня».
