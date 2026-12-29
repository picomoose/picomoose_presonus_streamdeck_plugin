# SL III Control

Control a PreSonus StudioLive Series III mixer from an Elgato Stream Deck or Stream Deck +, over USB.

**This is an unofficial plugin. It is not made, endorsed or supported by PreSonus, Fender or Elgato.** It relies on PreSonus and Elgato software that can change at any time. An update from any of these companies could break some features or stop the plugin from working entirely, and a fix may not be possible.

## What you need

- A Windows PC with the mixer connected by USB, and PreSonus Universal Control installed. It doesn't have to be open.
- The Elgato Stream Deck app.
- One StudioLive Series III mixer connected at a time. It has been tested on a StudioLive 16R. Other models should work, but
  have not been tested.

## Download

- [**Latest release**](../../releases/latest): the version to use.
- [**Unstable build**](../../releases/tag/unstable): the newest test version, replaced up to once a night. It may not work
  properly.

Download the `.streamDeckPlugin` file and double-click it.

If you installed an earlier version, called StudioLive, uninstall it first in the Stream Deck app under Preferences >
Plugins. The two would both control the mixer. Your controls need to be added again.

## What it does

- Channel levels, mutes, solos, sends, pan and stereo width, in Main or in any mix
- Mix and Main levels and mutes, with a lock on Main
- Levels and dial steps in dB or as a percentage of fader travel
- A key that switches one dial between level, pan and width
- Shows changes made on the mixer or in Universal Control as they happen

### New in 0.7, in the unstable build for now

- DCA levels and mutes, in Main or in any mix
- The digital and FX returns, and the aux and tape inputs of mixers that have them, controlled like channels. The aux and
  tape inputs have not been tested yet
- Level, pan and width keys that repeat their step while you hold them, at a speed you choose
- Steps in dB that grow at low levels, the way the fader's own scale does, if you choose it
- Numbers in your PC's regional format, with a decimal comma or a point

The monitor and headphone outputs have their own level on the mixer, so they don't follow the Main level or mute.

## Problems

**The dB readings don't match UC Surface:** update Universal Control to 5.1.1 or newer. On a StudioLive 16R, an older
version showed up to about 18 dB more than the plugin near the bottom of the fader, and updating to 5.1.1 fixed it. Other
older versions may do the same.

**UC Surface stops working after the PC sleeps:** its meters stop, and its faders no longer change the sound. Restart Universal
Control. This happened on a StudioLive 16R with or without the Stream Deck app running, and the plugin kept working.

For anything else, see the [support page](https://picomoose.github.io/#sl3), which also has the form for reporting a problem.
Include your mixer model, its firmware version and what the plugin's settings panel says.

You may install and use the plugin for free. The source code is not included.
