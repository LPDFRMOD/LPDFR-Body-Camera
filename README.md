<p align="center">
  <img src="images/banner.jpg" alt="LPDFR Body Camera: a camera on your officer’s chest, for GTA VI story mode" width="100%">
</p>

<p align="center">
  <a href="https://github.com/LPDFRMOD/LPDFR-Body-Camera/releases/latest"><b>⬇ Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#the-menu">Menu</a> ·
  <a href="#move-the-camera">Move the camera</a> ·
  <a href="#something-wrong">Something wrong?</a> ·
  <a href="https://discord.gg/nenkF5Sz7C"><b>💬 Discord</b></a> ·
  <a href="https://github.com/LPDFRMOD/LPDFR-Body-Camera/issues">Report a bug</a>
</p>

# LPDFR Body Camera

**A body camera for your officer in [LPDFR](https://github.com/LPDFRMOD/LPDFR)**, the police mod for GTA VI story mode. It
hangs on your chest, turns itself on when something happens, and puts its stamp on your screen. What it records is evidence in
LPDFR's career mode.

> [!IMPORTANT]
> **Get the newest [ViceHook](https://github.com/0x000NULL/vicehook/releases/latest) first.** You need **0.36.0 or newer**, and
> it **isn't in this download**. The first line of `mods\ViceHook.log` says which one you have. [How to install](#install)

---

## What it does

- **You wear it.** A real 3D camera on your officer's chest, modeled after an Axon Body 4, with a light ring that blinks red while
  it records.

<p align="center">
  <img src="images/angles.jpg" alt="The body camera from the front, at an angle, from the side and from the back" width="100%">
  <br><sub>The camera’s 3D model. Rendered outside the game.</sub>
</p>

- **It records by itself**: on the way to a call and on scene, on traffic stops, with someone detained or in custody, in a
  pursuit and in a 10-99. It stops 30 seconds after it's over. You can also record the whole shift, or only when you press it.
- **Shots start it too.** When you or an officer beside you fires a gun or a taser, it starts by itself, however you've set it.
  Only when it's switched off it stays off.
- **Officers wear one too.** Your partner and the backup near you have the same camera on their chest, with their own light.
- **It's evidence.** In LPDFR's career mode your footage goes into your suspects' cases, and into complaints about you and your
  hearings. It can clear you, and it can prove you wrong. It keeps the 30 seconds before it starts.
  [How that works](https://github.com/LPDFRMOD/LPDFR/blob/master/docs/wiki/Career-and-BOLOs.md#discipline)
- **Its button.** Your officer reaches up and presses it: two quick taps to start the camera, one long press to stop it.
- **Its tones.** Two short tones and two short buzzes when it starts, the same again every two minutes so you know it's still
  recording, and one long tone when it stops. Your controller vibrates with it. Stealth mode turns all of it off, and the light
  too.

<p align="center">
  <img src="images/tones.jpg" alt="Two taps start it, with two short tones and two short buzzes. The same again every two minutes. A long press stops it, with one long tone" width="100%">
  <br><sub>The tones as you hear them, drawn from the sounds in the plugin.</sub>
</p>

- **Its stamp.** While it records, the top right corner of your screen shows the date and time, the camera's name and serial
  number, and your callsign with what you're doing. On foot, and in vehicles too if you want.

<p align="center">
  <img src="images/stamp.jpg" alt="A traffic stop at night. In the top right corner: the date and time, Exon Body 3 with a serial number, 1-Vice-1 / TRAFFIC STOP, and a yellow wheel" width="100%">
  <br><sub>The stamp as the plugin draws it. The picture under it is our own, not from the game.</sub>
</p>

- **Put it where you want it.** Zoom in on your officer and drag the camera to its place. Each uniform keeps its own.

It doesn't save any video. To keep a clip, record your screen as you always do. For a complaint in career mode, LPDFR keeps up to
ten pictures of your screen. They stay on your PC.

---

## Install

You need:

| | Which one | Where |
| --- | --- | --- |
| **ViceHook** | **0.36.0 or newer** | [ViceHook's download page](https://github.com/0x000NULL/vicehook/releases/latest) |
| **LPDFR** | **0.9.12 or newer** for everything here. It also runs on 0.9.11, [with less](#something-wrong) | [LPDFR's download page](https://github.com/LPDFRMOD/LPDFR/releases) |
| **vicerpf's mod loader** | 0.2.8 or newer | [0.2.8, the one we tested](https://github.com/0x000NULL/vicerpf-modloader/releases/tag/v0.2.8) |

The mod loader is what shows the camera on your chest. Without it, everything else still works.

**Close the game first.** Then:

1. **Update ViceHook**, even if you already have one: download `ViceHook-<version>-windows-x64.zip`, and copy **`bin\ViceHook.dll`**
   from it into your `mods` folder, over the old one.
2. Install or update **LPDFR**: copy `LPDFR.asi` into the same `mods` folder, and its `cards` folder into `mods\\lpdfr`.
3. Download **`vicerpf_mods.dll`** and put it in the same `mods` folder. Do you have 0.2.8 or newer already? Keep yours.
4. Download **`LPDFR-Body-Camera-1.0.1.zip`** from the [releases page](https://github.com/LPDFRMOD/LPDFR-Body-Camera/releases/latest),
   and copy the two folders in it, **`lpdfr`** and **`loose`**, into your `mods` folder. If Windows asks, let it merge the folders.
5. Start the game and go on duty.

These files should be there now:

```
mods\ViceHook.dll
mods\LPDFR.asi
mods\vicerpf_mods.dll
mods\lpdfr\plugins\Bodycam.dll
mods\loose\lpdfr_bodycam\stream\prop_am_camera_battery_01a.zdr
mods\loose\lpdfr_bodycam\stream\prop_am_camera_charger_01a.zdr
```

> [!NOTE]
> **Restart the game after copying.** The game reads the camera's model only when it starts, so reloading with Insert isn't
> enough.

**Where is the `mods` folder?** With VODKA it's next to `vodka.exe`. With larp it's `%LOCALAPPDATA%\larp\mods`. It's the
folder your `LPDFR.asi` is in.

**Updating:** close the game and copy the two folders again. Your settings are kept.

**Removing:** delete `mods\lpdfr\plugins\Bodycam.dll`, `mods\lpdfr\plugins\Bodycam.ini` and `mods\loose\lpdfr_bodycam`.

---

## The menu

Open LPDFR's police menu (**M**, or **LT + D-pad →**) and choose **Plugins**.

| Row | What it does |
| --- | --- |
| **Body camera** | **Auto**: records calls, stops, pursuits and custody by itself. **Always**: the whole shift. **By hand**: only when you press it. **Off**: it's switched off. A shot or a taser starts it in every mode but Off |
| **Press its button** | Starts recording, or stops it. Shown while you're on duty |
| **Stealth mode** | No tones and no light on the camera. It still records |
| **Tone volume** | How loud its tones are: 30, 60 or 100%. Hidden in stealth mode |
| **Stamp in vehicles** | Shows the stamp while you drive too. Off: on foot only |
| **Camera on your chest** | Wear the camera itself, or don't. **Not installed** means the game doesn't have its model: [see below](#something-wrong) |
| **Officers' cameras** | The officers with you wear one too, or don't |
| **Move the camera** | Zooms in so you can put it somewhere else. Shown while you wear it |

A few more settings are in `mods\lpdfr\plugins\Bodycam.ini`: `volume` (0 to 100, for something between the three), `press` (`0`: your
officer doesn't reach for the button) and `pad_vibration` (`0`: your controller doesn't vibrate with it). Close the game before
you change them.

---

## Move the camera

Go on duty, get out of your car, and choose **Move the camera**. The view zooms in on your officer. The three arrows on the
camera are the ways it can go.

<p align="center">
  <img src="images/move-the-camera.jpg" alt="The camera up close with three arrows on it, and the buttons to move and turn it" width="100%">
  <br><sub>The arrows and buttons as the plugin draws them, over the camera’s 3D model.</sub>
</p>

**Mouse**

| Do this | To |
| --- | --- |
| Drag an arrow | Move it along that arrow |
| Drag the camera | Slide it across your chest |
| Drag a ring (after **Tab**) | Turn it around that ring |
| Drag the camera (after **Tab**) | Roll it like a ball |
| Drag beside it, or drag with the right button | Look around |
| Scroll | Zoom |

You can also click the buttons at the bottom of the screen.

**Keyboard and controller**

| | Keyboard | Xbox | PlayStation |
| --- | :---: | :---: | :---: |
| Sideways, up and down | arrow keys | left stick | left stick |
| Forward, back | **W**, **S** | **RT**, **LT** | **R2**, **L2** |
| Switch between Move and Rotate | **Tab** | **X** | **Square** |
| Look around | **A**, **D** | right stick | right stick |
| Zoom in, out | scroll wheel | **RB**, **LB** | **R1**, **L1** |
| Small steps | | D-pad | D-pad |
| Back to the usual place | **R** | **Y** | **Triangle** |
| Keep it | **Enter** | **A** | **Cross** |
| Cancel | **Backspace** or **Esc** | **B** | **Circle** |

In Rotate, the same keys and sticks turn, tip and roll it. If you get hurt or knocked over, the view closes by itself and
keeps what you did.

> [!NOTE]
> **Did you move it on a woman officer with 1.0?** It stays exactly where you put it. Since 1.0.1 its usual place is against
> her shirt: to get that, choose **Move the camera** and press **R** (**Y**, or **Triangle**), then keep it.

---

## Something wrong?

Open `mods\lpdfr\lpdfr.log` with Notepad and search for `Bodycam`.

| What you see | What the log says | What to do |
| --- | --- | --- |
| No rows in the menu | nothing about Bodycam | Check that the file is `mods\lpdfr\plugins\Bodycam.dll`, and that it's on under **Plugins** in the police menu |
| No camera on your chest | `the mod loader (vicerpf_mods.dll) isn't running` | Put `vicerpf_mods.dll` in the `mods` folder and restart the game |
| No camera on your chest | `this ViceHook can't say` | Your ViceHook is too old. [Get the newest](https://github.com/0x000NULL/vicehook/releases/latest) |
| No camera on your chest | `the camera's files: 0 of its 2 files` | The `loose` folder isn't in the `mods` folder, or you haven't restarted the game yet |
| No camera on your chest | `the game closed within seconds of putting the camera on` | The game crashed the first time you wore it, so it stays off. To try again, turn on **Camera on your chest**. If it crashes again, leave it off and tell us |
| LPDFR's screen stays visible while you move it | `LPDFR's screen stays: this LPDFR is too old` | Normal with LPDFR 0.9.11. [Update LPDFR](https://github.com/LPDFRMOD/LPDFR/releases) |
| Your footage isn't in your cases or complaints | `this LPDFR can't use it as evidence` | Update LPDFR to 0.9.12 or newer. It's also only for career mode |

When all is well, the log says `the camera's files: 2 of its 2 files`, and then `the camera is on`.

**Still stuck?** [Open an issue](https://github.com/LPDFRMOD/LPDFR-Body-Camera/issues) and add `mods\lpdfr\lpdfr.log`,
`mods\ViceHook.log` and `mods\vicerpf_mods.log`. Or ask on [Discord](https://discord.gg/nenkF5Sz7C).

**Good to know**
- The model takes the place of two small props of the game: a camera charger and a camera battery. If you see one of those
  somewhere in Leonida, it looks like a body camera.
- It's made for story mode.

---

## Please don't re-upload it

LPDFR Body Camera is free, but it's **closed source**: this page has the download, not the code. Play with it, and make all
the videos and streams you want. Please don't upload it anywhere else, put it in a mod pack, sell it or change it.
**Share the link to this page instead**, so everybody gets the newest one. The rules are in [LICENSE.txt](LICENSE.txt).

## Credits

Made by **LPDFRMOD** for [LPDFR](https://github.com/LPDFRMOD/LPDFR). It runs on **ViceHook**, and the model gets into the
game through **vicerpf's mod loader**, both by Ethan Aldrich. Everything else it uses is in [THIRD-PARTY.md](THIRD-PARTY.md).

Not affiliated with, or approved by, Axon Enterprise, Rockstar Games or Take-Two Interactive. Axon is a trademark of Axon
Enterprise, Inc.
