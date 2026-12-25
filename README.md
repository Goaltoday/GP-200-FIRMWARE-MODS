# GP-200 Custom Firmware

![](assets/banner.png)

Experimental firmware for the **Valeton GP-200**.

> **⚠️ Experimental firmware modification for the GP200**
>
> * This project is experimental and currently in beta.
> * Although the modifications are not expected to damage your GP-200, they have not been tested in every possible configuration.
> * You can always go back to stock firmware. Instructions below.
> * **GP200JR and GP200LT are not supported.**
>
> **Use at your own risk.** Always back up your presets before installing modified firmware

## Acknowledgements

Special thanks to [Thomas (tntexplosivesltd)](https://github.com/tntexplosivesltd) for his discoveries and help throughout the project.

## Features

* **FX LAB** Develop and install your own custom effects. 
* **Native NAM support** lets you load up to 32 compatible 48 kHz NAM A2 Lite models.
* **Universal Blocks** expand the available effect combinations and routing options.
* **Dual Chain** runs two parallel signal paths with independent panning and can be used alongside the FX Loop.
* **Scenes** let you switch between 8 effect states within a single preset. Also can combine controls from Patch, Stomp and User in a single Scenes layout.
* **Reduced gap** between preset changes.
* **Trails** on scene mode and patch mode (with some limitations).
* **DSP Load (%) indicator**
* **Custom footswitch colors** let you personalize the pedal's LED colors.
* Compatible with the custom editor. [Download here](https://github.com/Goaltoday/GP200_Custom_Editor)

## Tutorial

<details>
<summary><strong>What's New</strong></summary>

## Version 0.8.4

- **FX Lab integration**. Develop and install your own custom effects.
- **Updated scenes mode**. 8 Scenes per preset + BASE, MIDI control and  can combine controls from Patch, Stomp and User in a single Scenes layout.
- **Drop Tune** effect from the openrig TONEX mod.
- NAM hardware knob controls.
- Real-time color-coded DSP meter and DSP overload protection inspired by GPFORGE mod. Limits at 95% DSP usage.
- Improved stereo delays, bypass and trails
- Memory optimizations and bug fixes

### Version 0.8.2

* **Public USB/MIDI Protocol Specification**.Intended to help developers build their own editors and integrations.
* **Optimized NAM engine with lower DSP usage and EQ controls.**

![image](assets/NAM.PNG)

* **True Stereo for all five Chorus models.** There is a new parameter to choose between Stereo In off ( stock version) and On ( true stereo).

![image](assets/MOD.png)

* **New True Stereo Parametric EQ.** Same algorith as the global EQ.

![image](assets/EQ.png)

* **Adjustable footswitch Hold Time.** 0,5-1-1,5 (stock). Selectable on footswith menu.

![image](assets/hold.png)

* Smoother preset and scene switching. *Thanks Theo Mendes!!*
* General Bug fixes and stability improvements.

### Version 0.8.1

* **Improved looper.**
    * Sync the recording start or stop to the bar or beat.
    * Better workflow for the Undo/Redo function.
    * New sync auto mode that calculates the bpm of an recorded loop.
* **Drum pattern editor.** Grid editor for the pattern.
<br>
    ![Drum pattern editor](assets/grid%20editor.jfif)
* Minor bug fixes. Fixed Scene switching after moving the CHAIN split and improved Delay selection based on available memory.

### Version 0.8

* **Independent panning for Dual Chain.** Press **GLOBAL** in the Chain menu to reach its second page and set the pan for each path. To preserve stereo separation, use a true stereo block after the two paths rejoin.

  <img width="551" height="319" alt="Independent pan controls on the second page of the Chain menu" src="assets/dual-chain-pan.png" />

* **Dual Chain and FX Loop together.** Open the **FX Loop** menu and select the option after **Chain** to use both in the same preset.

  <img width="542" height="304" alt="Dual Chain and FX Loop option in the FX Loop menu" src="assets/dual-chain-fx-loop.png" />

* **Copy your NAM catalog over USB.** The configurator can read the models already stored on your GP-200 and include them in the generated firmware BIN.

  <img width="961" height="135" alt="USB option for copying NAM models from the GP-200" src="assets/copy-nam-catalog.png" />

### Version 0.7.5

* Corrected global tap tempo BUG.
* Option to select footswitch colors.

### Version 0.7.4

* Corrected EXP behavior. Bug https://github.com/Goaltoday/GP-200-FIRMWARE-MODS/issues/15 and toggle ON/OFF effects on EXP pedal.
* Corrected NO CAB OFF and CHAIN MOD. Bug https://github.com/Goaltoday/GP-200-FIRMWARE-MODS/issues/16

### Version 0.7.3

* Stock Module Buttons behaviour. Press to enter the Edit Settings menu of module,hold for module on/off. Short press will cycle through all the blocks with that type.

### Version 0.7.2

* QoL. Now pressing the effects block buttons go to the configuration menu of the block in that order (not the type of block)

### Version 0.7.1

* Corrected bug on the scene MOD.

### Version 0.7

* Reduced gap between preset on universal block mod.
* Reduced noise "POP" when changing between NAM files.

### Version 0.6.3

* Corrected bug on the EXP pedal. Scene changes now preserve the live values of parameters controlled by an active expression pedal.

### Version 0.6.2

* Corrected bug on stomp mode

### Version 0.6.1

* Corrected bug to activate drums.

### Version 0.6

* Load up to **32 NAM A2 models** using the HTML loader.
* **NAM BLOCK** added.
* **Choose which effect family to use in each block**, allowing more flexible effect assignments.
* Simplified HTML firmware patcher.
* Updated **Trails in Patch Mode**:
    * The block order must remain unchanged.
    * You can change the effect family assigned to each block.
    * The Delay and Reverb blocks whose trails you want to preserve must retain the same settings.

### Version 0.5

* Added a **DSP Load (%) indicator**, displayed at the top center of the screen when selecting an effect.
* Improved Trails in Patch Mode (superseded in 0.6):
    * Effect order and assignments can be changed, except for the Delay and Reverb blocks whose trails must be preserved.
    * Their parameter values must remain unchanged.
    * Their ON/OFF states can differ between presets.
* Improved Scenes Mode:
    * The original preset acts as the base state.
    * Four additional Scenes (A–D) can be activated or deactivated.
    * This effectively provides five sound states per preset.

### Version 0.4

* Added **native NAM A2 Lite support**. Please read the instructions carefully.
* Added Trails in Patch Mode.

### Version 0.3

* Scenes Mode no longer automatically returns to Stomp Mode.
* Flexible footswitch assignments for Scenes A–D and Capture.
* Expanded effect combinations, including COMP and OCTA (superseded in 0.6).

</details>

<details>
<summary><strong>How to Install</strong></summary>

## 1\. Prepare the files

1. Back up your presets before updating the GP-200.
2. Open [`Custom0.8.html`](https://github.com/Goaltoday/GP-200-FIRMWARE-MODS/blob/main/Custom0.8.html) on GitHub and click **Download raw file**. Save the HTML file to your computer.
3. Choose **one** compatible GP-200 firmware file as your starting point.
    * **Stock:** Download firmware **1.8.0** or **1.8.2** from Valeton. If it comes in a ZIP file, extract the `.bin` first.
    * **TNT:** Use a recognized BIN generated by [Thomas’s TNT Patcher 1.0](https://github.com/tntexplosivesltd/gp200-patcher).
    * **Custom:** Use a compatible BIN from a previous Custom Firmware release to recover the NAM catalog stored in that file.

## 2\. Generate the custom BIN

### Load the firmware

Open `Custom0.8.html` in a desktop browser. Click **Choose firmware BIN** and select the `.bin` from step 1. Wait for **Firmware verified** or confirmation that your Custom BIN has been reopened. If the check fails, verify the model and firmware version before continuing.

![Custom 0.8 showing a verified GP-200 stock 1.8.2 BIN](assets/install-load.png)

### Choose your NAM catalog

**Keeping the models currently on your GP-200?** Skip the manual steps below and use the USB copy button in the next section. Keep the pedal in **normal mode** until the download finishes.

**Building or editing a catalog?** You can include up to 32 compatible **48 kHz NAM A2 Lite** models. If you don't use NAM, you can leave the catalog empty.

1. Select a slot under **Position** or click a numbered slot in the list.
2. Click **Choose NAM file** and select a `.nam` file. It loads directly into the selected slot. Check the name and model count on the right.
3. To change the display name, edit **Name on the GP200** and click **Rename**. Use **Clear** to empty the selected slot. The other slots keep their numbers.
4. Repeat for each model. Keep existing models in the same slots if your presets already use them.

![Optional NAM catalog with NAM 01 selected, the file picker, Rename and Clear controls, and the empty slot list](assets/install-catalog.png)

### Download the BIN

![Generate your BIN panel showing the USB copy and standard download buttons](assets/install-generate.png)

| What you want to keep | Which button to use |
| --------------------- | ------------------- |
| The models currently on your pedal | **Copy NAM from GP-200 & download BIN** — Connect the GP-200 by USB in normal mode. Use Chrome or Edge, allow MIDI / SysEx access and wait for all 32 slots to be verified. The pedal's catalog replaces the one shown above. |
| The catalog shown in the configurator, including an empty catalog | **Download Custom 0.8 BIN** — No USB connection is needed. The BIN includes exactly the slots shown in the configurator. |

> **Before installing:** If the USB copy fails, stop and retry. The standard download button does not read the pedal. Installing a BIN with an empty catalog will replace the NAM models on your GP-200.

Save the generated file. For example, `Custom0_8_NAM_4.bin` contains four models. You can reopen it with **Choose firmware BIN** to check the names and slot numbers before installing. **Download manifest** saves an optional JSON record of the build.

## 3\. Install the BIN on the GP\-200

***OPTION 1***

1. Connect the GP-200 to your computer via USB and disconnect the pedal's power supply.
2. Hold the **two upper middle footswitches** and the **PARA** knob. Reconnect the power supply while holding all three controls to enter firmware update mode.
3. Open the official GP-200 update software. When it detects the pedal, select the **generated** Custom 0.8 `.bin` file and start the update.
4. Keep USB and power connected until the update finishes. When the pedal restarts, check your presets and NAM slots.

***OPTION 2*** [Video example](https://www.youtube.com/watch?v=BXEqpVEbuQk)

1. Connect the GP-200 to your computer via USB and disconnect the pedal's power supply.
2. **⚠️Select a stock patch (no chains, no scenes, no universal blocks,...)⚠️**
3. Go to option -> firmware uodate and select the **generated** Custom 0.8 `.bin` file and start the update.
4. Keep USB and power connected until the update finishes. When the pedal restarts, check your presets and NAM slots.

### Return to stock firmware

Repeat the installation procedure using the **official Valeton GP-200 stock BIN**. After the pedal restarts, restore your backed-up presets as needed. If the pedal stays on **Firmware Update/Restore** after an interrupted update, reconnect it with stable power and USB and run the update again. [Valeton GP-200 FAQ](https://www.valeton.net/gp-200-faq/)

</details>

<details>
<summary><strong>How to use the new functions</strong></summary>

Each guide walks you through an example on the GP-200, with screenshots showing which buttons to press and which knobs to turn. A derived version of the [GP200 emulator](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator) from [Jonas Pimentel](https://github.com/jonaspimenteldev) has been used to explain the functions.

### FX Lab — Create and install your own effects

* [FX Lab Open SDK 1.0](FXLab-Open-SDK-1.0/) — Develop your own effects in C, compile them into `.fxlab` files and test their audio quality, memory usage and estimated DSP consumption.
* **Install with the browser loader** — Open the included `FXLab-USB.html`, connect your GP-200 via USB, select a `.fxlab` file and choose a factory effect to replace.
* **Install with the [Custom Editor](https://github.com/Goaltoday/GP200_Custom_Editor)** — Connect your GP-200 via USB in normal mode, click **Load FX Lab**, then **Browse…** to select a `.fxlab` file. Choose a destination, click **Install effect** and wait for verification.
* **Use your new effect** — Once installed, the effect is available in the selected position, just like a native effect, and remains installed after restarting the GP-200.
* **Getting started** — The SDK includes an automatic installer, seven example projects, a precompiled Drop Tune effect and an illustrated PDF guide.
* [Step-by-step FX Lab guide](docs/fxlab.md) — Choose a destination, install an effect and try it on your GP-200.

**Note:** Only use effects from trusted sources and back up your presets before replacing any effect.

### NAM A2 lite

* Load NAM A2 files when generating the custom firmware or use the [Custom editor](https://github.com/Goaltoday/GP200_Custom_Editor)
* [NAM A2 lite](docs/NAM.md) — Select the NAM on the family selector and chose the loaded NAM.

### Presets and signal routing

* [Universal Blocks](docs/effect-blocks.md) — It is possible to use any block to load a family of effects.
* [Dual Chain](docs/dual-chain.md) — Two signal paths, **A and B**, with controls for blending, pan, sample alignment, and polarity.

  <img src="docs/images/dual-chain/06.png" width="480" alt="Parallel paths with NAM and EQ on A and AMP and CAB on B">

### Scenes and footswitches

* [Scenes](docs/scenes.md) — Assign footswitches, capture up to 8 variations of a preset and switch between them and the base sound.
* [Footswitch LED colors](docs/led-colors.md) — Preview a different color for each switch, save your choices or cancel a change.

  <img src="docs/images/scenes/05.png" width="480" alt="Capturing Scene A by holding FS4 and tapping FS5">

### Looper. **New sync modes**

![](assets/syncmodes.PNG)

* [Looper Sync On and Undo/Redo](docs/sync-on.md) — Record to the preset tempo, choose Bar or Beat timing, and use Undo and Redo on overdubs.
* [Looper Sync Auto](docs/sync-auto.md) — Record a phrase at your own pace, correct the bar count and sync the drums to the loop.


### New Undo / Redo — Footswitch A

* **Tap A while overdubbing:** Discards the entire current overdub, even if it spans multiple loop cycles, and automatically restarts recording at the beginning of the next cycle.
* **Tap A during playback:** Removes the last recorded overdub.
* **Hold A:** Restores the last discarded overdub (Redo).
* **Hold A while waiting to retry:** Restores the discarded overdub and cancels the automatic retry.

The original loop remains intact, and drum synchronization is preserved.
**Limitation:** One level of Undo/Redo. Recording a new overdub replaces the previous undo history.

### Drums

* [Drum Grid Editor](docs/drum-grid.md) — Add or remove hits, adjust velocity, change the pattern length and save the drum bank.

  <img src="docs/images/drum-grid/08.png" width="480" alt="Drum Grid playing the snare hit on step 7 of Classic Rock 1">

</details>

<details>
<summary><strong>Third party how-to videos</strong></summary>

* [ Billy Tone Match](https://www.youtube.com/watch?v=EizMDRibHA4)
* [ Alex Machado](https://www.youtube.com/watch?v=DIJpO5mAZ0A)

</details>

<details>
<summary><strong>Developing custom editors</strong></summary>

I'm sharing the GP-200 Custom Firmware USB/MIDI Protocol Specification.

[Public Protocol](https://github.com/Goaltoday/GP-200-FIRMWARE-MODS/tree/main/GP-200%20Custom%20Firmware%20USBMIDI%20Protocol)

This package is intended to help developers build their own editors and integrations for desktop, web or mobile applications, without needing to reverse-engineer the communication protocol.

What's included:

* USB/MIDI SysEx communication and message encoding.
* Preset management, effects, parameters and routing.
* Scenes, CHAIN, branch panning and FX Loop.
* NAM, IR and SnapTone management.
* Drum patterns, global settings and MIDI controls.
* Machine-readable catalogs, message examples and reference implementations in Python and JavaScript.

The specification targets Custom Firmware 0.8.2 and will be updated as the firmware evolves. It focuses exclusively on external communication and editor interoperability.

</details>

