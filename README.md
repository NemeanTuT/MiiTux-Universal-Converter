# MiiTux Universal Converter

Want to bring your Tomodachi Mii into MiiTux VTuber? This converter turns your Tomodachi Life: Living the Dream resident into a rigged GLB. Customize your Mii with appearance and outfit options, attach props, preview animations, and export in one static black Aero-themed studio. Model to GLB is built right in, so you can import other 3D models or ZIP files and convert them into custom props.

## Choose your version

| Platform | Download app | Source |
| --- | --- | --- |
| **Linux x86-64** | [**Download for Linux (.AppImage)**](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/download/v0.15.0-rc39-guides.1/MiiTux-Universal-Converter.AppImage) | [Linux source ZIP](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/download/v0.15.0-rc39-guides.1/MiiTux-Universal-Converter-Source.zip) |
| **Windows x64 (experimental)** | [**Download for Windows (.zip)**](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/download/v0.15.0-rc39-guides.1/MiiTux-Converter-Windows-x64-Bundled-Guides.zip) | [Windows source ZIP](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/download/v0.15.0-rc39-guides.1/MiiTux-Converter-Windows-x64-Bundled-Guides-Source.zip) |

[Release notes and all downloads](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/tag/v0.15.0-rc39-guides.1) · Version `0.15.0-rc39` (guide hotfix).

Both versions have Nemean and Esmae built in. No original DAT, BFRES or personal saves are included.

[Get MiiTux VTuber](https://github.com/NemeanTuT/MiiTux-VTuber/releases/tag/v1.0.0-beta.3-guides.1).

**Linux build:** 0.15.0-rc39 for Linux x86-64 (experimental beta). The converter runs as one AppImage, with Python and the conversion/preview libraries bundled. The guide hotfix (release revision guides.1) retains app version 0.15.0-rc39 and has been verified on CachyOS; the earlier runtime was tested in isolated Ubuntu 24.04. A glibc 2.39 or newer Linux system is required for this build.

## Guide hotfix (December 26, 2026)

- Nemean and Esmae’s original animated guide assets are bundled in both Linux and Windows builds. No separate local guide cache is required. Illustrated fallback remains available if a bundled guide cannot load. Original Nintendo game source archives and personal saves are not included.

## Previous update (December 25, 2026)

- Contextual guide animations play once per new tab and then rest. Switching tools starts a new explanation without restarting the previous animation. Repeated resize adjustments no longer create overlapping guide callbacks.
- Built-in Model to GLB and custom GLB imports correct strong neutral emission without an emission texture when it washes out embedded diffuse textures. Legitimate mapped or colored glow is retained.
- Static model compatibility detects certain redundant opaque effects overlays with collapsed texture coordinates, so they no longer cover the original surface. Independent, transparent, separately textured and genuinely emissive parts are preserved.
- If an older imported model has white textures or dark surface patches, reimport the original model or ZIP, export a new GLB, then reattach it and export your Mii again. Original source files are not modified.

This is still beta software. Some formats, game-specific shaders and unverified customization combinations may behave differently from the original game.

### Windows x64 (experimental)

Open the current release page and download `MiiTux-Converter-Windows-x64-Bundled-Guides.zip`. Extract the entire archive and launch `MiiTux-Converter.exe`; keep its `_internal` folder with it. The packaged animation and application self-tests passed under Wine. Native Windows hardware and GUI testing of this hotfix remain pending. The build is unsigned.

## 1. Download and launch on Linux

Grab `MiiTux-Universal-Converter.AppImage` from the [current release page](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/tag/v0.15.0-rc39-guides.1). Make it executable through your file manager (**Properties → Permissions**) and double-click it.

If you prefer the terminal, open it in your download folder:

```bash
chmod +x MiiTux-Universal-Converter.AppImage
./MiiTux-Universal-Converter.AppImage
```

If AppImage mounting is unavailable:

```bash
./MiiTux-Universal-Converter.AppImage --appimage-extract-and-run
```

You do not need to install Python or Blender separately. MiiTux VTuber is a separate app and is not required for the conversion itself.

## 2. What you need

| Item | When you need it |
| --- | --- |
| `MiiTux-Universal-Converter.AppImage` | To launch the converter. |
| Matching extracted `romfs` and `exefs` game resources | One-time setup only. |
| `Mii.sav` | Your resident data, whenever you want to convert a Mii. |

Use a backup of your own `Mii.sav` and game resources from your lawfully obtained copy of Tomodachi Life: Living the Dream. The converter expects the matching **Product.100** resource revision. Original game assets and personal save files are not distributed with the AppImage.

### First-time setup

1. Prepare a folder containing the matching extracted game resources. The folder (or a ZIP containing it) needs both of these subfolders:

```text
Your-game-resources/
├── romfs/
│   ├── Model/
│   ├── Tex/
│   ├── Pack/
│   └── RSDB/
└── exefs/
    ├── main
    └── sdk
```

The converter checks the required original files against its manifest. Do not assume that this is a complete listing of individual files inside these directories. An encrypted game archive or a save alone is not enough for the first setup.

2. Open the converter. When the local resource setup window appears, choose **Choose folder…** or **Choose ZIP…** and select your matching resources. You do not need to unzip a supported resource ZIP yourself.
3. Allow the converter to prepare and verify the local data. Keep at least 3 GB of free disk space for this process.
4. Once setup succeeds, the resource cache is stored locally. The current resource set includes original back-hair and hair attachment models and highlight masks; existing older caches are preserved. For future conversions, you only need your `Mii.sav`; you do not have to repeat the setup every time.

The original files are read-only inputs. The converter does not modify your original save or game resource files.

## 3. Convert a Mii into a GLB

1. Click **Open Mii.sav…** and select your backup `Mii.sav` file.
2. Select a resident in **Your characters** or use the character search box.
3. The center panel displays a live interactive 3D preview. Hold the middle mouse button and drag to orbit, scroll to zoom, and use **Fit View** to reset framing. Click **Render preview** to refresh it.
4. Under **Expression / pose**, choose **All 10 variants** (the default). This is recommended for VTuber use. The inline preview shows the Normal expression, while the exported GLB contains all ten expression variants.
5. Select **Export GLB**, choose a location and a filename, and save.

You now have a rigged `.glb` model. The accompanying `.preview.json` gives conversion details and warnings; you do not need that JSON to import the model into MiiTux VTuber.

## 4. Customize before exporting (optional)

- **Edit appearance:** choose visual categories (Face, Hair, Eyes, Brows, Nose, Mouth, Facial hair, Glasses, Makeup and Body). Browse original visual thumbnails, click color swatches or adjust sliders, and preview edits live. The live preview updates when you make a selection. In Hair, adjust compatible front hair, ponytail, attachment position, base and highlight colors, and main/back or front highlights. The saved base hairstyle is retained. Each hairstyle uses its original locally supplied mask or distinct decoration material. Some original masks have no visible colored region; no substitute pattern is invented.
- **Choose clothes:** select a category (shirts, dresses, pants, socks, shoes, accessories, full outfits, or headwear), then a specific clothing type and All styles / Type A / Type B. These filters never limit what a Mii can wear. Search for a style, and click a color swatch. The rotating character preview updates automatically. Choosing a dress removes competing tops/pants; choosing a full outfit clears overlapping pieces.
- **Attach custom GLB:** pick a hand or the back, then drag a local GLB from your file manager onto the drop zone or click to browse. The prop is automatically fitted to the avatar. Select an equipped prop, then choose Move prop, Rotate prop or Resize prop. Left-drag to edit and middle-drag to orbit the character. Use the X/Y/Z rings and sliders for rotation, or the size slider and percentage field to resize. Nearer/Farther and Roll controls adjust the remaining axes. Click Done when it looks right. Supported props follow their attachment joint and honor the selected visibility setting. Animated, skinned or extension-dependent GLBs are not supported by the prop importer.
- **Restore saved:** discard the preview/export overrides and return to the original saved appearance.

The preview is a live rotatable view of a static rigged model, using simplified lighting. Some original game lighting, cloth physics, user-created artwork and unverified combinations cannot be reproduced exactly. Check the preview and export details before using a model. The converter includes the original catalog of supported stock outfit items and their variants; not every possible appearance combination has been independently visually checked.

## 5. Use the exported avatar in MiiTux VTuber

1. Open **MiiTux VTuber** (`MiiTux-VTuber.AppImage`).
2. Click **Add Avatar**, choose your exported `.glb`, save it, and open it from the library.
3. Set up your webcam, microphone and OBS Browser Source there.

The optional `AnimationProduct.bfres` enables original animation previews in the converter and original idle/emote animations in MiiTux VTuber. It is not needed to export a rigged GLB. The Wii `AFLResHigh_2_3.dat` is also not required to convert a Tomodachi save.

### Obtain the optional animation file (CachyOS Linux)

1. Extract the RomFS from your own lawfully obtained copy of Tomodachi Life: Living the Dream, using the matching resource revision.
2. Inside the extracted RomFS, locate `Model/AnimationProduct.bfres.zs`.
3. Open a terminal in that Model folder. The following command is for **CachyOS Linux** (and other Linux distributions with Zstandard installed). If `zstd` is not installed on CachyOS, install the `zstd` package using your package manager.

```bash
zstd -d AnimationProduct.bfres.zs
```

4. The resulting uncompressed file is `AnimationProduct.bfres`. The tested matching resource is 43,903,912 bytes (approximately 41.9 MiB). Keep the original compressed file and the extracted file.
5. In the converter, choose **Animation file…** under the test emote controls and select the uncompressed BFRES. In MiiTux VTuber, select the same file in **Assets**, then reopen your avatar.

These instructions were verified on CachyOS. The original Nintendo animation resource is not included in the application.

The 0.13 update uses the saved skin color for the exposed neck/shoulder mesh instead of the neutral gray material. Previously exported GLBs need to be exported again for this correction.

## Troubleshooting

- **Resource setup reports missing files or a different revision:** choose the parent folder or ZIP containing both matching `romfs` and `exefs`. Check that `main` and `sdk` are present. Do not mix resources from incompatible game revisions.
- **The converter refuses a save:** verify that it is the supported `Mii.sav` backup and that the selected character is not an empty filler slot.
- **A clothing section is gray:** select a compatible outfit or one of its available variants. Some saved outfits depend on additional original game state or custom artwork.
- **The preview or GLB shows warnings:** open **Details** and review the accompanying `.preview.json`. Simplified CPU rendering and unverified combinations may differ from the game.
- **The avatar imports without facial expressions:** re-export using **All 10 variants**, rather than a single pose.
- **The file won't launch:** make sure it is executable, check glibc 2.39+ and x86-64 Linux, or use extract-and-run.

For advanced troubleshooting, run the AppImage with `--check` to verify the existing local resource cache, or `--source-manifest` to list the required source files.

## Credits and distribution

The Universal Converter and its Tomodachi Life support are independently developed by Nemean. The separate MiiTux VTuber app’s classic Wii Mii support is based on the original Windows version of [MiiTuber by 3weeksbuilding](https://github.com/njiedev/miituber).

Original game resources and personal saves must be supplied by each user. The AppImage includes its own application runtime and third-party notices, accessible under **Local assets & credits**. Keep the relevant source code, credits and license notices with public releases. Do not upload the resource setup ZIP, original BFRES/DAT files, extracted game directories, or anyone's personal save alongside the public AppImage.

This is an independent fan project and is not affiliated with Nintendo. Mii and Tomodachi Life are trademarks of their respective owners.

### Saved ponytails and hair attachments

The hair update resolves all 12 original attachment positions and pairs them with the matching back hairstyle. Existing exported GLBs need to be converted again. Static hair shapes and original two-tone masks are preserved; cloth physics and all possible hat overlaps have not been verified. For first-time setup use the updated matching source resource set, not the older bundle.

**Visual Mii editor:** Browse searchable visual part cards rather than numeric drop-downs. Saved hair attachments can be edited using the verified compatible attachment and position choices. Your source save remains untouched; only your GLB output changes.

### Idle preview and dark Aero theme

The character stands naturally with relaxed arms and a gentle, original idle loop in the converter preview. Click **Idle: On** to pause or resume. Prop fitting uses a stationary relaxed pose so placement stays precise. This is preview-only; exported GLBs preserve their original bind pose and do not embed this idle clip. MiiTux VTuber can load the original native animations from your own AnimationProduct.bfres.

### Full-window preview
The main preview and all customization viewers fit the entire avatar to the actual window. Click Fit View or double-click in Orbit mode to reset zoom. Prop dragging retains precise screen-to-model placement.

### Rotate custom props
Choose Rotate prop to reveal the color-coded X/Y/Z rings around your selected prop. Drag a ring or use the three sliders, ±15° buttons, or Reset rotation. The separate view-axis bubble snaps the camera to different sides. Middle-drag always orbits.

### Remember the last save
The converter remembers the path of the last successfully opened Mii save locally and reopens it when launched. Both converter editions share this preference. If the file has moved, use Open Mii.sav to choose it again. No save contents or edits are saved in the preference.

### 30 or 60 FPS live preview
Choose the 30 FPS or 60 FPS option beneath the preview or in the editor. The choice is remembered across both editions. Hardware acceleration uses the installed Linux graphics driver when available; software fallback remains supported with adaptive preview quality. The reported frame rate is measured, not a guarantee on every machine. On the tested RTX 4070, the actual converter reached about 59 FPS at a 60 FPS target and 30 FPS at a 30 FPS target. Exported geometry and rig are unaffected.

### Smooth planted idle preview
Idle now uses a seamless 6.4-second loop, with no vertical bob and stationary feet. A stable image envelope prevents the preview frame from resizing as the character moves. The original exported bind pose and ten facial expressions are unchanged.

### Prop size and hide XYZ
Use the Prop size slider or percentage field (100% = fitted size) to enlarge or shrink the selected prop. Larger/Smaller and Reset size only preserve position and rotation. Hide XYZ toggles the camera bubble and rotation guides; Show XYZ restores them. Sliders remain active while guides are hidden.

### Select equipped props
Choose an item from Select an equipped prop or click its mesh in the preview. Saved rigid wardrobe accessories appear independently from custom hand/back GLBs. Their original joints and textures are preserved. You can resize, move, rotate or hide an equipped saved prop without affecting the others or modifying your save.

### Test emotes (preview only)
Choose **Test emote** below the main preview or in **Attach custom GLB…**. There are sword stances, six sword attacks, sword draw/put-away and punching animations. Play, pause, scrub the timeline, or Stop to return to idle. Equipped props follow their respective attachment joints; no pose or animation is added to the export. Optional native animation playback requires your own decompressed `AnimationProduct.bfres`, selected with **Animation file…**. The archive is not included; the app remembers its local path.

GLB import and export remember their last successful folder separately, even after restarting the app. Both converter editions share the local preferences.

Test emotes return to idle automatically. Hand props default to sword-emote-only visibility; back props default to always visible. Change **Only show during sword emotes** for each custom prop. **Show all props while fitting** reveals hidden equipment for editing. New GLB exports contain the MiiTux VTuber accessory visibility metadata; other GLB viewers may display all props.

Rear scalp clearance adapts the original base hairstyle to the selected face shape, correcting shallow hairline intersections in preview and export. Original mesh indices, skin weights, UVs and attachment shapes remain intact. Some original ponytail variants have deliberately blunt tips.

The Hairstyle picker is hidden. The saved base hairstyle is retained, including earlier edited projects. Compatible front hair, ponytail, attachment position, base color, highlight color, and both highlight toggles remain available.

### Editable Mii projects
Hold and drag the middle mouse button to orbit the character in all 3D previews, independently of prop editing. **Save edited Mii…** saves a separate .miitux project with appearance, clothing, expression and prop edits. **Open edited Mii…** reopens that file or a previous .preview.json report. GLB exports also create an editable .miitux companion. The project references the original Mii.sav and any custom GLB files; retain the source save and props, and relink them if moved. The original save is never written.

### Guided tutorial
Click **Tutorial** at the top of the converter, or follow the first-launch tour. Nemean and Esmae explain eleven chapters, including import, camera controls, appearance, clothing, Model to GLB, props, test emotes, editable projects and GLB export. Next, Previous, Replay dialogue and the chapter selector are available. Rendered guide animations are bundled in the AppImage, so no local guide cache is required. If a bundled image cannot be loaded, the tutorial falls back to original vector guide illustrations and remains fully functional.

The tutorial now responds to your tool selections; browsing or selecting a Mii does not show a bubble. Esmae only introduces herself once during the first-launch or explicitly opened tutorial, never in individual tool tips. She speaks gently at a slower pace. Appearance features, clothing categories and prop/emote tools have contextual explanations. Nemean and Esmae appear with short, contextual animated speech bubbles inside the main converter or the active editor. Open the appearance, clothing, prop or emote tools for tips specific to that section. Dismiss closes a bubble; Tips off disables automatic tips, and clicking Tutorial re-enables them. The bundled guides stand, gesture and speak as text appears. Each contextual dialogue selects a pose or gesture, plays it once and then rests. The next tab can choose a new animation. Resizing does not repeatedly trigger the same tip during a fitting session. Esmae picks between two greeting waves. The main walkthrough has its own farewell animation. The final thank-you shows both guides, reminds you that the app is still in beta, and offers Back to main menu. The original vector guide fallback remains available if bundled guide assets are missing or damaged.

The interface uses a static black Frutiger Aero theme with rounded glass buttons. Decorative water and bubbles have been removed; the Mii preview and tutorial animations remain available. Buttons brighten on hover. A guide temporarily highlights the specific control mentioned in their dialogue, then restores it when the dialogue changes or closes.

**Guide voices:** Two original, low-volume retro 8-bit text blip voices (a gentle higher pitch for Esmae and lower pitch for Nemean) play as the tutorial text appears and drive the guides’ mouth animation. Text and blips are timed together at about 30 characters per second for Esmae and 42 for Nemean. Click Voice: On/Off to mute or unmute; the setting is remembered. Voice clips are bundled, require no download, and use the available Linux PipeWire, PulseAudio or ALSA player. The rendered mascot portrait animation sheets and manifest are included with the application.

During the walkthrough, following the highlighted import, appearance, clothing or prop controls pauses the main tutorial. Completing the editor with Done acknowledges the completed task in the guide’s own voice and resumes at the next corresponding chapter; Cancel resumes the current chapter without claiming success. Stopping the test emote and successfully saving an edited project also advance their corresponding walkthrough chapters. Browsing Miis outside the walkthrough never opens a chat bubble.

### Built-in Model to GLB
Click **Model to GLB** in the top bar to convert common formats including OBJ, DAE, FBX, GLTF, GLB, STL and PLY, or a ZIP containing a supported model. Nemean guides you through import, preview, export, and returning to your Mii, with animated dialogue and highlighted controls. The main tutorial includes this optional step; you can skip it if you already have a GLB. Browse or drop a model or ZIP archive, select its model, preview and export a self-contained GLB, then click Back to MiiTux. The exported GLB is available in Attach custom GLB; its folder is remembered. The original model and save remain unchanged. The bundled Assimp importer runs in a network-isolated sandbox. The standalone Model to GLB app remains available separately.
