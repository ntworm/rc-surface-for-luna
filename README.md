# RC Surface for LUNA

RC Surface turns your phone into a controller for LUNA, using touch, tilt, the microphone and a camera that follows your hand. Shape a sound while someone plays it, mix, play MIDI and record takes. Free 30-day trial.

![RC Surface for LUNA](cover.png)

**[Main page](https://ntworm.github.io/rc-surface/luna/)** · [Get the free trial key](https://gabworm.gumroad.com/l/rc-surface-luna-trial) · [UA Universe](https://universe.uaudio.com/discover/gh_com.worm.rcsurface)

## Why I built it

Where I live, the tools for making music often cost more than a month of minimum wage, so I looked at what everyone already has in their pocket. The phone is the most intimate instrument there is. We spend our whole lives with it and our bodies already know its mechanics.

I wanted the phone to modulate what another instrument is producing, like a second operator. One person plays into LUNA, another holds the phone and shapes that sound, and the performance belongs to both.

## What it does

RC Surface is a LUNA Add On. It runs inside LUNA, and the phone opens a web page, so there is no other program for the computer and no app for the phone.

You connect a control on the phone to a target in LUNA: track volume, pan, aux and CUE sends, mute, solo, arm, tempo, a marker, or a parameter of an insert plug-in. A control can be a fader, but it can also be the tilt of the phone, the distance of your hand from the camera or the level of another LUNA track. One control can move several targets, each with its own range, curve and smoothing.

On instrument tracks the phone also plays notes and sends pitch bend, mod wheel, aftertouch and other MIDI controls. Arm the track, record, and they go into the MIDI clip.

## Page by page

- **PERF:** 12 pads, two XY pads and eight LFOs that run free or follow LUNA's tempo. Pads have four modes: Momentary falls to zero when you lift, Hold stays where you dragged it, Toggle switches on and off, and Burst fires an envelope from one hit.
- **AUT:** records a movement on an XY pad and loops it. Write to LUNA puts one pass of the loop on the track as automation points, replacing what was in that stretch of the lane.
- **MIX:** eight faders and eight knobs, empty until you choose what they move.
- **SNP:** eight stored states of the surface. Morph to one over a few seconds or beats, or blend four of them with one finger. Snapshots stay in the phone's browser.
- **SNS:** tilt, acceleration and rotation of the phone. Calibrate sets your resting position.
- **AUD:** the phone's microphone as a controller, with attacks, brightness and low, mid and high bands. The levels of LUNA's tracks and buses are here too, so the drums can move a parameter on the pad track.
- **VID:** MediaPipe tracks one hand through the phone's camera. Use its position, its distance or how far the pinch is closed. With the pinch clutch you pinch, move a value and let go, and the value stays. You can teach it up to 15 poses, each one playing a note or moving a parameter.
- **REC:** arm tracks, record between two markers or until you stop, with pre-roll and count-in. Loop passes into takes, rehearse the passage without recording, and see the waveform. To choose between two takes, LUNA loops the passage and swaps them on every lap.
- **PLG:** shows the plug-in you last opened in LUNA, with its parameters as sliders and nothing to map.
- **MAP:** where you connect controls to targets. Mappings are saved in the LUNA session.

Play, stop, markers, tempo and click are in the transport panel.

## Ways to use it

- **Two people, one synth.** One plays the keys. The other holds the phone, tilts it to open a filter and keeps a Momentary pad pressed to throw the last note into the delay.
- **Balancing a rehearsal.** Put the band's tracks on the faders and mix from where the band is standing.
- **A drummer alone.** Phone beside the hi-hat, two markers set, four bars of pre-roll to pick up the sticks. After the take, one tap on GOOD puts a star in the clip's name.
- **A flautist.** Headphones on, phone on the music stand, mic open. The louder you blow, the more reverb you get. Between phrases, pinch the air in front of the camera and drag the delay up.
- **Keys with a hand free.** Right hand plays the part, left thumb rides a fader mapped to mod wheel, and both go into the same MIDI clip.

## Install

1. Get it from UA Universe, or download `RC-Surface-LUNA-1.0.3.lunaaddon` from the [latest release](../../releases/latest) and double-click it. LUNA installs it.
2. Open a session, then open **RC Surface** from the Add Ons menu. LUNA asks to allow two servers. Allow both: one serves the phone page and the connection setup, the other checks the license.
3. Paste your key and press **Activate**.
4. Scan the QR code with the phone, on the same Wi-Fi as the computer. Hold the phone in landscape.
5. Tap **MAP**, tap a control and choose what it moves.

## Requirements

- LUNA 3.1.3 or newer.
- A phone with a current browser, on the same Wi-Fi as the computer.
- Internet to load the phone page, start the connection and check the license.

It works with one phone at a time.

## Privacy

Your audio and sessions stay on your computer. Camera and microphone are processed in the phone's browser, and only control values leave the phone. They go straight to the Add On over an encrypted connection on your network.

The internet is used for the phone page, the connection setup, the license and update checks, and failure reports, which are off until you turn them on.

## Trial and license

- [Free trial key](https://gabworm.gumroad.com/l/rc-surface-luna-trial), good for 30 days.
- [Paid license](https://gabworm.gumroad.com/l/rc-surface-luna), one computer per key.

RC Surface is commercial software. Using it means accepting the [End User License Agreement](EULA.txt). This repository holds only the release package; the source code is not public.

## Links

- Main page: https://ntworm.github.io/rc-surface/luna/
- UA Universe: https://universe.uaudio.com/discover/gh_com.worm.rcsurface
- Support: gabwormtrad@gmail.com
