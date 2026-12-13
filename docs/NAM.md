
# Using NAM files

**Valeton GP-200 · Custom firmware 0.8.1** 

* Load NAM A2 files when generating the custom firmware or use the [Custom editor](https://github.com/Goaltoday/GP200_Custom_Editor)
* Only NAM A2 files are supported.
* NAM A2 Lite uses approximately **55% of the available DSP budget**, leaving enough processing capacity for many conventional effect chains.
* However, some effects consume DSP resources even when switched off.
* Select the NAM BLOCK on the familiy selector. Then choose between the uploaded NAM.

![NAM block selection](../assets/NAM.PNG)

**Avoid including the following effects in presets that use NAM:**

| Block | Effects |
|---|---|
| **DIST** | SnapTone, Empire OD, Revolt, Bass Hammer, Flagman Dist |
| **DLY** | Broken Delay, Ice Delay |
| **RVB** | Tube Spring, Amp Spring |

These effects can reduce the available DSP headroom even when bypassed.

#### Recommended Input/Output settings

Until a complete calibration is available, the suggested starting values are:

| Parameter | Value |
|---|---:|
| **INPUT** | 36 |
| **OUTPUT** | 65 |