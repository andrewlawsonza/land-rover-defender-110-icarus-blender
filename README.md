# Land Rover Defender 110 · Icarus Blender Models

I made two versions of the Defender 110 for a short film and wanted them to be easy to tell apart in a wide shot. The white one has a bull bar, twin auxiliary lights and an exposed spare. The light blue one has a raised intake, a roof rack and a covered spare.

These are independent, unbranded adaptations. Each download opens in Blender with a camera, studio lights and a floor. Press **F12** to render the view below.

| White | Light blue |
| --- | --- |
| ![White body with a bull bar and silver wheels](previews/White-front.jpg) | ![Light blue body with a raised air intake and black roof rack](previews/LightBlue-front.jpg) |
| ![White model with an exposed spare and two bottle carriers](previews/White-rear.jpg) | ![Light blue model with a side ladder and a covered spare](previews/LightBlue-rear.jpg) |
| [Download White · 52 MB](https://github.com/andrewlawsonza/land-rover-defender-110-icarus-blender/raw/refs/heads/main/models/White.blend) | [Download Light Blue · 50 MB](https://github.com/andrewlawsonza/land-rover-defender-110-icarus-blender/raw/refs/heads/main/models/LightBlue.blend) |

## In motion

[![Three moments from the film. A toy Defender passes under a wooden gate, two trucks race along a gravel road and the lead truck hits the water.](previews/defender-in-motion.webp)](https://github.com/andrewlawsonza/land-rover-defender-110-icarus-blender/releases/download/defender-film/Defender.mp4)

**[Download the short film · MP4 · 61 MB](https://github.com/andrewlawsonza/land-rover-defender-110-icarus-blender/releases/download/defender-film/Defender.mp4)** · 30 seconds · 1080 × 1920 · Silent

The race starts on a play mat. At 10.5 seconds, the toy wheel fills the frame and a full-size tyre takes its place. Watch the roof racks and spare wheels during the overtake to see how the two silhouettes read from a moving camera.

I made the film with earlier production versions of these trucks. The White and Light Blue downloads have different paint, simplified controls and no badges. The driving animation and landscapes are part of the film only. [Film credits](CREDITS.md#short-film)

## Using the models

I tested both files in Blender 4.5.17. They use Cycles and need no add-ons, scripts or external textures. White has about 1.9 million faces and Light Blue has about 1.8 million.

To use one in your own scene, choose **File → Append**, open the Blender file and select **Collection → White** or **Collection → LightBlue**. That leaves the studio behind.

| To change | Select | What to do |
| --- | --- | --- |
| Vehicle position | `Move vehicle` | Move or rotate the whole vehicle. The nose points along local +Y. |
| Steering | `Steer Left` and `Steer Right` | Rotate the two front pivots around local Z. |
| Wheel rotation | The four `Wheel` objects | Rotate around local X. Each wheel turns about its own hub. |
| Paint | `Body paint` | Adjust the Base Color on the Principled BSDF shader. |

The wheels and steering are manual controls. I’ve grouped the remaining geometry by assembly, so the doors and camping equipment are fixed in their travel positions.

## Credit

Both models are adapted from [Land Rover Defender 110 by meeww](https://sketchfab.com/3d-models/land-rover-defender-110-5773ec04488b46148816b5f7a9f3f44f), originally released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I’ve changed the bodywork, wheels, equipment, materials and controls. This independent project has no affiliation with or endorsement from Jaguar Land Rover.

[Source and attribution notes](CREDITS.md) · [File checksums](SHA256SUMS)
