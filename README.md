# Call of Duty: Ghosts for iPhone and iPad · Build your own IPA

Build **Call of Duty: Ghosts** (Xbox 360, 2013) as a native iOS app from your own discs. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT. This port covers the campaign only.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#CODGhostsiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Ghosts on PortLibrary](https://portlibrary.com/port/call-of-duty-ghosts-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/CODGhostsiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Call of Duty: Ghosts already selected. The game files have to come from discs you own.

## What you need

- A free GitHub account
- Both Xbox 360 discs as full, unpacked ISO images. Disc 1 is enough for the build, but the game also needs one package from Disc 2
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool
- A computer with Python 3 to copy the package out of Disc 2

| Disc | Media ID | Version | Used for |
| --- | --- | --- | --- |
| Disc 1, Game Disc | `3CC5A411` | 0.0.0.5 | `default.xex` for the build, and the ISO to play |
| Disc 2, Install Disc | – | – | One package with the loading films and textures |

Other revisions are refused, because the files are checked by SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `CODGhostsiOS`. This imports the port and creates a draft release.
3. **Get `default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#CODGhostsiOS), tap **Choose ISO from Files** and pick your Disc 1 image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box, then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took about a minute and a half. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Copy the package out of Disc 2. On a computer, download this repository and run this in its `port` folder:

   ```sh
   python3 tools/extract_install_content.py '/path/to/Install Disc.iso' packages
   ```

   It writes one file, `8C7CB7BEC20F69AFB35D9D2461CD7C528BD1714141` (2.1 GB).
2. Sign the IPA and install it.
3. Copy these two files into the app's Documents folder:
   - your Disc 1 image, named exactly `COD Ghosts.iso`, with the space
   - `8C7CB7BEC20F69AFB35D9D2461CD7C528BD1714141`
4. Open the app. The first launch installs the package, deletes the copy and prepares the shaders. On an iPhone Duo this took about 10 seconds.
5. On the brightness and margin screens, move the slider first. **A** only works after that.

Use a gamepad or the touch controls. Tap **Layout** to move the buttons. The opening film cannot be skipped the first time.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| iPhone Duo | The first 22 minutes of play averaged 59.6 FPS against the game's cap of 60. New scenes ran at 34 to 60 FPS while their shaders were built |
| Campaign | The opening mission was played on the iPhone Duo and the start of the second on a Mac. Nothing after that has been tried |
| Saves | Checkpoints and **Resume Game** work, also after quitting the app |
| Multiplayer and Squads | Not supported. Choosing Multiplayer closes the game |
| Online | Xbox LIVE features are not available |

A new effect can pause the game the first time it is drawn. The longest pause measured was 3.4 seconds. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" in the guide | Choose the full ISO of Disc 1, not Disc 2 or an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `default.xex` to the `game-input` release with its original name, then run the build again |

## Keep game files private

`default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Call of Duty and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
