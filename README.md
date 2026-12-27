# MiiTux Universal Converter

Want to bring your own Tomodachi Mii into MiiTux? I made Universal Converter to turn residents from Tomodachi Life: Living the Dream into rigged GLBs. You can also customize your Mii and convert other 3D models into props.

**It's free, open source, and I will NEVER charge for this.**

## Download

| Linux x86-64 | Windows x64 |
| --- | --- |
| [⬇ Download AppImage](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/download/v0.15.0-rc39-guides.1/MiiTux-Universal-Converter-Linux-Hairfix.AppImage) | [⬇ Download Windows ZIP](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/download/v0.15.0-rc39-guides.1/MiiTux-Converter-Windows-x64-Bundled-Guides.zip) |

[All downloads and source code](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/tag/v0.15.0-rc39-guides.1)

On Linux, mark the AppImage executable and open it. If mounting fails, run it with `--appimage-extract-and-run`. On Windows, extract the ZIP before running the app.

## First-time setup

To convert your Tomodachi Mii, you'll need a matching game resource folder and a backup of your own Mii save. The converter checks the Product.100 resources (RomFS and ExeFS), then prepares the data locally.

1. Open Universal Converter and select your matching resource folder or ZIP when it asks.
2. Let it finish setting up the resources.
3. Open your backup of `Mii.sav`, then pick the resident you want to use.

You only have to prepare the game resources once. Original game archives, DAT/BFRES files, and personal saves are not included with the app. Use your own lawfully obtained copies.

## Make your Mii look the way you want

- Change hair colors, appearance options, outfits and accessories.
- Add custom props to your Mii. Adjust size, position and rotation in the preview.
- Preview idle poses and test emotes.
- Save your edits as a separate project and return to them later without changing your original save.

Nemean and Esmae will show you around if you open the tutorial.

## Model to GLB

Got a 3D model you want to use as a prop? Open **Model to GLB** inside the converter. You can import supported models or ZIPs, preview them, and export a self-contained GLB.

Supported formats include OBJ, DAE, FBX, GLTF, GLB, STL and PLY. Advanced material effects may be simplified; animated or skinned props may need a static export first.

## Using your Mii in MiiTux VTuber

1. When you finish customizing, choose **All 10 variants** and export your rigged GLB.
2. Open [MiiTux VTuber](https://github.com/NemeanTuT/MiiTux-VTuber).
3. Choose **Add Avatar**, import the GLB, save it, and open the studio.

If you want the original in-game idle animations and emotes, provide your own matching decompressed BFRES. It isn't needed just to export the GLB.

## Windows and Linux

Linux was tested on CachyOS (glibc 2.39 or newer). For Windows, run `MiiTux-Converter.exe` and keep the `_internal` folder beside it. The Windows build is an unsigned experimental beta and still needs native hardware testing.

I'm not going to pretend every system or every model will work perfectly. If you get an error, let me know so I can fix it.

## Feedback

[Report a bug](https://github.com/NemeanTuT/MiiTux-Universal-Converter/issues) or read the [full setup guide](USER-GUIDE.md) for more help.

## Building from source

The matching Linux and Windows source ZIPs are in the [release](https://github.com/NemeanTuT/MiiTux-Universal-Converter/releases/tag/v0.15.0-rc39-guides.1), with dependency and build instructions. You don't need the source code to run the app.

## Credits

Universal Converter and Tomodachi Life support developed independently by Nemean. For the classic Wii Mii side of the companion VTuber app, credit goes to [3weeksbuilding](https://github.com/njiedev/miituber) and the Mii research community. Third-party notices are included with the application and source.

This is an independent fan project and isn't affiliated with Nintendo.
