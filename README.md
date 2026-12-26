# Nightstack

**Nightstack turns a folder of night-sky photos into one clean picture, on your Mac.**

Drop the folder on the window. Nightstack sorts the photos, lines up the stars, lines up the ground separately so that both stay sharp, and combines everything into one picture with far less grain. Then you adjust it with a few sliders and export it.

![Orion and the Geminid meteors over mountains](docs/images/orion-geminids.jpg)

*Orion and the Geminids, 13 December 2026. 619 photos of 10 seconds from a fixed tripod, 24 mm f/1.8, with hydrogen added from a second camera.*

> [!NOTE]
> Nightstack is in beta. Keep your original photos, as you always should.

## Download

Get the latest version from the [Releases page](../../releases/latest).

**You need** a Mac with Apple silicon (M1 or later) and macOS 26 or later.

1. Download `Nightstack.dmg` under **Assets**.
2. Open it and drag Nightstack onto Applications.
3. Open Nightstack and drop a folder of photos on the window.

When a newer version is out, an **Update Available** button appears at the bottom of the sidebar. It shows what's new and opens the download page. Download the new version, quit Nightstack, drag the new one onto Applications and choose **Replace**.

GitHub adds two "Source code" files to every release. They hold only this page and the guide, not the app or its code. You don't need them.

## What it does

- **Sharp stars and a sharp ground.** The sky moves during the night and the ground doesn't. Nightstack finds the sky by itself and lines up the two separately.
- **Star trails**, with the gaps between photos closed and planes and satellites taken out if you like.
- **Milky Way panoramas** from several positions, drawn as an arch or flat.
- **Meteors.** Stacking normally removes them. Nightstack finds them in the single photos and puts each one back at its place among the stars.
- **Ground from other photos.** Took the landscape at blue hour? Blend it in under the stars, with its light matched to the night.
- **Hydrogen and oxygen** from an astro camera or a dual-band filter, added to your color picture.
- **Constellations and names** drawn over the sky, if you want them.
- **Time-lapses**, including star trails or meteors that build up photo by photo.
- **PixInsight integration.** Have BlurXTerminator or NoiseXTerminator in your PixInsight? Nightstack can run them for you.
- **Your AI assistant**, if you want one: connect Claude, for example, and ask it to stack and adjust for you. This is off until you turn it on in Settings.
- **Circular fisheye** photos.
- **Light on the ground**, your choice: keep light painting, or take out a passing car's headlights.

![The whole sky with Geminid meteors through a fisheye lens](docs/images/fisheye-geminids.jpg)

*The whole sky during the Geminids, through a 6 mm fisheye lens.*

## Which photos work

Camera RAW files work best (NEF, CR3, ARW, RAF, DNG and others). TIFF, JPEG, FITS and PixInsight XISF files work too. One sky photo is enough to start; several of the same sky are stacked for less grain. To keep the ground sharp you need at least 4.

## Your photos stay yours

Everything happens on your Mac. Nightstack doesn't upload your photos, and it never changes or deletes the files you give it. If you connect an AI assistant yourself, that assistant gets to see the picture you are working on.

Once a day, Nightstack asks GitHub whether there is a newer version. Nothing about you or your photos is sent, and you can turn this off in Settings.

## Guide

- [User guide](docs/guide.md)
- [What's new](CHANGELOG.md)

## Problems and ideas

In Nightstack, choose **Help ▸ Report a Problem…** or **Help ▸ Request a Feature…**, write what you want to say and press **Send**. You need no account, and you see everything that goes into it. Only the maker of Nightstack can read it. Leave your email there if you want an answer.

You can also [open one here](../../issues/new/choose) with a GitHub account. Everyone can read those, so don't attach photos you want to keep private.

## License

© 2026 Marcin Gierlak. All rights reserved.

Nightstack is free to use, and the pictures you make are yours. You may not sell it, change it or hand out copies. To share it, send people the link. It is not open source, so its code is not here. It comes as it is, without any warranty.

Nightstack uses some open-source parts. Their notices are in the app, under Acknowledgments.
