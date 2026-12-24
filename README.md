# Velvet Cam

Velvet Cam is a Linux encoder for on-camera and field use. It takes one SDI input from a Blackmagic DeckLink card and publishes it on the network as an NDI source, or as an H.264 / H.265 MPEG-TS stream over SRT.

The web dashboard configures and monitors the encoder. The picture itself is drawn on the display attached to the encoder computer, not inside the browser.

## How it works

The camera feeds SDI into the DeckLink card. Velvet Cam captures that signal and publishes it in one of two ways:

- **NDI.** One source on the local network. The default name is `Velvet-Cam`. NDI receivers, including Studio Monitor, see it like any other source. While the dashboard is running, the source also advertises the dashboard address: in Studio Monitor the gear icon opens that page.
- **SRT.** The same input leaves as MPEG-TS, with H.264 or H.265 video and AAC-LC audio. Velvet Cam can listen on a port, or call a remote address. AES encryption uses a passphrase of 10 to 79 characters. Video is encoded on an Intel GPU through VA-API, and only while a receiver is connected. In SRT mode NDI tally stays idle. Press-to-talk and the WebRTC intercom keep working.

A second output, the **test pattern generator**, is independent of the SDI input and can run at the same time. It publishes a SpeedHQ 8-bit YUV 4:2:2 pattern, 1080p50 by default, with its own audio. Like the SDI sender, it registers with the NDI Discovery Server so monitoring and control see that source.

Around the encode:

- **Local preview** shows the SDI input full screen on the encoder’s display. The window opens only while the encode is running.
- **NDI return** draws a chosen NDI source on that same window: full screen, or as a picture-in-picture at half or quarter size in one corner.
- **Intercom** plays an NDI audio source, or a WebRTC party bus, on a headset or speakers, and sends the microphone back as talkback. Talkback is gated by press-to-talk. WebRTC listen stays on the headset clock, so delay does not keep growing during a long session.
- **Arduino / XIAO** lights program and preview tally LEDs, closes an on-air contact while program tally is on, and reads a hardware press-to-talk button.
- **Sessions** store the encode, the return, and the intercom on the encoder. One session can be the configuration loaded at startup.

The first start without a license keeps the SDI-to-NDI and SDI-to-SRT outputs open for five days. A license is one signed line for that computer and for a period. Paste it under **Settings → General**. The expiry date is part of the license. After that date the outputs stay open for seven more days, then they close. The dashboard stays available. An expired license does not start the five days again.

Interlaced SDI formats, such as 1080i50, are sent as they arrive. Deinterlacing is not available yet. Use a progressive format for SRT.

## Requirements

| Requirement | Notes |
|-------------|--------|
| System | Ubuntu 26.04, 64-bit |
| Card | Blackmagic DeckLink |
| Driver | Blackmagic Desktop Video, installed separately |
| Network | `apt` access during installation, then the network used for NDI or SRT |
| SRT | Intel GPU with VA-API, and the user in the `render` group |
| Arduino tally / PTT | USB serial. The installer adds the service user to the `dialout` group |
| NDI\|HX return | FFmpeg 7 libraries. High Bandwidth NDI return does not need them |

The package already includes the NDI and SDL2 runtimes. The target machine does not need a compiler, the DeckLink SDK, or the NDI SDK.

The binary is built on Ubuntu 26.04 and needs glibc 2.43. Earlier Ubuntu releases cannot start it.

## Install

Download `velvet-cam-1.3.8.tar.gz` from the [releases](https://github.com/Velvet-Circuits/Velvet_Cam/releases/latest).

```bash
tar xf velvet-cam-1.3.8.tar.gz
cd velvet-cam-1.3.8
sudo ./install.sh
```

Running `install.sh` accepts the terms in `LICENSE`. The script:

1. installs the required system libraries (audio, network, tray icon);
2. copies the program to `/opt/velvet-cam`;
3. adds **Velvet Cam** to the applications menu;
4. installs the `velvet-cam` service, without starting it on its own;
5. warns if Blackmagic Desktop Video is not installed.

Start the encoder, and enable it at boot if it should come up with the machine:

```bash
sudo systemctl enable --now velvet-cam
```

Or open **Velvet Cam** from the applications menu. Autostart can also be turned on from the dashboard, under **Settings → Maintenance**.

The dashboard is at [http://localhost:18080/](http://localhost:18080/). From another computer on the network, use the same port and this machine's IP address. Change the port under **Settings → General**. A different port restarts Velvet Cam and opens the page at the new address.

On a phone or a narrow window the sidebar collapses behind a menu button. The command bar stays above the page.

Service logs:

```bash
journalctl -u velvet-cam -f
```

Remove the program with:

```bash
sudo velvet-cam-uninstall
```

Saved preferences and sessions stay in `~/.velvet-cam`.

## The dashboard

These pieces are on every screen.

| Piece | What it shows |
|-------|----------------|
| **Sidebar** | Velvet Cam, then Overview (Dashboard), Production (Encode, Preview & return, Intercom), and System (Hardware, Settings). The footer shows whether the encoder is online. |
| **Top bar** | Page title, an NDI pill (`NDI` and the library version when it is ready), refresh, auto-refresh, and an alerts bell. |
| **License bar** | Shown during the trial, the grace period, and after the output has closed. **Manage license** opens Settings → General. Hidden while a license is active. |
| **Command bar** | Encode status (`Not configured`, `Stopped`, `Live · Signal locked`, `Live · No signal`), output name, format, and receiver count or SRT link state. **Stop**, **Start encode**, and the pencil open the configure dialog. |

**Refresh** reloads status, channels, DeckLink devices, host stats, and the license. It does not rescan NDI sources. **Auto refresh** repeats that poll (default 5 seconds). The interval is saved in this browser under Settings → General. The alerts bell opens the Dashboard. A short toast confirms or rejects the last action.

### Dashboard

The landing page. A greeting says whether an encode exists, is running, or needs attention. Four cards show CPU load, memory, the active network interface (inbound and outbound Mb/s, plus its address), and how many NDI sources the last scan found. **Refresh sources** on that last card is a manual NDI discovery. The list does not update on its own.

**Active encode** shows the output name, an Encoding or Stopped badge, whether the SDI signal is locked, and the route, video format, audio channel count, and receiver count (or the SRT link state).

**System health** lists the NDI runtime, the DeckLink input, the lost frames, the test pattern, the return overlay, and the intercom. Faults appear under that list: NDI library not ready, a DeckLink scan failure, a duplex-inactive port, a capture fault, frames lost in the last minute, missing SDI, an SRT error, a test-pattern error, or a warning that no NDI receiver is connected.

**Production tools** jumps to local preview, intercom, or Settings → Sessions.

### Encode

Two cards. Each has **Configure** and **Start** / **Stop**. Start and Stop on the SDI card do the same job as the command bar.

**SDI output.** The card name is the NDI source name, or “SRT output”. It shows the input signal (Waiting, Locked, or No signal), the DeckLink connector, and the bit-depth mode (Auto, 8-bit SDR, or 10-bit SDR).

- NDI shows the source name and how many receivers are connected. The footer shows **PGM** and **PVW**. A lit badge means that tally is on.
- SRT shows the caller or listener address, the codec, the bitrate, and the link state (`connected`, `connecting`, `waiting for a receiver`, `listening`). While connected it also shows format, round-trip time, send rate, and lost, retransmitted, and dropped packets. Tally reads “Not available on SRT”.

While encoding, the card counts the frames since the last start: captured, sent to NDI, and lost, with the time of the last loss. Lost frames are split into frames the DeckLink skipped, frames dropped in the encode queue, and unreadable frames. These are losses inside the encoder. To test the network as well, see [Check for lost frames](#check-for-lost-frames).

**Test pattern.** A second card for the synthetic NDI source. It shows the pattern name, the format, the NDI name, the receiver count, and the audio. **Configure** sets the NDI name and groups, the raster, the pattern, and a 48 kHz test tone. Patterns include SMPTE and EBU bars, ramps, staircase, crosshatch, checkerboard, multiburst, zone plate, solid colour, HDR bars, and animated A/V sync, moving box, and noise. A zone plate can be grayscale, chroma, or RGB. Saving keeps the generator on air if it is already running.

**Configure encode** (the pencil in the command bar, or Configure on the SDI card):

- **SDI connector.** Capture ports that are not duplex-inactive.
- **Output.** NDI or SRT.
- **SDI bit depth.** Auto detect, 8-bit SDR, or 10-bit SDR.
- **NDI.** Source name, audio channels 1–8, optional groups, and tally from receiver metadata or from the Discovery Server.
- **SRT.** Listener or caller, host and port, H.264 or H.265, bitrate, constant or variable rate, keyframe interval, latency, AAC mono, stereo, or 5.1, stream ID, and an optional passphrase (AES-128, AES-192, or AES-256). A saved passphrase is never shown again. Leave the field empty to keep it.

**Save configuration** creates the encode or updates it.

### Preview and return

Nothing on this page is a video player. Each block applies only after its own button.

**Local SDI preview.** The switch and **Apply preview** open or close the fullscreen window on the encoder’s display. Turning preview off also hides the return overlay. Return can keep receiving in the background.

**NDI return overlay.** Pick a discovered source, enable the overlay, and choose the size and the place.

| Size | Where it sits |
|------|----------------|
| Full | Covers the SDI preview |
| 1/2 | One quadrant |
| 1/4 | One quadrant, bottom-right unless you pick another |

The quadrants are top-left, top-right, bottom-left, and bottom-right. They are unavailable when the size is Full. **Apply return** sends the source, the enable flag, the size, and the quadrant together. The overlay is visible only while local preview is on.

**Discovered NDI sources** lists names and addresses from the last manual scan. **Refresh sources** is the same scan used by the return picker and the intercom listen picker.

### Intercom

The left panel is the connection. The right panel is press-to-talk.

Enable talkback, choose the backend, and press **Apply & connect**. **Restart intercom** stops the current session and connects again with the saved settings. Use it when listen delay has grown or the party line is stuck. The button is unavailable while intercom is off. **Apply & connect** does not reconnect if the WebRTC settings have not changed.

- **NDI** listens to one NDI audio source and publishes the microphone as an NDI source. The default name is `Velvet-Cam-Talkback`. Listen is separate from the video return: the overlay never plays into the headset.
- **WebRTC** joins a party-line server. The server URL and the user are required while intercom is on. The password is write-only; leave it blank to keep the saved one. The bus is optional and defaults to the first party bus assigned to that user. **Normalize** levels your talk for others. **Dim** lowers headset listen by about 15 dB while you talk. Both apply as soon as you change them, once the session is connected. Listen is played on the headset clock with a short jitter buffer, so delay stays bounded.

Playback and the microphone are ALSA devices, or the system default. **PTT mode** is **Hold to talk** or **Toggle**.

The large press-to-talk button stays disabled until talkback is running. Hold mode keys the mic for as long as the pointer is down. Toggle mode latches on and off. The button also lights when the Arduino button is held. A physical hold overrides the on-screen control until the button is released. If Toggle is still latched, talkback stays on after the release.

### Hardware

**DeckLink devices.** One card per port: model, capture and playback capability, duplex state, connector, and assignment. The port used by the encode is **In use**. A free port is **Free**. A duplex-inactive port is **Unavailable** and cannot be selected in the encode dialog. **Rescan** refreshes the list. An empty scan means the Blackmagic Desktop Video drivers need attention.

**Arduino / XIAO bridge.** Off by default. Enable it, pick **auto** (the first USB serial port) or a specific port, set the four pins, and press **Save bridge settings**. The page reports whether the board is connected and whether PTT, program, or preview is active.

### Settings

Four tabs. Auto-refresh does not redraw this page, so a half-filled form stays put.

**General.** The license panel shows this computer’s machine id, the current state, and a field for the signed license line. **Save license** stores it. Restart the encode afterwards so the new period applies. The same tab sets the auto-refresh interval for this browser and the web port, and shows CPU, memory, and per-interface throughput.

**NDI network.** Read-only process defaults come from the service environment. The form below edits the NDI configuration file: machine name, groups, discovery, allowed adapters, transports, and multicast send options. **Apply & save** writes the file. Restart the encoder to use it.

**Sessions.** Named configurations stored on the encoder. Select one to load it, mark it as the startup default, or delete it. **Save current** stores the live encode, return, and intercom. **Export current JSON** downloads that configuration. **Import session** replaces the live setup from a file. **Clear default** unmarks the startup session and leaves the files in place.

**Maintenance.**

- **Software update** checks the releases in this repository and can install a newer package. Apply restarts the encoder.
- **System autostart** starts Velvet Cam with the machine. Save it with **Save autostart**.
- **Application logs** sets the minimum level. It applies immediately.
- **FrameSync buffer** sets the NDI return video delay from 0 to 2000 ms. Zero uses the SDK default.
- **Restart encoder** stops the encode, the return, the intercom, and the Arduino bridge, then brings the process back.

## A typical setup

1. Connect the camera to the DeckLink card and confirm in Blackmagic Desktop Video that the signal is locked.
2. Open the dashboard.
3. On **Encode**, open **Configure**, choose the SDI input, the source name, and NDI or SRT, then start the encode.
4. On **Preview & return**, turn on the local monitor and, if needed, choose the NDI return, its size, and its corner.
5. On **Intercom**, choose what to listen to and how to talk back.
6. On **Hardware**, enable the Arduino or XIAO board when one is connected.
7. Under **Settings → Sessions**, save the session so the next start comes back with the same configuration.

## Tally and PTT

The sketch is [`arduino/on_camera_tally_ptt/on_camera_tally_ptt.ino`](arduino/on_camera_tally_ptt/on_camera_tally_ptt.ino). Velvet Cam does not install or flash it. Program the board once with the Arduino IDE, then plug it into the encoder computer.

Use one of these boards:

- **Seeeduino XIAO** (SAMD21), preferred. Logic is 3.3 V. Use external pins D0–D10 only.
- **Arduino Leonardo**, or a **SparkFun Pro Micro** at 5 V / 16 MHz.

Flash it:

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. For a XIAO, open Boards Manager, install **Seeed SAMD Boards**, and select **Seeeduino XIAO**. For a Leonardo, select **Arduino Leonardo**. For a Pro Micro, install **SparkFun AVR Boards** and select **SparkFun Pro Micro**, 5 V, 16 MHz.
3. Open `on_camera_tally_ptt.ino`.
4. Select the board's serial port and click Upload.

Wire the default pins. Each LED needs a series resistor. The on-air pin is a switch to ground: use it to drive a relay coil with a flyback diode, an optocoupler, or a camera GPI that expects a contact to ground. Do not tie that pin straight to a supply rail.

| Signal | Pin | Notes |
|--------|-----|--------|
| PTT button | D3 to GND | Internal pull-up; pressed means talk |
| Program LED | D2 | Lit while program tally is on |
| Preview LED | D8 | Lit while preview tally is on |
| On-air contact | D4 to GND | Pulled to ground while program tally is on, floating when it is off |

Connect the board by USB. In the dashboard open **Hardware**, enable the bridge, and choose **auto** or the board’s `/dev/ttyACM*` port. Save. The same page can move the four signals to other pins. Velvet Cam sends that map to the board. If the computer has another USB serial device, such as a built-in Leonardo, pick the tally board’s port instead of auto.

Holding the hardware button turns talkback on. Releasing it leaves a talk latch set in the dashboard unchanged.

In SRT output, NDI tally does not arrive, so the LEDs and the on-air contact stay off. Press-to-talk and the intercom keep working.

## Check for lost frames

Every NDI frame carries a sequence number and, when the camera sends it, the SDI timecode. A gap in the numbers is a lost frame. `ndi-frame-check` receives the source and reports each gap:

```bash
ndi-frame-check --list
ndi-frame-check --source "Velvet-Cam" --seconds 3600
```

```text
16:10:27  MISSING 6 frame(s): between n=645 (06:58:29:05.2) and n=652 (06:58:29:09.1)
```

`--source` takes the full NDI name or a part of it. At 50p and 60p two frames share one timecode value; `.1` and `.2` tell them apart. Without `--seconds` it runs until Ctrl+C. The exit code is 0 with no missing frames, 1 with missing frames, and 2 when nothing could be checked.

Run it on another computer to test the network as well. That computer needs Ubuntu 26.04, but not Velvet Cam: extract the release archive and run `./bin/ndi-frame-check` from it. Connect to Velvet Cam directly, because mixers and converters may remove the numbers. The check works on NDI, not on SRT.

The dashboard shows the frames Velvet Cam itself lost. They are also in the log, with a summary when the encode stops:

```bash
journalctl -u velvet-cam | grep -E "dropped frames|frame summary"
```

## Updates

Under **Settings → Maintenance**, Velvet Cam checks the releases in this repository. The check talks to GitHub from the program itself, so the camera computer does not need `curl`. The archive is named `velvet-cam-<version>.tar.gz`. An update replaces the program in `/opt/velvet-cam` and restarts the service.

From 1.3.5 the download keeps GitHub's signed file address intact. A computer still on 1.3.3 or 1.3.4 cannot use this button to install a newer build: install the archive by hand, then later updates can use the button.

An online update from 1.3.6 or earlier installs the new encoder but not the `ndi-frame-check` command. To add it, run `sudo ./install.sh` from the archive once.
