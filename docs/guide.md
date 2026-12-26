# Nightstack user guide

[Taking the photos](#taking-the-photos) · [Your first picture](#your-first-picture) · [Adjusting](#adjusting) · [The sky mask](#the-sky-mask) · [Star trails](#star-trails) · [Meteors](#meteors) · [Panoramas](#panoramas) · [Ground from other photos](#ground-from-other-photos) · [Hydrogen and oxygen](#hydrogen-and-oxygen) · [PixInsight's tools](#pixinsights-tools) · [Labels](#labels) · [Exporting](#exporting) · [Time-lapse](#time-lapse) · [Working with an AI assistant](#working-with-an-ai-assistant) · [Shortcuts](#shortcuts) · [When something goes wrong](#when-something-goes-wrong)

## Taking the photos

- Use a tripod or a star tracker, and shoot **RAW**.
- Take many photos with the same settings, one right after the other. More photos means less grain: four times as many gives about half the grain.
- Focus on the stars by hand and leave the focus alone.

Two kinds of extra photos help, but you don't need them:

| | What they fix | How to take them |
|---|---|---|
| **Lens-cap shots (darks)** | Glow and bright dots from the sensor. Most useful with long exposures, high ISO and warm nights. | Right after your sky photos: lens cap on, same ISO and exposure time. 10 or more. |
| **Even-light shots (flats)** | Dark corners and dust spots. Most useful with a lens used wide open. | A white wall or a tablet showing white, same lens, aperture and focus. |

They must come from the same camera as your sky photos and be the same kind of file: FITS shots go with FITS photos, camera RAW shots with camera RAW photos. If some can't be used, the list on the left says so; click it to see why.

For astro cameras (FITS and XISF files), Nightstack also uses bias frames and dark flats.

## Your first picture

1. **Drop the folder** on the window, or choose File ▸ Open Folder…
2. Nightstack sorts the photos into sky photos, lens-cap shots and even-light shots, and starts stacking by itself. If it finds a panorama or more than one set of photos, it asks first.
3. Check the list on the left. To leave a photo out, select it and press Delete. The file on your disk is not touched.
4. When the picture is ready, press **C** to compare it with a single photo.

## Adjusting

The Adjust tab is on the right. A small **A** beside a slider means Nightstack chose the value. Move the slider to choose your own, and double-click it to go back to Auto. The picture follows as you move.

Under the histogram, three numbers describe the stars of a finished stack: **Eccentricity** (0 is perfectly round, up to about 0.4 looks round), **FWHM** (how wide a star is, smaller is sharper) and **SNR** (how clearly the stars stand out from the grain, higher is better).

- **Look:** Natural keeps the light as it was. Vivid gives a deeper sky and a stronger Milky Way.
- **Glow:** takes out the dome of light over towns. Lower it to keep more of the natural glow at the horizon.
- **Remove streaks:** takes out planes and satellites.
- **Ground light:**
  - *Even* averages all the photos.
  - *Light painting* keeps light that only some photos have, such as a torch.
  - *No passing lights* takes that light out, for example a car's headlights.
- **Denoise:** 20 is a gentle start. Very high values smear faint stars and the ground.

**Crop tab (K):** *Everything* keeps all the sky your photos saw. *Fit* trims the uneven edges. Drag outside the corners to straighten.

## The sky mask

Nightstack finds the border between sky and ground by itself. Press **O** to see it. If a tree or a roof is on the wrong side, choose **Edit Sky Mask…**, click the part, then **Make Sky** or **Make Ground**. There is a brush for small corrections.

Dashed outlines mark areas worth checking.

## Star trails

Choose **Star Trails** instead of Sharp Stars. This needs photos from a fixed tripod, because on a tracker the stars stay still. *Join the gaps* turns dotted trails into smooth lines.

## Meteors

Open the **Meteors** tab and turn on **Keep meteors**. Nightstack looks through every photo, tells meteors from planes and satellites, and lists what it found. Tick the ones you want, and set how bright they are.

## Panoramas

Take several overlapping positions, with two or more photos at each. Drop the folder: if Nightstack recognizes a panorama, choose **Make Panorama**. If it doesn't, use File ▸ New Panorama…

In the **Shape** tab, *Arch* suits a Milky Way from horizon to horizon. *Flat* suits parts of the sky under about 100°.

## Ground from other photos

Choose File ▸ **Foreground from Other Photos…** to put the ground of other photos, for example from the blue hour, under your finished sky.

1. The stacked photo is already chosen. You can also choose another finished picture.
2. Add the photos of the foreground. They need to show the ground and some sky above it. Several side by side are joined.
3. Press **Prepare**. Nightstack lines the ground up with your picture.
4. Drag the foreground to move it, and use the sliders for its size, light and edge.
5. Press **Save…**. This makes a new file.

## Hydrogen and oxygen

If you have finished stacks from an astro camera (FITS or XISF), add them under **Red clouds (Hα)**. Nightstack places them by their stars and adds the glowing clouds, without the extra stars. With a dual-band filter it can add oxygen as well.

You can add them all at once or one after another. Each time, Nightstack places all of them again, so the red clouds go away for a moment and come back with the new ones in.

## PixInsight's tools

If you have PixInsight with BlurXTerminator or NoiseXTerminator, Nightstack can run them on your picture. In the Adjust tab, open **Integrations ▸ PixInsight** and turn on **BlurX** (makes the stars round) or **NoiseX** (takes out grain). PixInsight works in the background, and the picture changes when it is done, usually in under a minute.

## Labels

Press **L** to draw constellations and names over the picture. They are saved into the exported file as shown. The "Flat for editing" file and time-lapses never have them.

## Exporting

Press **⇧⌘E**.

| Choose | You get |
|---|---|
| **Keep editing in another app** | 16-bit TIFF that looks as shown |
| **Ready to share** | JPEG that looks as shown |
| **Flat for editing** | 16-bit TIFF with all the tones and low contrast. It looks grey until you edit it. |

## Time-lapse

Press **⌥⌘E**. Each picture is made from a few photos in a row. Star trails and meteors can also build up from the first picture to the last. You get a folder of pictures and, if you like, a 4K movie.

## Working with an AI assistant

An assistant on your Mac, such as Claude, can add photos, move the sliders and look at the picture for you. In Settings, turn on **Let an AI assistant control Nightstack** and choose the one folder it may save pictures to. For Claude Code, the command to run once is shown there.

The assistant sees the picture you are working on. It never writes over a file that is there.

## Shortcuts

| Key | What it does |
|---|---|
| ⌘O | Open a folder |
| ⇧⌘O | Add photos |
| ⌘Return | Stop stacking, or start again |
| C | Compare with one photo |
| O | Show the sky mask |
| K | Crop and straighten |
| L | Labels |
| ⌘9 / ⌘0 | Zoom to fit / actual size |
| Delete | Leave the selected photos out |
| ⇧⌘E | Export |
| ⌥⌘E | Time-lapse |

## When something goes wrong

- **"Could not line up the stars."** The photos may be out of focus, mostly cloud, or not of the night sky. Leave out the bad ones and try again.
- **The ground is blurred.** Turn on *Keep the ground sharp*. It needs at least 4 photos.
- **Stars trail near a tree or roof.** Check the sky mask there and correct it.
- **There is not enough free space.** Large sets need working space on your Mac's disk while they are stacked.
- **Nightstack closed by itself.** The next time you open it, it offers to report the crash. You see everything in the report before anything is sent.

Still stuck? Choose Help ▸ **Report a Problem…** in Nightstack.
