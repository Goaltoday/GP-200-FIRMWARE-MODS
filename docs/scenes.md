# Set up, capture and switch Scenes

With **Custom 0.8.4**, you can store up to **eight scenes (A–H)** in one preset and return to its **BASE** sound at any time. The footswitch assignments are global. The sounds you capture belong to the current preset.

This guide keeps the BASE sound of **01-A**. Scene A adds a Tweedy amp. Scene B keeps Tweedy and adds Green OD. You can stop after those two sounds or follow the same steps to fill all eight scenes.

The video and screenshots show the earlier A–D layout. The lower row stays the same. In 0.8.4, you can use the upper row for E–H.

https://github.com/user-attachments/assets/3ab31805-73a6-4963-b9ca-e699cc164bb2

## 1. Open Scenes mode

Select **01-A**. Press **GLOBAL**, turn **PARA** to **Footswitch** and press it. Turn **PARA** past Stomp and User to **Scenes**. Press **PARA** again to edit the assignments.

![Footswitch settings with the Scenes tab selected](images/scenes/01.png)

## Universal Scenes mode

In **Custom 0.8.4**, you can combine controls from Patch, Stomp and User in a single Scenes layout. For example, you can switch scenes, bypass a delay and navigate banks without changing modes.

Use **PARA** to select a footswitch, **QUICK 1** to set **Tap** and **QUICK 2** to set **Hold**. Each gesture has its own assignment. Available actions include:

- Scenes A–H, BASE and Capture
- Individual effect blocks on/off and CTRL 1–8
- Preset and bank navigation
- Tap Tempo, Tuner, Looper and Drum

### Example: Hybrid footswitch layout

This layout keeps A–D on the lower row and uses the upper row for navigation and effects.

| Switch | Tap | Hold |
| --- | --- | --- |
| FS1 | Bank − | None |
| FS2 | Bank + | None |
| FS3 | Delay on/off | Tuner |
| FS4 | Reverb on/off | Capture |
| FS5 | Scene A | None |
| FS6 | Scene B | None |
| FS7 | Scene C | None |
| FS8 | Scene D | None |

For FS3 and FS4, select the numbered blocks containing your delay and reverb. The assignments follow the block numbers, so check what those blocks contain when you change presets.

### What does Inherit mean?

**Inherit** uses the matching assignment from **User** mode. For example, if **FS3 Hold** opens the tuner in User mode, setting **FS3 Hold** to **Inherit** in Scenes mode gives you the same shortcut. You can still assign **FS3 Tap** to your delay. If you change **FS3 Hold** in User mode later, Scenes follows that change.

Choose **None** to leave a gesture unused. To recall all eight scenes with a single tap each, use the alternative layout below.

## 2. Assign all eight switches

Turn **PARA** to **FS4**. Use **QUICK 2** to set **Hold** to **Capture**, as shown below. Then use **QUICK 1** to set **Tap** to **Scene H**.

![FS4 selected with Capture on the Hold row](images/scenes/02.png)

Select each switch with **PARA**. Use **QUICK 1** for **Tap** and **QUICK 2** for **Hold**. Set **Hold** on FS3 to **Capture** as well. You will need it to capture H because you cannot hold and tap FS4 at the same time.

| Row | Switch | Tap to recall | Hold |
| --- | --- | --- | --- |
| Upper | FS1 | Scene E | None |
| Upper | FS2 | Scene F | None |
| Upper | FS3 | Scene G | Capture |
| Upper | FS4 | Scene H | Capture |
| Lower | FS5 | Scene A | None |
| Lower | FS6 | Scene B | None |
| Lower | FS7 | Scene C | None |
| Lower | FS8 | Scene D | None |

![FS5 through FS8 assigned to Scenes A through D](images/scenes/03.png)

Press **BACK** three times. Check that the upper row shows **E–H** and the lower row shows **A–D**.

> [!TIP]
> Choose the blocks and their order before capturing. Scenes share the same chain. You can change which effects are on and adjust their settings for each sound. Replacing or reordering blocks can affect the whole scene bank.

## 3. Capture Scene A

Press **AMP** to open Tweedy. If it is off, hold **AMP** to enable it. Turn **QUICK 1** to raise **Gain** from 30 to **37**.

![Tweedy enabled with Gain set to 37](images/scenes/04.png)

**Hold FS4 for two seconds.** Keep it down, tap **FS5**, then release FS4. The scene LEDs flash to confirm capture. A tap on FS5 by itself recalls Scene A.

![FS4 held while FS5 is tapped to capture Scene A](images/scenes/05.png)

## 4. Capture Scene B

Keep the amp settings. Press **DST** to open Green OD and hold **DST** if needed to turn it on. Turn **QUICK 2** left to lower **Tone** from 70 to **60**.

![Green OD active with Tone at 60 and AMP still lit](images/scenes/06.png)

Hold **FS4** for two seconds, tap **FS6** while holding FS4, then release FS4. Both scenes are now in memory. To keep just these two sounds, skip to [Save and check the preset](#6-save-and-check-the-preset).

![FS4 held while FS6 captures the amp and overdrive in Scene B](images/scenes/07.png)

## 5. Capture Scenes C–H

Set up the sound you want **before** each capture. For example, start from Scene B, turn off Green OD and change the amp gain for Scene C. Hold the Capture switch for two seconds, tap the destination once, then release the Capture switch.

| Scene | Hold | Tap while holding |
| --- | --- | --- |
| C | FS4 | FS7 |
| D | FS4 | FS8 |
| E | FS4 | FS1 |
| F | FS4 | FS2 |
| G | FS4 | FS3 |
| **H** | **FS3** | **FS4** |

For **G** and **H**, the order matters. Hold **FS4** first for G. Hold **FS3** first for H. Give the second switch a short tap.

> [!NOTE]
> Assigning E–H does not expand an older four-scene preset. The first successful capture to any of E–H keeps A–D and fills the other new slots with BASE. Capture each remaining sound separately. Use the same gesture again to replace a scene.

## 6. Save and check the preset

The original video saves with **Scene B** active. To save from BASE, tap the active scene switch once. Check that no scene label is red.

1. Press **SAVE** and check the destination. The example overwrites **01-A**. Choose another slot to keep the original.
2. Press **SAVE** to edit the name, then **SAVE** again to confirm.
3. Turn **PARA** to another preset and return to the saved slot. It should open on BASE.

![SAVE screen showing 01-A as the destination](images/scenes/08.png)

> [!IMPORTANT]
> All eight scenes share the preset's storage space. If many settings differ, a capture may not fit and the pedal may show no warning. After reloading, recall each scene and check its sound. If a change is missing, try varying fewer parameters and capture again.

## 7. Switch between sounds

Tap **FS5**. The Scene A label turns red. Check for the amp sound with Gain at 37.

![Scene A selected with FS5 active](images/scenes/09.png)

Tap **FS6** to switch directly to B. The red label moves to Scene B and Green OD joins the amp.

![Scene B selected with FS6 active](images/scenes/10.png)

Tap **FS6 again** to return to BASE. This works for any active scene. To recall E–H, tap **FS1–FS4** briefly. Keep the other switches released.

![BASE with no red scene label](images/scenes/11.png)

---

<br>

## 8. Recall Scenes via MIDI

With **Custom 0.8.4**, you can recall BASE or any captured scene in the current preset using **MIDI Control Change 80 (CC80)**. This works in Patch, Stomp, User and Scenes modes.

1. Connect your controller's **MIDI OUT** to the GP-200's **MIDI IN**, or route MIDI from a computer or USB MIDI host to the GP-200 over USB.
2. Open **GLOBAL → MIDI** on the GP-200. Set **MIDI In Source** to **DIN Only**, **USB Only** or **Mixed** for both.
3. Set **Input CH DIN** or **Input CH USB** to match the channel your controller sends on. Choose **Omni** to receive on all channels.
4. Configure each controller switch to send **CC80** once when pressed. Use a fixed value from the table below.

| Sound | BASE | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **CC80 value** | **5** | 1 | 2 | 3 | 4 | 6 | 7 | 8 | 9 |

For the preset in this guide, send **1** for Tweedy, **2** for Tweedy with Green OD and **5** to return to BASE. The preset number stays the same.

> [!IMPORTANT]
> Unlike tapping an onboard scene switch, sending the same MIDI value twice keeps that scene active. Send **5** to return to BASE. The common toggle values **0** and **127** are ignored. CC80 only recalls sounds. It cannot capture or save a scene.
