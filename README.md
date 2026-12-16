# Expedition Pair

I wanted the two vehicles to be easy to tell apart, even in a wide shot. Sand carries a bull bar, twin auxiliary lights and an exposed spare. Juniper has a raised intake, a roof rack and a covered spare.

I’ve put each one in its own Blender file with a camera, lights and a simple studio floor. You can open either file and press **F12** to render it.

| Sand | Juniper |
| --- | --- |
| ![Sand with a cream body, front protection bar and silver wheels](previews/Sand-front.jpg) | ![Juniper with a green body, black roof rack and raised air intake](previews/Juniper-front.jpg) |
| ![Sand viewed from the rear with an exposed spare and two bottle carriers](previews/Sand-rear.jpg) | ![Juniper viewed from the rear with a covered spare and side ladder](previews/Juniper-rear.jpg) |
| [Download Sand · 52 MB](https://github.com/andrewlawsonza/expedition-pair/raw/refs/heads/main/models/Sand.blend) | [Download Juniper · 50 MB](https://github.com/andrewlawsonza/expedition-pair/raw/refs/heads/main/models/Juniper.blend) |

## Using the models

I tested both files in Blender 4.5.17. They use Cycles and need no add-ons, scripts or external textures. They’re detailed models for stills and animation, with about 1.9 million faces on Sand and 1.8 million on Juniper.

To use one in your own scene, choose **File → Append**, open the Blender file and select **Collection → Sand** or **Collection → Juniper**. That leaves the studio behind.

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
