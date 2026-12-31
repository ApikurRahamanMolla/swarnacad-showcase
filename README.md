# SwarnaCAD: jewellery CAD from a prompt or a template

SwarnaCAD turns a line of text such as `rose gold flower ring with 3mm diamond`, or a click on a
template, into a 3D jewellery model with an STL file, its gold weight and a wall-thickness check.
It is made for Indian jewellers and runs in a web browser.

| | | |
|---|---|---|
| ![Oval halo pavé ring](screenshots/oval-halo-pave.webp) | ![Rose flower ring](screenshots/rose-flower-ring.webp) | ![Split band halo ring](screenshots/split-band-halo.webp) |
| ![Peacock pendant](screenshots/peacock-pendant.webp) | ![Rose pendant](screenshots/rose-pendant.webp) | ![Twisted pavé ring](screenshots/twisted-pave-ring.webp) |

> **This is a showcase.** You can look at everything here. The working software, its source code and
> the STL files are not in this repository. They are for sale: see [Buy it](#buy-it).

## What it does

- **Two ways to start:** pick one of 58 templates, or type what you want in plain English. Follow-up
  edits work too, such as `make it 22K` or `change to emerald cut`.
- **Rings:** solitaire, halo, pavé, three-stone, split band, twisted band, bezel, cathedral, stone
  bands, plain bands. Indian ring sizes.
- **Sculpted designs:** flower, rose, peacock, peacock feather, lotus, paisley, mandala, butterfly,
  leaf and heart, as rings, pendants, ear tops and mangalsutra pieces.
- **Other pieces:** studs, hoops, jhumka, vati, bangles, and matching pendant and earring sets.
- **Stones:** round, oval, princess, emerald and pear cuts, with seats cut to size.
- **Gold weight while you design:** 9K to 22K gold, silver and platinum, before and after polishing.
- **Checks before download:** wall thickness, gaps between stones, one solid piece, watertight mesh.
  A file that fails a check cannot be downloaded.
- **Shrinkage and polishing allowance** can be added to the file.

## Screenshots

![The app on a computer](screenshots/app-desktop.png)

The CAD view:

![CAD view](screenshots/cad-view.png)

<img src="screenshots/app-phone.png" alt="The app on a phone" width="300">

All 58 templates:

![All templates](screenshots/all-templates.png)

All pictures are taken from the app itself. The metal you see is the same shape as the STL. The stones
are for display and are not part of the file.

## How it was tested

- All 58 template files were checked with a second, separate program: each one is a single solid,
  watertight, with no overlapping surfaces.
- Random combinations of sizes and options were also run. Extreme ones can fail the wall check, and
  those are blocked from download.

**Not done yet:** no piece has been cast in metal so far. Ask your caster to check a file, and cast a
sample, before you make stock from it.

## How it works

```mermaid
flowchart LR
    A[Text or template] --> B[Design settings]
    B --> C[Geometry engine<br/>solid modelling and sculpted surfaces]
    C --> D[Checks<br/>walls, stone gaps, solid, watertight]
    D -->|pass| E[Preview, weight, STL]
    D -->|fail| F[Safer sizes, or no download]
```

Built with JavaScript, WebAssembly solid modelling ([Manifold](https://github.com/elalish/manifold),
Apache 2.0) and [three.js](https://threejs.org) (MIT). The model is made on the user's own device.

Built with an AI assistant (Claude) as pair programmer.

## Buy it

You can ask for:

- the software, for your shop or workshop
- single STL design files
- a design made to your own idea

Contact **Apikur Rahaman Molla**: [sameermolla12@gmail.com](mailto:sameermolla12@gmail.com?subject=SwarnaCAD) or
[LinkedIn](https://linkedin.com/in/apikur-rahaman-molla-54426824b). Say which piece or feature you
want and what metal you work in.

## Licence

Copyright (c) 2026 Apikur Rahaman Molla. All rights reserved. Viewing only, see [LICENSE](LICENSE).
