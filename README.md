> ### ⬇️ [Download Latest Release (.ZIP)](https://github.com/meardj/roland-dj707m-djay-pro/releases/download/v1.0/DJ.Mear.-.Roland.DJ-707M.v1.0.zip)
> Click the link above to immediately download the mapping, Python helpers, and setup guide.

# DJ Mear’s Roland DJ-707M mapping for djay Pro

**Version 1.0 · By DJ Mear · macOS**

A four-deck MIDI mapping for the Roland DJ-707M. It covers deck transport and jog wheels, hot cues and loop modes, Slicer, Sampler, Pitch Play, the mixer and headphone cue, library navigation, and deck FX with LED feedback. The included helper initializes the controller, updates its BPM display, and clears the djay-controlled lights when djay quits.

The mapping and helper were tested with djay Pro for Mac 6.0.2. PC A and PC B were tested one at a time with a single Mac. Roland’s controller mode named **SERATO** is used for this setup with the Serato DJ Pro application closed.

## Set up the 707M

1. Connect the Mac to rear **PC A** or **PC B**. Select the connected port on both deck sections and set the four mixer input selectors to **PC**.
2. On the 707M, set **MENU → Scene Edit → Mixer Setting → Mode** to **SERATO**. Set **MENU → System Setting → Ctrl surface** to **ON**.
3. For the tested Mac setup on PC B, use **VENDOR** under **System Setting → PC-B USB** with the Roland Mac driver. If the controller asks you to reboot after changing this setting, do so.

[Roland owner’s manual](https://static.roland.com/assets/media/pdf/DJ-707M_eng01_W.pdf) · [Roland drivers and updates](https://www.roland.com/global/products/dj-707m/downloads/)

## Install the mapping

1. Open djay Pro for Mac with an active PRO subscription. Keep the Serato DJ Pro app closed.
2. In Finder, double-click **DJ Mear - Roland DJ-707M - djay Pro v1.0.djayMidiMapping** and accept the import.
3. In djay, open **MIDI → Configure DJ-707M** and choose **DJ Mear - Roland DJ-707M - djay Pro v1.0** from the MIDI Configuration menu. Click **Done**.
4. Select **View → Four Decks**. In **Settings → Audio Devices**, use **Internal** mixer mode and set these stereo pairs on the **DJ-707M**.

   | djay output | USB channels |
   | --- | --- |
   | Main output | 9–10 |
   | Pre-Cueing | 11–12 |

5. Click **Apply** and confirm if asked. Connect speakers and headphones to the 707M. The 9–10 Main route keeps the onboard CH 1 filter from processing the combined djay mix.

[Algoriddim’s mapping import guide](https://help.algoriddim.com/user-manual/djay-pro-mac/hardware/midi-mapping/sharing) · [MIDI mapping requirements](https://help.algoriddim.com/user-manual/djay-pro-mac/hardware/midi-mapping/mapping)

## Install the BPM and LED helper

You’ll need Python 3.10 or later on the Mac. Use the Python installation you intend to keep, because the helper runs with that interpreter. The helper uses only Python’s standard library and macOS frameworks. [Python for macOS](https://www.python.org/downloads/macos/)

1. Save and unzip this release in a folder you can open in Terminal. In Terminal, type `cd ` with a trailing space, drag the unzipped folder onto the Terminal window, and press Return.
2. Run this command from the unzipped folder.

   ```sh
   python3 install_helper.py
   ```

3. In djay, open **Settings → Advanced** and turn on **Enable OSC**. Enter IP address **127.0.0.1** and port **10707**, then start sending. Leave OSC enabled for future launches.
4. Load a track and move its tempo fader. The matching BPM should appear on the 707M. Quit djay with **⌘Q** to test the lights, then reopen djay and load a track with saved cues to test that the colors return.

The installer creates a per-user background job that starts when djay sends OSC to the local Mac. Its log is in `~/Library/Application Support/Roland 707M BPM/bpm.log`. The helper ships as readable Python source.

[Algoriddim’s OSC setup guide](https://help.algoriddim.com/user-manual/djay-pro-mac/settings/osc)

## Controls worth knowing

- The left **DECK** button switches between Decks 1 and 3. The right one switches between Decks 2 and 4. The FX sections follow the selected deck on their side.
- **SHIFT + CUE** jumps to 0:00. **SHIFT + PLAY** starts playback from the temporary cue.
- **SHIFT + DECK** toggles VINYL mode. **SHIFT + RANGE** toggles Key Lock. Hold **SHIFT** to see their indicators.
- **SHIFT + SAMPLER** opens Pitch Play. In that mode, **SHIFT + pad** selects the saved cue and **PARAMETER − / +** changes the pitch range.
- In **HOT CUE**, **SHIFT + pad** clears the cue. In **SAVED LOOP**, **SHIFT + pad** restarts the saved loop and the active pad keeps flashing green.
- Turn the library knob right to move down and left to move up. **BACK** moves focus to playlists. **A.PREP** adds to the Queue and **SHIFT + A.PREP** opens or closes it.

## Scope of v1.0

The two USB ports were verified individually. Simultaneous use with two laptops is pending. The FX channel buttons show the deck assignment used by this mapping. Reassigning an FX bank across deck sections is outside this release. Cue Loop uses white pad feedback with the active slot flashing. Saved Loop pads use solid green for saved slots and flashing green for the active loop.

## Remove the helper

From the unzipped folder, run `python3 install_helper.py --uninstall`. To remove the mapping, use **Edit Configurations** in djay’s MIDI Configuration menu. You can also select another mapping there.

[Algoriddim’s configuration guide](https://help.algoriddim.com/user-manual/djay-pro-mac/hardware/midi-mapping/multiple-mappings)
