# Project image sources

New Menu images live directly in Assignment 09/img. Older shared images remain in Assignment 08/img. Original images are retained.

- `rf-board-3d.png`, `rf-board-layout.png`, and `rf-board-partial-assembly.jpg`: supplied by Iris. The assembly is incomplete and replacement radios are pending.
- `tether-urdf-original.png`: supplied URDF screenshot. Used in the Menu gallery because the AI-enhanced version changes lattice details.
- `trashscelator-front.jpg`: alternate front-view prototype photo from the same Trashscelator post, used as the Menu image.
- `trashscelator-prototype.jpg`: prototype photo from https://www.linkedin.com/feed/update/urn:li:activity:7528985535818682368/ . The second downloaded image is the GCSP logo.
- `softspine-*` and the named soft-spine plots: original embedded images extracted from the research deck at https://docs.google.com/presentation/d/1jWkIijLReN_QmmOIAdt4KETu2lQFzadbrqrMdgoEQrg/edit . See `soft-spine-image-map.json` for slide mapping.
- The numbered project JPG files: lower-resolution image regions extracted from the rendered portfolio slides at https://docs.google.com/presentation/d/1o80KOMDZ3atHAYRSuAQGMcr_OdosDpTa9A90JOngdRA/edit . These include FlowWatch and Glyph images, plus other projects reserved for later use.
- Rangefinder, Tether assembly, SOLACE wiring, Wattwise, Glyph, and Geiger circuit images are reused from the parent `img` folder.

## Background-removal versions

Created using the built-in image_gen tool. Original technical images remain the reference for exact hardware details.

- `soft-spine-cutout.png`: first-slide photo (`soft-spine-robot.png`). Prompt: "Create a strict transparent-background cutout of the robot in this photo. All areas not occupied by the robot must be 100% transparent, including gaps between wires and under the chassis. NO blurry background, NO gray haze, NO shadow, NO dark backdrop. Only the original robot on an empty alpha canvas. Keep its exact appearance, dark exposure, pose, wiring, curved legs, thin rods, six white spherical tracking markers and electronics unchanged. Do not improve or re-render details. Remove the white tabletop/background entirely and trim extra outer blank space."
- `pcb-ruler-cutout.png`: parent `pcbruler3d.png`. Prompt: "Background extraction only: remove only the flat gray background outside this exact green ruler-shaped PCB render, replacing it with fully transparent alpha. Keep the entire PCB and protruding USB connector uncropped, in precisely the same straight horizontal top view. Preserve all component shapes, placement, ruler markings and existing text exactly. No enhancement or redesign, no added details, no outlines, no shadows. This is an engineering board: do not redraw its circuitry. Output a wide transparent PNG cutout."

- `glyph-jetson-banner.jpg`: original high-resolution Jetson/wiring photograph from https://www.linkedin.com/feed/update/urn:li:activity:7456535892787318784/ . Used for the Menu banner.
