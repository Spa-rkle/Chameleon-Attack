# Chameleon Attack

## Introduction

We developed an adaptive patch to study a challenge in object detection: a moving three-dimensional object can look quite different across views. Like a chameleon, the displayed pattern changes as the view changes.

We evaluated the approach with YOLOv2, YOLOv3, YOLOv4, and SSD (Single Shot MultiBox Detector), using both digital experiments and physical recordings.

## Warning up

We begin with a toy dog. The video shows how its detection changes in YOLOv3.

[Toy dog demonstration (MP4)](./Using%20the%20AP%20to%20make%20a%20dog%20disappear%20from%20YOLO%20V3.mp4)

## Why do we need an adaptive patch?

Next, we turn to a toy truck. The change in detection across views illustrates why we chose an adaptive pattern.

[Toy truck demonstration (MP4)](./Using%20the%20AP%20to%20make%20a%20truck%20disappear%20from%20YOLO%20V3.mp4)

## The performance of the Chameleon Attack.

We compare detection with and without a patch, then look at how the results vary across the other test conditions.

[Comparison across viewing distances (MP4)](./Chameleon%20Attack%20for%20Different%20Distances.mp4)

## Making the attack more realistic!

Holding a display while walking can draw attention. In these recordings, we consider how the equipment looks during a physical demonstration as well as what the detector reports.

- [Handbag demonstration (MP4)](./Chameleon%20Attack%20by%20a%20handbag.mp4)
- [Additional physical demonstration (MP4)](./realistic%20demo%20of%20CA.mp4)

## Summary

The display is still visible in our setup. The pattern itself can look less conspicuous when it resembles an ordinary screen image.

Our experiments illustrate a trade-off between changing the detector’s output and keeping the display unobtrusive. New display materials could change that balance in future work.
