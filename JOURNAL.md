---
title: "Ottik E01"
github: "https://github.com/Yunykk/ottik-E01"
description: "Ottik E01 is a pair of  wired in-ear monitors, with removable cables and individualy turned acoustics. "
created_at: "2026-12-03"
total_time: "8h 30m"
---

# December 5, 2026: Initial Research & Hybrid IEM Concept
<!-- fabricate:entry 4746 -->

Soooo, first steps!!


First i explored dif types of in-ear monitors and decided to builed universal IEMs and not custom-fit ones
Read some info bout dynamic and balanced armature drivers, and decided to use a hybrid conf with one dynamic and two armature drivers per ear
Explored different driver models and reviewed preliminary crossover calculations with AI assist (i couldn't do it on my own, its ultra mega complicated, i tried)
Decided to use detachable 0.78mm 2pin cables
Planned a custom crossover PCB and a removable faceplate for easier repairs and modifications, then defined the desired sound signature and design direction
Will be simulating the crossover, cause buying some audio testing thingy is to expensive and one time use isn't woth it

![](https://fabricate.hackclub-assets.com/effc0c058cf55102487aa6e62f75538f718db52709c2d51609e6902055f4ca43/image-png/%D0%97%D0%BD%D1%96%D0%BC%D0%BE%D0%BA%20%D0%B5%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-05%20123241.png)
![](https://fabricate.hackclub-assets.com/f9d709e59f8b8eec925a227ee176ab8bc686d194faffce58af7f5074759c642a/image-png/%D0%97%D0%BD%D1%96%D0%BC%D0%BE%D0%BA%20%D0%B5%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-05%20123227.png)

**Total time spent: 3h 30m**

# December 11, 2026: Driver Research & Sound Signature
<!-- fabricate:entry 5911 -->

Time to actually choose the drivers!!

I started looking deeper into different driver models and comparing their frequency responses, impedance, sensitivity and dimensions. With AI assistance, I explored different combinations of dynamic and balanced armature drivers.

I also spent some time figuring out what I actually want these IEMs to sound like. Bass is REALLY important to me, especially because of the music I listen to and produce myself.

I decided to use measurements of the Galaxy Buds2 Pro, 7Hz Zero 2 and Truthear Zero:RED as references. My current goal is to have around 3–4 dB more bass than the Buds2 Pro at 50–95 Hz, while keeping the vocals clear.

After comparing different drivers, the Ole Wolff OWR-0745T-32 became a promising candidate for the bass.

![](https://fabricate.hackclub-assets.com/ab9f93ff4af97a3e5aedd0cdb709f523206989001d6fffbdb2f4f067eedf5da3/image-png/OTTIK-E01-driver-comparison-EN.png)

**Total time spent: 2h**

# December 11, 2026 (entry 2): Crossover Simulation & Bass Optimization
<!-- fabricate:entry 5913 -->

Now comes the complicated part, the crossover

I explored different crossover configurations and reviewed simulations to understand how different drivers could work together.

The first results weren't exactly what I wanted, especially in terms of bass. So I decided to explore more configurations and focus more on the lower frequencies.

One of the problems was that increasing the bass also increased the lower mids, which could potentially make the sound muddy.

After reviewing another round of simulations, I decided on this configuration for the first prototype:

- Ole Wolff OWR-0745T-32 for bass
- Knowles ED-26805-000 for mids
- Knowles WBFK-30095-000 for highs

I also want to make the tweeter branch disconnectable, so I can experiment with both two-driver and three-driver configurations without rebuilding the entire IEM.

Obviously, these are still simulations, and I won't know how good the headphones actually sound until I build them. But now I finally have a direction for the electronics and the internal construction!

![](https://fabricate.hackclub-assets.com/69b23dede76937186012bb07ce8dd88875958cc37b12a028f2a8fb68b38a741c/image-png/OTTIK-E01-bass-recheck-EN.png)
![](https://fabricate.hackclub-assets.com/e8cb8b90bfa2583419bf6e4e2d784bcf089099e67c0c4c0cef0febdd4d1300b5/image-png/OTTIK-E01-ACHH-EN.png)

**Total time spent: 3h**
