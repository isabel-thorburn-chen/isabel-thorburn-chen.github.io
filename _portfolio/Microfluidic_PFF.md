---
title: "Enhanced Pinched Flow Fractionation Device"
excerpt: "A resin-printed mould for a PDMS microfluidic chip that sorts particles by size."
header:
  teaser: /assets/images/pff-device/teaserMF.jpg
gallery:
  - url: /assets/images/pff-device/cad-sketch.jpg
    image_path: /assets/images/pff-device/cad-sketch-th.jpg
    alt: "Parameterised channel sketch in Fusion"
    title: "Channel sketch"
  - url: /assets/images/pff-device/cad-channels.jpg
    image_path: /assets/images/pff-device/cad-channels-th.jpg
    alt: "Channel regions selected for the extrude"
    title: "Channel layout"
  - url: /assets/images/pff-device/cad-3d.jpg
    image_path: /assets/images/pff-device/cad-3d-th.jpg
    alt: "3D model of the mould"
    title: "Mould CAD"
  - url: /assets/images/pff-device/mould.jpg
    image_path: /assets/images/pff-device/mould-th.jpg
    alt: "Resin-printed mould"
    title: "Printed mould"
  - url: /assets/images/pff-device/plasma.jpg
    image_path: /assets/images/pff-device/plasma-th.jpg
    alt: "PDMS device and glass slide being plasma treated"
    title: "Plasma treating"
  - url: /assets/images/pff-device/device.jpg
    image_path: /assets/images/pff-device/device-th.jpg
    alt: "Cast PDMS device bonded to a glass slide"
    title: "Cast device"
  - url: /assets/images/pff-device/setup.jpg
    image_path: /assets/images/pff-device/setup-th.jpg
    alt: "Testing setup with syringe pumps"
    title: "Testing setup"
---

![Cast PDMS pinched flow fractionation device](/assets/images/pff-device/heroMF.jpg)

## Introduction

Pinched flow fractionation (PFF) is a way of sorting particles by size using only the shape of a microchannel. A sample stream and a buffer stream meet in a narrow "pinch", where the buffer pushes every particle flat against one wall. Because a particle's centre can only get as close to the wall as its own radius, larger particles sit slightly further from the wall than smaller ones. When the channel suddenly widens, the flow is laminar, so those small differences in position are scaled up by the ratio of the broad width to the pinch width, and the particles separate into size-dependent streams.

Enhanced PFF (EPFF) adds a snake-like divider to the broad section. The divider splits the flow into a sink, which removes most of the particle-free buffer, and an enhancing path, which captures only the thin layer of fluid carrying the particles. The enhancing path starts narrow and then widens, so it stretches just the particle-containing part of the flow. How much extra separation this gives depends on the ratio of the hydraulic resistances of the enhancing and sink paths, as described by [Vig and Kristensen (2008)](https://doi.org/10.1063/1.3028652).

### Application

One application is isolating circulating tumour cells (CTCs) from blood. CTCs are very rare compared with white blood cells, but they are larger, so a size-based method can separate them. [Pødenphant et al. (2015)](https://doi.org/10.1039/c5lc01014d) used PFF to separate cancer cells from white blood cells at efficiencies above 90%. Compared with filters, PFF is continuous and label-free and does not clog, and the cells are not squeezed through pores, so they stay viable for further analysis.

## Design

![Parameterised channel sketch in Fusion](/assets/images/pff-device/cad-sketch.jpg)

I designed the device to separate 53–63 µm and 125–150 µm particles. I chose a channel height of 0.3 mm so the largest particles would never be blocked, and a 0.6 mm pinch to meet the 2:1 width-to-height guideline. The broad section is 19 mm wide, which keeps the flow laminar and amplifies the particle positions by about 32×.

For the snake, I used the EPFF equation to maximise the resistance ratio R<sub>E</sub>/R<sub>S</sub>. I narrowed the entrance of the enhancing path to 1 mm and made it 10 mm long to raise its resistance, then widened it to 12 mm to spread the particle bands apart. The ratio could not be too high, because the enhancing path has to carry enough flow to capture the largest particles. I settled on R<sub>E</sub>/R<sub>S</sub> ≈ 4, which sends about 20% of the flow into the enhancing path. This captures particles up to about 120 µm in radius and should give about 3× more separation than plain PFF. The snake starts 7.5 mm after the pinch so the streamlines have time to spread out first.

To place the outlets, I used the minimum and maximum particle sizes to predict where each band would sit in the wide segment. The small particles should land 2.6–3.1 mm from the top wall and the large particles 6.2–7.4 mm. I put a 1.5 mm wall midway between the two bands (3.9–5.4 mm), giving about 0.75 mm of clearance on each side, and the sink feeds the buffer outlet. Every dimension is a parameter in Fusion, so the resistance ratio and the outlet split update automatically if a channel size changes.

![Channel regions selected for the extrude](/assets/images/pff-device/cad-channels.jpg)

| Parameter | Value |
|---|---|
| Channel height | 0.3 mm |
| Pinch (width × length) | 0.6 × 3 mm |
| Broad section width | 19 mm |
| Snake start (from pinch) | 7.5 mm |
| Narrow enhancing segment | 1.0 × 10 mm |
| Wide enhancing segment | 12 × 15 mm |
| Wall thickness | 1.5 mm |
| R<sub>E</sub> / R<sub>S</sub> | ≈ 4 |
| Outlet split (from top wall) | 3.9 / 5.4 mm |

![3D model of the mould](/assets/images/pff-device/cad-3d.jpg)

## Instructions

1. Design the mould in Fusion, with channels as raised features on the provided 25 × 75 mm base and 1 mm posts for the inlets and outlets.
2. Print on the Form 4 with the bottom face parallel to the build plate.
3. Wash for 5 minutes on the build plate and 5 minutes off it, then dry upside down for 30 minutes.
4. Cure for 60 seconds at room temperature with the supports still on, then remove the supports without touching the inside of the mould.
5. Pour 10:1 PDMS and cure it overnight at 55 °C.
6. Peel the PDMS off, plasma-treat it with a glass slide and bond the two together.
7. Insert the barbs and tubing, then connect the syringe pumps.

![Resin-printed mould](/assets/images/pff-device/mould.jpg)

![PDMS device and glass slide being plasma treated](/assets/images/pff-device/plasma.jpg)

![Cast PDMS device bonded to a glass slide](/assets/images/pff-device/device.jpg)

## Testing

![Testing setup with syringe pumps](/assets/images/pff-device/setup.jpg)

{% include video id="YOUR_YOUTUBE_ID" provider="youtube" %}

During testing, the syringe pump that controls the outlet flow rates broke down, so we could not set the flow split between the three outlets. The design depends on that split as the enhancing path needs about 20% of the flow, divided between the small and large outlets. Without it, the flow divided according to the downstream tubing instead of the design. [Describe what the video shows, e.g. where the particles travelled, whether they followed the top wall into the narrow path, and which outlets they reached.] [Mention any bubbles or other issues you saw.]

## Discussion

### Why resin printing?

Resin printing can produce 50 µm features and 25 µm layers with a smooth surface, which is needed for the PDMS to bond to the glass. Traditional soft lithography gives finer features but needs a cleanroom, masks and much more time. FDM printing is cheaper, but its layer lines and rougher surface would make the channels leak. With resin printing, I could go from CAD to a finished mould in a day, which made it easy to iterate.

### Scaling up or handling more particle sizes

To process more sample, several devices could run in parallel or be printed on the same chip. To sort more than two sizes, I could add more outlets along the wide segment, using the same equation to place a boundary between each pair of bands. The pinch width could also be changed to suit a different size range, since separation depends on the particle radius relative to the pinch. For very similar sizes, two EPFF stages could be run one after the other.

### What limits the smallest particle size?

The main limit is the printer. Separation depends on particle size relative to the pinch, and the pinch cannot be narrower than the printer allows, so very small particles barely move away from the wall. Surface roughness also matters as particles smaller than about 50 µm can get caught on, or follow, the roughness of the printed channel walls. Finally, the sample stream has to be thinner than the smallest particle radius in the pinch, which needs very high buffer-to-sample flow ratios. For sub-micron particles, Brownian motion would also blur the bands.

## Picture gallery

{% include gallery %}
