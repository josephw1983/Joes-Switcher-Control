# Switcher Control

An ATEM-style switcher panel for **OBS Studio** that runs in your web browser. You don't need to install anything or add any plugins.

OBS still does all the video work. Switcher Control is just a control surface on top of it, so it adds **no latency** to your program output.

> Not affiliated with or endorsed by the OBS Project, Blackmagic Design or Elgato. "OBS", "ATEM" and "Stream Deck" are trademarks of their owners.

---

## What you need

- **OBS Studio 28 or newer** (it has the WebSocket server built in)
- **Microsoft Edge or Google Chrome.** These are required for Stream Deck (USB) and MIDI. Other browsers can run the panel but can't use USB devices.
- The `switcher-control.html` file

---

## Quick start (about 2 minutes)

1. Open **OBS**.
2. In OBS go to **Tools → WebSocket Server Settings**.
3. Tick **Enable WebSocket server** and click **Apply**.
4. In the same window, click **Show Connect Info** and copy the **Server Password**.
5. Double-click `switcher-control.html` to open it in Edge or Chrome.
6. Paste the password into the welcome screen and click **Connect**.

The status at the top should change from **Disconnected** to connected, and your scenes will show up as buttons.

### OBS on a different computer?

On the welcome screen (or in **⚙ Settings**), change the **Host** from `127.0.0.1` to the IP address of the OBS computer. The port is `4455` unless you changed it in OBS.

---

## How to use it

### Basic switching

The panel works like a hardware switcher:

- **Preview row:** pick the next shot
- **Program row:** what's live right now
- **CUT:** instant switch
- **AUTO:** switch using the selected transition and **Rate**
- **T-bar:** drag it to do the transition by hand
- **FTB (Fade to Black):** fades program to your black scene. Press again to come back.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `1`–`0` | Send scene 1–10 to Preview |
| `Shift` + `1`–`0` | Send scene 1–10 straight to Program |
| `Space` | CUT |
| `Enter` | AUTO |

### Top bar buttons

| Button | What it does |
|---|---|
| **GO LIVE** | Starts streaming (click twice so you don't go live by accident) |
| **REC** | Starts or stops recording |
| **STUDIO MODE** | Toggles OBS Studio Mode |
| **📷 STILL** | Saves a PNG still of Program |
| **🖥 AUX** | Sends any scene full-screen to a monitor as an OBS projector. To close the projector, click on it and press `Esc`. |
| **⟳ AUTOPILOT** | Cycles through scenes on a timer, which is good for unattended displays. It can wait for video clips to finish first. Right-click it for settings. |
| **▦ STREAM DECK** | Plug a Stream Deck into USB and control the panel directly. You don't need the Elgato app or Companion. |
| **🎹 MIDI** | Use a MIDI controller. Click **LEARN**, click a button on the panel, then press or move a control on your controller. |
| **🔓 LOCK** | Locks the panel against accidental clicks |
| **🅣 TITLER / ◩ MAPPER** | Optional add-ons (see below) |

### Other features

- **Status bar:** CPU, FPS, render lag, disk space, bitrate and dropped frames, plus a clock and a show timer. Type a time like `10:00` to count down, or leave it at `00:00` to count up.
- **Layers:** click a layer to show or hide it in the preview or program scene.
- **🎚 Audio Mixer** and **▶ Media** tabs for audio levels and controlling video clips.
- **Undo / Redo**
- **Right-click menus:** create sources, rename scenes in OBS, and more.
- **Resizable layout:** drag the edges to resize the monitors, Layers area and transition buttons. **★ SET DEFAULT** saves your layout and **↺ RESET SIZES** brings it back.

### Phone tally light

Open the panel with `?tally=` at the end of the address, for example `switcher-control.html?tally=Camera 1`. The screen turns **red when that source is on Program** and **green when it's on Preview**. This is handy as a camera-op tally on a phone. The phone needs to reach the OBS computer over your network, so set the Host to the OBS PC's IP address.

---

## Settings (⚙)

- **OBS WebSocket:** host, port and password. Leave the password empty if you turned authentication off in OBS.
- **Downstream Keyers:** works with Exeldro's *Downstream Keyer* plugin. The keyer name must match the tab name in the DSK dock (the default is `DSK 1`).
- **Fade to Black:** choose which scene counts as "black."
- **Preview / Program screens:** refresh rate and image size. 5–10 fps is light on the PC, and `0` turns the screens off.
- **Stills folder:** a full folder path on the OBS computer. Leave it blank to use your OBS recording folder.
- **Hide scenes starting with:** enter a prefix like `_` to hide helper scenes such as `_Black`.
- **Backup:** **⤓ Export** and **⤒ Import** your settings.

> ⚠️ Your settings are saved **in your browser**. Export a backup before clearing your browsing data or moving to a new PC.

---

## Add-ons: Titler & Mapper

- **Titler:** broadcast graphics for OBS. It does lower thirds, bugs, full-screen cards, credits rolls, news crawls and countdowns, with animations, your own fonts and logos.
- **Mapper:** projection mapping from your OBS program. It has corner-pin and mesh warp, multiple surfaces, edge blending and multi-projector outputs.

These need a license key. Each license works on **2 computers**. After you activate once, they keep working offline for a grace period, which is useful at venues without internet.

To manage licenses, open `switcher-control.html?license`. Deactivate a computer there to free up its slot before moving to a new PC.

---

## Troubleshooting

**Stuck on "Disconnected" / won't connect**
- Make sure OBS is open and **Enable WebSocket server** is ticked.
- Re-copy the password using **Show Connect Info**. It's easy to grab an extra space.
- Check that the port matches OBS (default `4455`).
- If OBS is on another PC, use that PC's IP address and allow port `4455` through its firewall (Windows Defender Firewall → allow OBS).
- Click **Save & Reconnect** in Settings after making changes.

**Stream Deck or MIDI isn't working**
- Use **Edge or Chrome**. USB devices don't work in other browsers or inside an OBS dock.
- Close the Elgato Stream Deck app (or Companion) first. Only one program can use the Stream Deck at a time.
- Unplug the device, plug it back in, and click Connect again.

**OBS is lagging or the preview screens are choppy**
- In Settings, lower the **Refresh rate** (try 5 fps) or the **Image width**. Set the refresh rate to `0` to turn the screens off completely. Switching still works.

**Downstream Keyer buttons do nothing**
- Install Exeldro's Downstream Keyer plugin, and make sure the keyer names in Settings match the DSK dock tabs exactly.

**A Stream Deck / Companion button broke after renaming a scene**
- Buttons are linked by name. Re-pick the scene on that button.

**My settings disappeared**
- They're saved in the browser, so clearing your browsing data or switching browsers wipes them. Use **⤒ Import backup** if you exported one.

**Titler / Mapper says it can't reach the license server**
- Connect to the internet once so it can check your license. After that it works offline for the grace period.

---

## Questions, bugs, or feedback

Email me at **josephw83@gmail.com**. Please include your OBS version, your browser, and what you were doing when the problem happened.

---

*Switcher Control v1.0.0*
