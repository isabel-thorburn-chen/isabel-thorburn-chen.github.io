---
title: "Enhanced Pinched Flow Fractionation Device"
excerpt: "A resin-printed mould for a PDMS microfluidic chip that sorts particles by size."
header:
  teaser: /assets/images/pff-device/teaserMF.jpg
gallery:
  - url: /assets/images/pff-device/cad-sketch.jpg
    image_path: /assets/images/pff-device/cad-sketch.jpg
    alt: "Parameterised channel sketch in Fusion"
    title: "Channel sketch"
  - url: /assets/images/pff-device/cad-channels.jpg
    image_path: /assets/images/pff-device/cad-channels.jpg
    alt: "Channel regions selected for the extrude"
    title: "Channel layout"
  - url: /assets/images/pff-device/cad-3d.jpg
    image_path: /assets/images/pff-device/cad-3d.jpg
    alt: "3D model of the mould"
    title: "Mould CAD"
  - url: /assets/images/pff-device/mould.jpg
    image_path: /assets/images/pff-device/mould.jpg
    alt: "Resin-printed mould"
    title: "Printed mould"
  - url: /assets/images/pff-device/plasma.jpg
    image_path: /assets/images/pff-device/plasma.jpg
    alt: "PDMS device and glass slide being plasma treated"
    title: "Plasma treating"
  - url: /assets/images/pff-device/device.jpg
    image_path: /assets/images/pff-device/device.jpg
    alt: "Cast PDMS device bonded to a glass slide"
    title: "Cast device"
  - url: /assets/images/pff-device/setup.jpg
    image_path: /assets/images/pff-device/setup.jpg
    alt: "Testing setup with syringe pumps"
    title: "Testing setup"
---

![Cast PDMS pinched flow fractionation device](/assets/images/pff-device/heroMF.jpg)

## Introduction

Pinched flow fractionation (PFF) is a way of sorting particles by size using only the shape of a microchannel. A sample stream and a buffer stream meet in a narrow "pinch", where the buffer pushes every particle flat against one wall. Because a particle's centre can only get as close to the wall as its own radius, larger particles sit slightly further from the wall than smaller ones. When the channel suddenly widens, the flow is laminar, so those small differences in position are scaled up by the ratio of the broad width to the pinch width, and the particles separate into streams based on their sizes.

Enhanced PFF (EPFF) adds a snake-like divider to the broad section. The divider splits the flow into a sink, which removes most of the particle-free buffer, and an enhancing path, which captures only the thin layer of fluid carrying the particles. The enhancing path starts narrow and then widens, so it stretches just the particle-containing part of the flow. How much extra separation this gives depends on the ratio of the hydraulic resistances of the enhancing and sink paths, as described by [Vig and Kristensen (2008)](https://doi.org/10.1063/1.3028652).

### Application

One application is isolating circulating tumour cells (CTCs) from blood. CTCs are very rare compared with white blood cells, but they are larger, so a size-based method can separate them. [Pødenphant et al. (2015)](https://doi.org/10.1039/c5lc01014d) used PFF to separate cancer cells from white blood cells at efficiencies above 90%. Compared with filters, PFF is continuous and label-free and does not clog, and the cells are not squeezed through pores, so they stay viable for further analysis.

My device is supposed to work at a larger scale, sorting 53–63 µm and 125–150 µm particles. Hypothetically, a sorter like this could grade microbeads or microcapsules for drug delivery, separate pollen or plankton by size in water samples, or remove oversized particles from a powder or slurry before it reaches a narrow nozzle.

## Design

![Parameterised channel sketch in Fusion](/assets/images/pff-device/cad-sketch.jpg)

I designed the device to separate 53–63 µm and 125–150 µm particles. I chose a channel height of 0.3 mm so the largest particles would never be blocked, and a 0.6 mm pinch to meet the 2:1 width-to-height guideline. The broad section is 19 mm wide, which keeps the flow laminar and amplifies the particle positions by about 32×.

For the snake, I used the EPFF equation to maximise the resistance ratio R<sub>E</sub>/R<sub>S</sub>. I narrowed the entrance of the enhancing path to 1 mm and made it 10 mm long to raise its resistance, then widened it to 12 mm to spread the particle bands apart. The ratio could not be too high, because the enhancing path has to carry enough flow to capture the largest particles. I settled on R<sub>E</sub>/R<sub>S</sub> ≈ 4, which sends about 20% of the flow into the enhancing path. This captures particles up to about 120 µm in radius and should give about 3× more separation than plain PFF. The snake starts 7.5 mm after the pinch so the streamlines have time to spread out first.

To place the outlets, I used the minimum and maximum particle sizes to predict where each band would sit in the wide segment. The small particles should land 2.6–3.1 mm from the top wall and the large particles 6.2–7.4 mm. I put a 1.5 mm wall midway between the two bands (3.9–5.4 mm), giving about 0.75 mm of clearance on each side, and the sink feeds the buffer outlet. Every dimension is a parameter in Fusion, so the resistance ratio and the outlet split update automatically if a channel size changes.

![Channel regions selected for the extrude](/assets/images/pff-device/cad-channels.jpg)

### Outlet geometry and ports

Each outlet is a triangle that tapers from the wide segment down to a 1 mm mouth. The small outlet collects the top 3.9 mm of the wide segment, the large outlet collects 5.4–12 mm, and the buffer outlet collects the 5.5 mm wide sink. Tapering gradually, instead of stepping down, keeps the streamlines smooth and avoids corners where bubbles collect. The 1 mm posts sit at each mouth, 45.5 mm from the end of the pinch and 2, 8.5 and 16.25 mm from the top wall, so the ports are at least 5 mm apart and well clear of the 3 mm bonding edge.

### Balancing the outlet flows

For the separation to work, each outlet has to take the right share of the flow. This split is about 80% through the buffer outlet, 12% through the large outlet and 8% through the small outlet. If one outlet pulls too much, the dividing streamlines shift and particles end up in the wrong outlet. In this year's setup, a syringe pump on each outlet withdraws fluid at a set rate, so the split is controlled directly instead of by channel resistance. In the geometry, the snake's resistances were sized to give the same 20/80 split between the enhancing path and the sink, so the pumps and the channels work together rather than against each other.

### Embedded CAD model

<iframe src="https://a360.co/4tVa00b" width="100%" height="500" frameborder="0" allowfullscreen></iframe>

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

## Procedure

### Printing the mould

1. The mould was designed in Fusion, with channels as raised features on the provided 25 × 75 mm base and 1 mm posts for the inlets and outlets.
2. It was then printed on the Form 4 with the bottom face parallel to the build plate.
3. When the print was complete, it was washed for 5 minutes on the build plate and 5 minutes off it, then dry upside down for 30 minutes.
4. Finally, it was cured for 60 seconds at room temperature with the supports still on, then remove the supports without touching the inside of the mould.

![Resin-printed mould](/assets/images/pff-device/mould.jpg)

### From mould to device

Once the mould was printed and post-processed, Professor Florian turned it into the final device and returned it to us for testing. Based on the assignment notes, the mould is coated with parylene, then SYLGARD 184 PDMS is mixed at 10:1, poured into the mould and cured overnight at 55 °C. The cured PDMS is peeled out, leaving through-holes where the posts were, then plasma-treated and bonded to a glass slide. Finally, the barbs and tubing are attached so the device can be connected to the syringe pumps.

![PDMS device and glass slide being plasma treated](/assets/images/pff-device/plasma.jpg)
*Plasma treating image supplied by Prof. Florian.*

![Cast PDMS device bonded to a glass slide](/assets/images/pff-device/device.jpg)

## Testing

![Testing setup with syringe pumps](/assets/images/pff-device/setup.jpg)

{% include video id="6YmO1yyFPwE" provider="youtube" %}

During testing, the syringe pump that controls the outlet flow rates broke down, so we could not set the flow split between the three outlets. The design depends on that split: the enhancing path needs about 20% of the flow, divided between the small and large outlets. Without the pump, the split was set only by the tubing.

In the video, the particles were pinched against the top wall and captured by the narrow enhancing path, and none left through the buffer outlet. No bubbles formed in the channels. However, every particle, small and large, left through the top (small) outlet. The large particles first followed a path towards the middle outlet, then veered into the top outlet just before the split. This suggests the top outlet was drawing more than its share of the flow, bending the streamlines near the split upwards.

We then lifted the middle outlet tube to vary the flow rate, the result flipped and every particle went to the middle (large) outlet instead. Lifting the tube should have added back-pressure to the middle outlet and sent even more flow to the top, so another change, such as a kink straightening or the other tubes moving, most likely caused this. Either way, it showed how sensitive the split is. A 1 cm difference in tube height adds about 100 Pa, hundreds of times more than the pressure drop through the channels. Without controlled outlet flow rates, the tubing decides where the particles go, not the channel design.

## Future improvements

- **Longer, resistance-matched outlet channels.** In testing, every particle went to whichever outlet happened to draw the most flow, first the top and then the middle. Making the outlet channels longer and narrower, with each one's resistance matched to its share of the flow, would make the channels set the split instead of the tubing. A longer channel adds far more resistance than a small change in tube height, so the split would barely move.
- **Fix the tubing in place.** Lifting a single outlet tube flipped every particle from the top outlet to the middle one. Clamping all the outlet tubes at the same height and keeping them the same length would stop small movements from changing the result. (This would not need to be applied if the syringe pump had been used.)
- **Tune the split while watching.** The large particles looked like they were heading for the middle outlet before veering into the top one, so the bands were close to where they should be. With a working outlet pump, the outlet flow rates could be adjusted during the test until the dividing streamline sits between the two bands, then those rates used for the full run.

## Discussion

### Why coat the mould with parylene?

Resin-printed moulds can leach uncured monomer and photoinitiator from their surface. These chemicals poison the platinum catalyst that cures PDMS, leaving the PDMS sticky or uncured where it touches the mould. A thin, vapour-deposited parylene coating seals the resin surface with an inert barrier, so the PDMS cures properly and releases cleanly. The coating is only a few microns thick and conformal, so it does not noticeably change the channel dimensions.

### Why resin printing?

Resin printing can produce 50 µm features and 25 µm layers with a smooth surface, which is needed for the PDMS to bond to the glass. Traditional soft lithography gives finer features but needs a cleanroom, masks and much more time. FFF printing is cheaper, but its layer lines and rougher surface would make the channels leak. With resin printing, I could go from CAD to a finished mould in a day, which made it easy to iterate.

### Scaling up or handling more particle sizes

To process more sample, several devices could run in parallel or be printed on the same chip. To sort more than two sizes, I could add more outlets along the wide segment, using the same equation to place a boundary between each pair of bands. The pinch width could also be changed to suit a different size range, since separation depends on the particle radius relative to the pinch. For very similar sizes, two EPFF stages could be run one after the other.

### What limits the smallest particle size?

The main limit is the printer. Separation depends on particle size relative to the pinch, and the pinch cannot be narrower than the printer allows, so very small particles barely move away from the wall. Surface roughness also matters: particles smaller than about 50 µm can get caught on, or follow, the roughness of the printed channel walls. Finally, the sample stream has to be thinner than the smallest particle radius in the pinch, which needs very high buffer-to-sample flow ratios. For sub-micron particles, Brownian motion would also blur the bands.

## Picture gallery

{% include gallery caption="CAD, mould, setup and finished device up close" %}
