# Chameleon Attack

## Introduction

We design a novel type of adversarial patch —— the adaptive patch (AP) to address the problem that non-planar objects like persons in motion are difficult to hide from a real-world object detector, which can switch the displayed patch automatically according to different distances and angles, just like a chameleon that can change its patterns in different conditions.

We implemented the AP to hide some moving non-planar objects. Then we evaluate the effectiveness of the Chameleon Attack on YOLO V2-4 and SSD (Single Shot MultiBox Detector) in both the digital world and the real world.

## Warning up

First, let's use AP to hide a toy dog.

[Toy dog demonstration (MP4)](./Using%20the%20AP%20to%20make%20a%20dog%20disappear%20from%20YOLO%20V3.mp4)

## Why do we need an adaptive patch?

Now, let's use the AP to hide a toy truck, and we can know why the AP is necessary.

[Toy truck demonstration (MP4)](./Using%20the%20AP%20to%20make%20a%20truck%20disappear%20from%20YOLO%20V3.mp4)

## The performance of the Chameleon Attack.

Let's use zero, one and two patches to carry out the attack and see the difference.

[Comparison across viewing distances (MP4)](./Chameleon%20Attack%20for%20Different%20Distances.mp4)

## Making the attack more realistic!

Holding a tablet in front of the chest while walking may be strange and suspicious. Don't worry, we can make it super realistic! Putting the tablet into a transparent handbag, we can make the attack look natural but still be effective.

[Handbag demonstration (MP4)](./Chameleon%20Attack%20by%20a%20handbag.mp4)

[Additional physical demonstration (MP4)](./realistic%20demo%20of%20CA.mp4)

## Summary

Though it is kind of strange to hold a tablet in front of the body, we try our best to make the patch looks like the screensaver to some extent.

It is a trade-off whether we want the effectiveness or the stealthiness of the adversarial patch. With the progress of material science, maybe we will have a better displayer like a screen on the T-shirt to carry out the adversarial attack. Therefore, we believe the idea of the AP is a better solution for the adversarial attack in the real world.
