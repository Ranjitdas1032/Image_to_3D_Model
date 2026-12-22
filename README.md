<p align="center"><img src="assets/hero.png" alt="Image to 3D Model: a timber shelter, half finished render and half quad wireframe" width="100%"></p>

<p align="center">
  <b>Give it a photo. Get back a clean quad model your team can actually edit.</b><br><br>
  <a href="https://github.com/Ranjitdas1032/Image_to_3D_Model/issues/new?template=demo-request.yml"><b>Request a demo</b></a>
  &nbsp;·&nbsp; <a href="#results">Results</a>
  &nbsp;·&nbsp; <a href="#how-it-works">How it works</a>
  &nbsp;·&nbsp; <a href="#licensing">Licensing</a>
</p>

---

Many image-to-3D tools return one fused, dense triangle mesh that has to be retopologised before anyone can use it.
This one **builds** the object the way a modeller would: it measures the photo, models each part separately, compares
the result with the reference, and corrects it.

- **All-quad and watertight.** No triangles, n-gons or open edges in any of the models shown here.
- **Separate parts.** Legs, slats, cushions and frames are their own objects, ready to edit, re-material or remove.
- **Changes in plain words.** Write "keep the ribs evenly spaced" or mark up a screenshot, and it revises the same model.
- **Queue a whole batch.** Line up ten or more photos and leave it running. It works through them one at a time.
- **Runs on your own PC and your own Claude account.** Your projects and finished files are stored on your machine.

## Results

Every image is a render of a model the system produced and delivered.

<p align="center"><img src="assets/gallery.png" alt="Six delivered models: seating pod, timber shelter, rod pavilion, wind turbine, mosaic whale and lattice air purifier" width="100%"></p>

<p align="center"><img src="assets/turntable.gif" alt="Seating pod rotating through 360 degrees" width="480"></p>

### The mesh underneath

<p align="center"><img src="assets/topology.png" alt="Close-up wireframes showing clean quad edge flow" width="100%"></p>

Measured directly from the delivered `.blend` files:

| Model | Parts | Quads | Triangles | N-gons | Open edges |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mosaic whale | 5 | 3,064 | 0 | 0 | 0 |
| Wind turbine unit | 33 | 12,170 | 0 | 0 | 0 |
| Slatted seating pod | 39 | 44,982 | 0 | 0 | 0 |
| Woven rod pavilion | 9 | 124,812 | 0 | 0 | 0 |
| Carved timber shelter | 16 | 163,944 | 0 | 0 | 0 |
| Lattice air purifier | 14 | 1,031,704 | 0 | 0 | 0 |

## How it works

```mermaid
flowchart LR
    A[Reference photo] --> B[Measure<br>outline and parts]
    B --> C[Build<br>part by part]
    C --> D[Compare<br>with the photo]
    D -->|differences| C
    D --> E[Your review]
    E -->|change notes| C
    E -->|approved| F[Export all formats]
```

1. **Upload** one or more photos in the browser. Add the real size if you know it.
2. **Review** the draft from every angle, side by side with your reference.
3. **Request changes** in plain language, as many rounds as you need.
4. **Download** one zip with every format, the renders and the source geometry.

In recent jobs a first draft took about 14 to 31 minutes, and a revision about 2 to 11 minutes.

## What you receive

| Format | Use it in |
| --- | --- |
| **BLEND, FBX, OBJ** | Blender, 3ds Max, Maya, Unreal, Unity |
| **SKP** | SketchUp |
| **GLB, USDZ** | Web, AR and product viewers |
| **STL** | 3D printing |

Edit from BLEND, FBX or OBJ to keep the quads. GLB, USDZ and STL are delivery formats and may be triangulated,
and SketchUp splits any quad that is not perfectly flat.

## Who it is for

Landscape and architecture studios, furniture and product visualisation, playground and street-furniture makers,
and game or real-time teams that need clean base models.

## Good to know

- Hidden sides cannot be seen in one photo, and some models above also used multi-view reference sheets. More views give a closer match, and assumptions are listed with each draft.
- It is strongest on designed objects: furniture, structures, fixtures and sculpture. It is not a character or face scanner.
- Batch size and speed depend on the usage limits of your Claude plan. When a limit is reached, the queue waits and resumes.
- Needs a Windows PC with 16 GB RAM. A small team can use it over the office network.

## Licensing

This repository is a **showcase**. The source code is not included and is available under a commercial agreement.

**Interested in buying, licensing or a trial on your own photo?**
[Open a demo request](https://github.com/Ranjitdas1032/Image_to_3D_Model/issues/new?template=demo-request.yml) and say what you would like modelled.
Requests are public, so please leave out confidential details and images.

<sub>© 2026 Ranjit Das. All rights reserved. See <a href="LICENSE">LICENSE</a>. Claude is a trademark of Anthropic. This is an independent project, not affiliated with or endorsed by Anthropic.</sub>
