# Car Stereo

**Version 0.3.1** for Half Grip 0.419, a [HalfGripTools](https://github.com/4l3x4nd3r0/HalfGripTools) mod (1.0.6 or newer).

A CD stereo built into your car's cockpit. It sits left of the steering wheel, and a CD wallet hangs on the sun visor with one disc for
each song of the game's soundtrack plus one disc, **MY**, that plays your own songs from a folder on your computer. You work it with
the cockpit hand and the mouse wheel.

**Mouse only:** the stereo can't be worked with a gamepad yet.

![The stereo and the CD wallet in the cockpit](docs/screenshot.jpg)

## Using it

- **Put a disc in:** point the hand at the wallet on the visor (the disc under it slides out a little), grab it, carry it to the
  stereo and let go: it slides into the slot. Its sleeve stays empty while it's out.
- **Left knob:** point the hand at it and turn the mouse wheel for the volume (up is louder). Click it to pause or play. The game's
  Music volume applies on top.
- **Right knob:** turn the mouse wheel over it for the next disc (up) or the previous one (down). On MY it changes song instead, and
  after the last song it starts again from the first. Going back more than 3 seconds into a song starts that song again first, on
  any disc.
- **Take a disc out:** click the right knob. The disc comes half out of the slot; grab it and drop it on the visor to put it away,
  or let it fall: once it's out of sight it's back in its sleeve. A disc dropped anywhere but the stereo or the visor falls the same
  way. Dropping a new disc in swaps it for the one playing.

The stereo replaces the race music. Until you pick a disc it plays the song the game would have played, so the race sounds as it
always did. Your own disc (MY) stays in from race to race (until you quit the game), carrying on with its songs; with a soundtrack
disc in, or none, the next race starts with that track's own song.

The soundtrack discs are Forest, Neon, Neon 2 (Tokyo's second song), Factory, Stadion and Winter, found in the game itself. Nothing
is copied into the mod.

## Your own songs

Put `.ogg`, `.mp3`, `.wav` or `.aiff` files in **`Music\Half Grip`** in your user folder (made when the game starts),
or point `Music.Folder` in the config at any folder. They play in file name order, so number them (`01 ...`, `02 ...`) to set it, or
turn on `Music.Shuffle`. The mod only reads that folder: it never writes to it or anywhere else.

## Install

### Easy way: the HalfGripMods installer

1. Download `HalfGrip-Mods-Installer.exe` from the newest release of
   [HalfGripMods](https://github.com/4l3x4nd3r0/HalfGripMods/releases) and double-click it. If Windows says "Windows protected
   your PC", press **More info**, then **Run anyway**. It finds the game through Steam (or asks for its folder) and installs
   BepInEx and HalfGripTools for you.
2. Close the game. Press **+ ADD** and paste this link to the mod's folder:
   ```
   https://github.com/htubdawg/HalfGripStereo/tree/main/Stereo
   ```
   Then press **INSTALL** on the Car Stereo's card.
3. Start the game from Steam. The first start takes a little longer while the mods compile.

**CHECK NOW** in the installer looks for updates.

### By hand

Install BepInEx 5 and [HalfGripTools](https://github.com/4l3x4nd3r0/HalfGripTools) 1.0.6+ as its README says. Then copy only the
`Stereo` folder into `<game>\BepInEx\HalfGripMods\`, so that `mod.json` sits directly in `HalfGripMods\Stereo\`, not the whole
repository download.

## Settings

`BepInEx\config\halfgrip.stereo.cfg`. Changes to the stereo's place take effect as soon as the file is saved, even mid-race.

| Setting | Default | |
|---|---|---|
| `Stereo.Enabled` | true | Off: no stereo, the game's own music |
| `Stereo.OffsetX` / `OffsetY` | 0.4 / 0 | Move the stereo (cockpit units, a cockpit pixel is about 0.05) |
| `Stereo.Lean` | 3 | How far the stereo's left side leans right over its height, in cockpit pixels (its sides run toward the middle of the view, the face stays square on; 0 a plain rectangle) |
| `Visor.Shown` | true | The CD wallet on the visor |
| `Visor.ScreenX` / `ScreenY` | 0.3 / 0.87 | Where the wallet sits on the screen |
| `Visor.PopOut` | 12 | How far the disc under the hand comes out of the wallet (cockpit pixels, 0 to 16) |
| `Music.Folder` | (empty) | The MY disc's folder; empty is `Music\Half Grip` |
| `Music.Shuffle` | false | Shuffle the MY disc |
| `Music.Volume` | 7 | The left knob (0 to 10), saved as you turn it |
| `Music.Loudness` | 1 | The stereo at full volume against the game's own music |
| `Display.Lit` | true | Light the stereo like the cockpit; turn off if it doesn't show |
| `Debug.VerboseLog` | false | Write what the stereo finds and does to `BepInEx\LogOutput.log` |
