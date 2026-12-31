# Aerial · Gate 07

[中文](README.md) · **English**　/　[Cel film](film/gate-07-cel.mp4) · [Cinematic film](film/gate-07-cinematic.mp4)　/　[Personal Study License](LICENSE)

![Gundam Aerial powers up behind the opening hangar doors, lit by cyan optics and red shell units](gallery/gate-cinematic.jpg)

**Can you feel the weight of a mobile suit before it fires a single shot?**

Gate 07 opens. Aerial raises a forearm and closes a fist as the shield segments return to their mounts. From the cockpit, the launch track falls away. In the valley, eleven GUND-BITs scatter, then snap together in the path of an incoming beam.

This unofficial *Mobile Suit Gundam The Witch from Mercury* fan short was made in Blender. Both versions share one cut. The cel treatment draws attention to the planes of the armor through outlines and stepped shading. The cinematic treatment uses reflected light and deep shadows to bring out the volume of the same parts. The music and sampled effects have been left out of this release.

**95.83 seconds · 2,300 frames · 24 fps · 1920 × 864 · H.264 · Silent**

## Start here

- **Watch the cut.** Download the [cel MP4](film/gate-07-cel.mp4) or the [cinematic MP4](film/gate-07-cinematic.mp4). Both play without Blender.
- **Compare the same frame.** Extract the whole project and open [edit.blend](edit.blend). The two video channels each contain eight sections. Mute channel 2 to reveal the cinematic version under the cel track. Press `Home` over the sequencer to frame the full edit. The strips use finished movies, so changes in a 3D scene do not update the cut automatically.
- **Try one render.** Open [Gate 07 in cel shading](poses/cel/04-gate.blend), set the output scale to 25% and press `F12`. Repeat with the [cinematic camera match](poses/cinematic/04-gate.blend). Compare the shoulder highlights and the red lines across the chest.
- **Study the motion.** Try frame 543 in [the cockpit hand check](shots/cel/02-hand.blend) for the finger and wrist movement. In [the valley scene](shots/cel/11-valley.blend), try frames 411, 505 and 1144 for the crossed arms from inside the cockpit, deployment and the volley.

## Same camera, different light

| Cel | Cinematic |
| --- | --- |
| ![Cel hand check](gallery/fist-cel.jpg) | ![Cinematic hand check](gallery/fist-cinematic.jpg) |
| ![Cel deployment](gallery/release-cel.jpg) | ![Cinematic deployment](gallery/release-cinematic.jpg) |
| ![Cel volley](gallery/volley-cel.jpg) | ![Cinematic volley](gallery/volley-cinematic.jpg) |

[Cel gate portrait](gallery/gate-cel.jpg) · [Cel still scenes](poses/cel/) · [Cinematic still scenes](poses/cinematic/)

## Shot map

The [cel](shots/cel/) and [cinematic](shots/cinematic/) folders each hold 11 independent scenes. Each row below corresponds to a file with the indicated name and a `.blend` extension. Frame ranges include both ends. The cut starts at frame 1. Scenes retain their local animation and camera timing.

| Scene | Film frames | Scene frames | Action |
| --- | ---: | ---: | --- |
| `01-power-on` | 1–456 | 1–456 | Power, gate and arm lift |
| `02-hand` | 457–598 | 457–598 | Hand check · POV |
| `03-unlock` | 599–664 | 599–664 | Shield release |
| `04-shield` | 665–745 | 665–745 | Shield deployment · POV |
| `05-recall` | 746–864 | 746–864 | Shield recall |
| `06-launch` | 865–937 | 48–120 | Launch cradle |
| `07-ignition` | 938–1108 | 121–291 | Thruster ignition |
| `08-departure` | 1109–1183 | 292–366 | Departure · POV |
| `09-orbit` | 1184–1233 | 253–302 | Orbit · POV |
| `10-coast` | 1234–1248 | 303–317 | Orbital cutaway |
| `11-valley` | 1249–2300 | 193–1244 | Cross, deploy, block and fire |

For the valley, **subtract 1056 from the film frame**. Film frame 1467, for example, is scene frame 411. Cockpit cuts run from 394–431, 793–854 and 1053–1123 in the scene. Camera markers and composited HUD layers switch together.

Each style also includes eight still scenes, in order from front and rear shield views through the service catwalk, gate, fist, crossed arms, deployment and volley. Each file preserves its own aspect ratio and single-frame range. Smaller previews live in [gallery](gallery/).

## Opening and rendering

Checked on Windows with **Blender 5.3.1**. The 3D files use Cycles and default to CPU rendering. If you have configured a compatible GPU, you can select GPU Compute in Render Properties. No external Python scripts are needed. Keep the folder structure intact, especially the seven transparent MOV overlays in [hud](hud/) and both MP4s in [film](film/).

- Each scene can be edited independently. Copy updated objects or materials to other scenes if you want the change to carry over.
- HUD footage is pre-rendered. Changes to timing or focal length may require retiming or replacing the overlays. If a shot renders pink, check the relative paths.
- `Ctrl + F12` renders the current scene range as PNGs into a `renders/` folder beside that Blender file. Choose a fresh output directory for repeated animation tests. Use the two MP4s as the reference for final grading and timing.

## Use and credits

The source files are available for private, non-commercial study, including local edits and test renders. You are welcome to link to the original repository. Except where the law or an independent permission allows it, redistribution, public adaptations or renders, commercial use, dataset creation, model training and evaluation require separate written authorization. Restrictions concerning Anthropic and Claude also apply. See the [license](LICENSE) and [Chinese translation](LICENSE.zh-CN.md). This limited grant does not qualify as OSI open source.

The underlying franchise and mobile suit designs belong to their respective rights holders. See the [official XVX-016 Gundam Aerial entry](https://en.gundam-official.com/witch-from-mercury/mobile-suit/1/) (© SUNRISE・MBS). There is no official affiliation or endorsement. The license covers only the contributors' own licensable work. Separate grants under [section D of GitHub's Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content) remain in effect.
