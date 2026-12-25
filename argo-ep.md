---
title: "ARGO 
subtitle: ""
date: 2026-12-21
git_url: "https://github.com/benjamin-ahlbrecht/argo-ep"
image_fpath: ""
image_description: ""
image_width: 1600
image_height: 765
og_image: ""
background: true
tags:
  - "Electrophysiology (EP)"
  - "Medical Devices"
---

## Abstract


## Background


## Introduction
### Exploring the [https://physionet.org/content/argo/1.0.0/#files-panel](ARGO Dataset)
> The ARGO dataset represents the first open-access dataset of post-ischemic VT EGMs featuring invasive and noninvasive electrophysiological recordings, as well as electroanatomical (EA) map data, including data annotation by three expert electrophysiologists and their final consensus.
- **Ischemia:** Reduced or blocked blood flow to a part of the body, starving the body of oxygen and nutrients.
- **Tachycardia:** A fast heart rate (>100bpm) at rest in adults. **Ventricular Tachycardia (VT)**: Fast or chaotic signals originating in the lower heart chambers.
- **Electrogram (EGM):** A graph of voltage over time that records local electrical activity inside an organ.

> The dataset includes unipolar and bipolar EGMs, 12-lead surface ECGs, and EA maps, for a total of 1962 entries collected from nine post-ischemic VT patients using the CARTO® 3 mapping system.
- **Unipolar EGMs:** Measure the electrical potential between a single exploring electrode inside the heart and a distant reference electrode. **Bipolar EGMs:** Measure the electrical potential difference between two closely spaced intracardiac electrodes
  - [Comparison of Unipolar and Bipolar Voltage Mapping for Localization of Left Atrial Arrhythmogenic Substrate in Patients With Atrial Fibrillation](https://www.frontiersin.org/journals/physiology/articles/10.3389/fphys.2020.575846/full)
- **Electroanatomical (EA) maps:** An anatomical mesh (of the heart) where each vertex of the mesh is shaded by its electrical activity. There are a number of different "views" of electrical activity a physician can visualize on an EA map. Additionally, we'll go into how data is collected by the mapping catheter:
  - **EA Map Data Collection:**
    - **Spatial Tracking:** Location of the catheter tip in 3D space using either *magnetic localization* or *impedence tracking*.
      - In **magnetic localization**, tiny sensors in the catheter tip ((NAME OF COMPONENT?)) detect low-level magnetic fields generated under the patient's table ((IS THIS A SPECIFICALLY-MANUFACTURED TABLE WITH THIS IN MIND FOR THE MAPPING CATHETER?)) ((IS THE HEIGHT INTERPOLATED BY THE STRENGTH OF THE FIELD ON THE CATHETER AND THE WIDTH/BREADTH BY THE STRENGTH OF THE FIELD ON THE TABLE?))
      - In **impedence tracking**, the system measures tiny electrical resistance changes between the catheter electrodes and skin patches on the patient's chest and back. ((AT ABBOTT, I BELIEVE THIS IS THE USE CASE OF OUR PRS PATCHES?)) ((IS magnetic localization less popular nowawadays since it requires additional, specialized capital equipment?)) ((This seems more accurate to an individual patient since it sorta takes into account individual patient anatomy?))
    - **Signal Acquisition:** Mapping catheters record 2 types of EGMs at each vertex in the mesh.
      - **Unipolar signals:** Voltage between a single catheter electrode and a distant reference (such as Wilson's Central Terminal). ((I would like additional background on this please and thank you. What is Wilson's Central Terminal? Why does this show direction? I'm confused all-around.))
      - **Bipolar signals:** Voltage difference between two closely spaced electrodes on the catheter (("Because distant noise hits both electrodes at the same time, subtracting them cancels out far-field interference and isolated sharp, local tissue activation." Can you clarify this? It seems to make more sense to me to average the signals received to each electrode to get a less-noisy one? Or, is this looking at a different approach?))
    - **Signal Annotation:** Software applies an **annotation algorithm** to place a timing marker on the waveform:
      - **Unipolar steepest downstroke:** Marks the point where the unipolar voltage drops the fastest. Physiologically, this aligns with the rapid depolarization upstroke of the heart muscle cells directly beneath the electrode. This is written as $-dV/dt_\text{max}$. ((How is this derivative calculated? Maybe the minimum of a smoothed line (EWMA or MA or something?)))
      - **Bipolar peak or onset:** Depending on the arrhythmia, the system marks the sharpest peak of the bipolar signal (common in standard activation mapping) or the latest high-frequency deflection (common in scar-related VT to capture slow, delayed conduction).
      - **Hybrid / Wavefront algorithms:** Modern systems combine both - they use the sharp bipolar signal to confirm true local contact and prevent far-field errors and the unipolar steepest downstroke inside that window to pinpoint the exact millisecond. ((What is meant by "wavefront" - is it like "we dig deeper into a portion of the wave with from one alogirthm with another algorith?"))
    - **WOI & Filtering:** Guardrails implemented to prevent the software from measuring the wrong heartbeat or noise ((Why is the wrong heartbeat a conern?)).
      - **Window of Interest (WOI):** The operator sets a fixed millisecond timeframe around the reference signal (e.g., -100 ms to +150 ms). The system ignores any electrical activity outside this window.
      - **Automated beat acceptance:** The software automatically rejects points if the catheter moved too much, if the patient had an irregular ectopic beat (Like a PVC), or if the cycle length didn't match the target rhythm. ((I'd like more background on this!))
  - **Electrical Map Views:**
    - **LAT (Activation) Map:** Displays the timing (in milliseconds) from when the electical wave arrives at each vertex in the mesh. The timing is relative to a reference point (e.g., when a mapping is inserted into a heart chamber), which we can call $t_\text{ref}$, and the current time, $t_\text{local}$. Together, the LAT of a mesh vertex is calculated simply as $\text{LAT} = t_\text{local} - t_\text{ref}$. ((In LATs, is $t_\text{ref}$ only calculated once, or is this calculated for each time point as-well, so we have a 2D array of LATs for a single vertex in the mesh (LATs over time basically; or, a 3D array of the mesh overall with a dimension of time)?))
    - **Voltage (Substrate) Map:** Measures signal amplitude in millivolts of the local heart tissue ((At each vertex of the mesh?)). Assists in identifying healthy tissue (high voltage) versus scar or fibrosis (low voltage) that can anchor arrhythmias. ((In ablation, we are essentially delivering energy scarring tissue and make it electically inert, right? Can this be used to identify ablation zones as well?))
    - **Propogation Map**: Animated wave movement show a dynamic pulse travaling across the 3D shell over time. This assists physicians in visualizing how an electrical wavefront spreads, splits, or pivots aroudn scar tissue. ((Can this be helpful to identify scars like in the voltage map?))
    - **Ripple Map:** Dynamic vertical bars rising from the surface of the 3D mesh in real time. Assists physicians in visualizing complex electrical activity in scarred areas without relying on automated timing annotations. ((What is the height of the bars measuring?? Does it looks like a physical wave of voltage traveling across the heart?))
    - **Fractionation / CFAE Map**: Displays signal complexity (number of rapid deflections or duration of a signal). Useful for locating areas of slow, disoragnized conduction or pivot points during complex atrial arrhythmias. ((I'd love more background on this physiologically, anatomically,)

## Methods


## Conclusion


## References


