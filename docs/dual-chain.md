# Build a dual-path preset

Split preset **01-A** into two parallel paths. **A** runs **NAM → EQ** and **B** runs **AMP → CAB**. Both paths feed the same output. This example saves the result in **01-B**.

<br>


https://github.com/user-attachments/assets/4cfbd78d-3a2b-4fde-826b-b90e080bb6e0



## 1. Enable CHAIN

Press **PARA** once to see the signal chain. Before selecting a block, press **PARA** again to open Patch Settings. Turn **PARA** to **FX Loop**, press it for page 2 and turn **QUICK 2** under **Parallel/Series** to **CHAIN**. Look for the upper A and lower B paths.

![FX Loop page 2 with CHAIN selected and two empty branches](images/dual-chain/01.png)

## 2. Move two blocks into each path

Press **BACK**, turn **PARA** to the AMP before the split, then **hold PARA** until **Manage Signal Chain** opens. In this view, turn **PARA** to select a block and **QUICK 2** under **Move It** to move it.

![AMP selected in Manage Signal Chain with Move It under the diagram](images/dual-chain/02.png)

1. Turn **QUICK 2** clockwise to move AMP through A into the first position on B.
2. Select NR with **PARA**. Turn **QUICK 2** counterclockwise to put NR immediately after AMP on B.

![Lower path B with AMP followed by NR](images/dual-chain/03.png)

3. Select WAH and move it clockwise past DST into A.
4. Select DST and move it clockwise to the start of A. Check the order before leaving this screen.

![Upper path DST then WAH and lower path AMP then NR](images/dual-chain/04.png)

## 3. Assign the effect families

Press **BACK** to leave Move It. Now turn **PARA** to select each block, **QUICK 3** to choose its family and **QUICK 1** to set it to **ON**.

| Position | Starting block | Family to use |
| --- | --- | --- |
| A, first | DST | NAM |
| A, second | WAH | EQ |
| B, first | AMP | Keep AMP |
| B, second | NR | CAB |

![NAM and EQ active on A with EQ selected](images/dual-chain/05.png)

Check that all four icons are bright. If a family is correct but its icon is dim, select the block and check **ON/OFF**.

![Completed branches with CAB selected after AMP on B](images/dual-chain/06.png)

## 4. Balance and align the paths

From the chain view, press **GLOBAL**. Play the same phrase while adjusting one control at a time. These values reproduce the example.

| Knob | Setting | What to listen for |
| --- | --- | --- |
| QUICK 1 · Blend | 50 → 60 | Balance between A and B |
| QUICK 2 · Align | Delay A by 4 samples | How the two attacks line up |
| QUICK 3 · Ø B | Inverted | Whether the combined sound gains or loses low end |

**Align** ranges from −32 to +32 samples. Positive values delay A, negative values delay B. Start at zero and compare both polarities at the same blend.

![Mixer showing Blend 60, a four-sample delay on A and inverted B polarity](images/dual-chain/07.png)

## 5. Pan the two paths

Press **GLOBAL** again for **CHAIN Pan**. Turn **QUICK 1** left to **L35** for A and **QUICK 2** right to **R35** for B. Monitor in stereo. A mono block after the merge can collapse the stereo image.

![CHAIN Pan with A left and B right](images/dual-chain/08.png)

## 6. Save a copy

Press **SAVE** and turn **PARA** to a destination you can overwrite. The example uses **01-B**. Check its contents before continuing.

![Destination 01-B highlighted on the SAVE screen](images/dual-chain/09.png)

Press **SAVE** to edit the name, then **SAVE** again to confirm. Press **PARA** to inspect the saved routing. Check the preset number and both branches.

![Preset 01-B with NAM and EQ above AMP and CAB](images/dual-chain/10.png)

For more detail on choosing a model, see [Add or change an effect block](effect-blocks.md).

---

<br>


