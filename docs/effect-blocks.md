# Add or change an effect block


This walkthrough shows an example of adding **Auto Swell** to preset **01-A (It’s GP-200)** while keeping the existing noise gate. Both effects belong to the **NR** family. 
You can use the same family more than once, as long as the preset has enough DSP capacity.



https://github.com/user-attachments/assets/908e7db7-0f53-4354-8bd1-8ef4a021d0a3



## 1. Open the effect chain

From the preset screen, **press PARA** once. The chain appears. Find the existing **NR** block and the empty **+** slot just to its right.

![Preset 01-A with the chain open and the PARA knob highlighted](images/effect-blocks/01-chain.png)

## 2. Choose where the effect goes

**Turn PARA** to move the blue outline along the chain.

- **Add a block** by selecting an empty **+** slot. For this example, choose the last slot on the top row.
- **Replace a block** by selecting the effect you want to change. Check **Current Effect** before continuing. To keep the original preset, save a copy first.

![Blue outline around the empty slot after NR. Current Effect reads None.](images/effect-blocks/02-slot.png)

## 3. Set the family

**Turn QUICK 3** under **Family** until it reads **NR**. A second NR block appears. Its initial effect is **Gate 1**. The next step changes only this new block.

If the selected block already belongs to the family you want, skip this step.

![QUICK 3 selects NR for the second block. The first NR block stays in place.](images/effect-blocks/03-family.png)

## 4. Find Auto Swell

**Press PARA** to open the effect list. **Turn PARA** until the outline reaches **Auto Swell**, just below Gate 3.

![Auto Swell outlined in the list while Gate 1 remains blue](images/effect-blocks/04-select.png)

## 5. Confirm the effect

**Press PARA** once. **Auto Swell** turns solid blue and the **Attack** and **Curve** controls appear. If you still see **Threshold**, check which entry is solid blue.

![Confirmed Auto Swell selection with Attack at 1000 ms and Curve set to Line](images/effect-blocks/05-confirm.png)

## 6. Check the selected block

**Press BACK** once. Check the three fields along the bottom of the screen. **Current Effect** should read **Auto Swell**, **Family** should read **NR**, and the new block should still be **OFF**.

![BACK returns to the chain. Auto Swell is assigned but still off.](images/effect-blocks/06-back.png)

## 7. Turn it on and save

**Turn QUICK 1** under **ON/OFF** until it reads **ON**. The second NR icon lights up. The original NR block keeps its previous state.

![The selected NR block is bright and the bottom row shows ON, Auto Swell and NR](images/effect-blocks/07-on.png)

**Press SAVE**, check the destination preset and confirm the save. Choose a different destination if you want to keep 01-A unchanged.

## Control reference

| Control | In the chain | In the effect list |
| --- | --- | --- |
| Turn PARA | Move between slots | Browse effects |
| Press PARA | Open the selected block’s effect list | Confirm the highlighted effect |
| QUICK 1 | Turn the selected block on or off | Adjust the first displayed parameter |
| QUICK 3 | Change the effect family | Follow the label above the knob |
| BACK | Leave the chain | Return to the selected block |

> [!TIP]
> If two blocks have the same label, use the blue outline and **Current Effect** to identify the one you are editing. In this example, the right-hand NR block is Auto Swell.

*Screenshots captured from the GP-200 ROM emulator running custom firmware 0.8.1.*
