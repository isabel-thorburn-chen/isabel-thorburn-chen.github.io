---
title: "Ultrasound Probe Holder for Nurse Ellie"
excerpt: "A custom-fitted, wipe-clean holder that lets an ER nurse use either ultrasound probe without a hand."
header:
  teaser: /assets/images/ultrasound/teaser.jpg
gallery:
  - url: /assets/images/ultrasound/v1-print.jpg
    image_path: /assets/images/ultrasound/v1-print-th.jpg
    alt: "First prototype in Tough 1500 resin with press-fit peg caps"
    title: "Version 1: resin print with peg caps"
  - url: /assets/images/ultrasound/v2-palm-plate.jpg
    image_path: /assets/images/ultrasound/v2-palm-plate-th.jpg
    alt: "Version 2 palm plate printed in Nylon 12"
    title: "Version 2: palm plate"
  - url: /assets/images/ultrasound/v2-cap-large.jpg
    image_path: /assets/images/ultrasound/v2-cap-large-th.jpg
    alt: "Cap for the large probe"
    title: "Large probe cap"
  - url: /assets/images/ultrasound/v2-cap-slim.jpg
    image_path: /assets/images/ultrasound/v2-cap-slim-th.jpg
    alt: "Cap for the slim probe"
    title: "Slim probe cap"
  - url: /assets/images/ultrasound/v2-rails-closeup.jpg
    image_path: /assets/images/ultrasound/v2-rails-closeup-th.jpg
    alt: "Close-up of a cap on the dovetail rails"
    title: "Dovetail rails and detent"
  - url: /assets/images/ultrasound/v2-mounted-large.jpg
    image_path: /assets/images/ultrasound/v2-mounted-large-th.jpg
    alt: "Holder on the plaster hand with the large probe"
    title: "Mounted with the large probe"
  - url: /assets/images/ultrasound/v2-mounted-slim.jpg
    image_path: /assets/images/ultrasound/v2-mounted-slim-th.jpg
    alt: "Holder on the plaster hand with the slim probe"
    title: "Mounted with the slim probe"
---

![Holder on the plaster hand with a probe in place](/assets/images/ultrasound/hero.jpg)

## Ellie's need

Ellie is an ER nurse whose hand ends just above the wrist. She has full wrist mobility, which she uses to steer an ultrasound probe, but nothing to grip it with. At the moment she tapes the probe to her arm. That works, but the probe shifts over time and when she presses down, and the tape looks makeshift. She joked about having to reassure patients that she knows what she's doing. She needed a holder that fits both of her department's probes, keeps them close to her palm and stable under pressure, survives germicidal wipes, and looks like a professional piece of equipment.

## Design overview

The holder has three printed parts and an off-the-shelf strap:

- **Palm plate:** a custom-fitted plate that sits against Ellie's palm, with two strap tabs and dovetail rails either side of the probe seat.
- **Two probe caps,** one per probe: each cap wraps the front of its probe and slides onto the rails until a detent clicks it into place.
- **Strap:** 1" nylon webbing with a side-release buckle runs diagonally around the back of her hand.

To swap probes, Ellie slides one cap off, lifts the probe out of its seat, drops in the other probe and slides its cap on. No tools are needed.

<iframe src="PASTE_FUSION_EMBED_URL_HERE" width="100%" height="500" frameborder="0" allowfullscreen></iframe>

## Designing around Ellie's wrist

Ellie's wrist is her most useful tool: she uses it to tilt, rock and angle the probe, the way a nurse with a hand would use their fingers. So my priority was to keep all of that motion free rather than add mechanical joints to replace it.

- **The plate stops before the wrist.** I closed off the plate outline just in front of the wrist crease and controlled that edge with a parameter, so nothing rigid crosses the joint and flexing, extending and side-bending her wrist aren't blocked.
- **The strap stays on the hand.** The strap runs diagonally around the back of the hand and stays in front of the wrist crease, so it holds the plate in place without tightening when she bends her wrist.
- **The probe moves with her hand.** The plate fits her palm closely and the probe locks rigidly into it, so every wrist movement goes straight to the probe. Rotating her forearm turns the probe as well.
- **No extra joint, for now.** The brief suggested one degree of freedom might help the probe follow the patient's arm. I chose not to add one in this version, because her wrist already gives her a wide range with fine control, and a loose joint would add wobble when she presses down. A lockable rotating carriage is the first thing I would add next (see below).

![Holder on the plaster hand with the wrist bent](/assets/images/ultrasound/v2-wrist-motion.jpg)

## Top-down modelling

Top-down modelling means designing parts inside the assembly, using the existing geometry as references, so parts fit by construction and update when that geometry changes. I used a hybrid approach in a Hybrid Design: the printed parts were modelled in context as components of the assembly, and the reference models and strap were brought in separately.

I started by inserting the 3D scan of Ellie's arm and grounding it, then positioned the slim and large probe models with their handles overlapping near her palm and fixed them to the arm with As-Built joints.

**Palm plate (driven by the scan and the probes).** I projected the scan's outline onto a sketch plane through the middle of her hand and closed it at the wrist with a line. I extruded this outline towards the probes, then cut it with the scan to give a surface matching her palm, and with both probes to create a seat. A second instance of the scan, offset 2.5 mm, cut a recess for a padded liner. The plate's outline, palm surface and seat all come directly from other components.

**Probe caps (driven by the probes and the plate).** Each cap started as a block spanning the plate's flanges, extruded to just past the front of its probe. Cutting it with its own probe created the channel, and cutting it with the plate created the dovetail grooves and detent notch automatically. Clearances were then added with Press Pull, and the front corners were rounded so each cap follows the shape of its probe.

The design is parametric: strap slot sizes, tab angle, rail dimensions, clearances and cap height are all user parameters, so I could adjust the fit for a different printing process without remodelling. The palm plate is joined to the arm with an As-Built Rigid joint, and each cap is joined to the plate with an As-Built Slider joint, which shows how the caps slide on.

## Why this design, and testing

My first prototype was printed in Tough 1500 resin and used press-fit caps on small pegs. When printed, the pegs wouldn't go into the holes: the holes had been cut by the pegs themselves, leaving zero clearance. The part also needed a lot of supports, which left a rough, bumpy surface, and several edges were sharp. Screwing the caps on would have been more secure, but it would have meant Ellie needing a tool every time she changed probes, which isn't practical in an ER.

![First prototype in Tough 1500 resin](/assets/images/ultrasound/v1-print.jpg)

For version 2 I switched to dovetail rails with a click detent. The rails stop the cap pulling straight off while still letting Ellie slide it off by hand. Pressing down pushes the probe into the seat, and the flare at the probe's head stops it sliding up. I also slimmed the plate, rounded the caps and filleted far more edges than in the first version, so there are no sharp corners against her skin.

The strap runs diagonally across the back of her hand, so it pulls the plate into her palm and resists it sliding off the end of the hand. A side-release buckle can be done up and released one-handed.

In testing, everything fitted well. The plate sat securely on the plaster hand, both probes stayed in place under firm pressure, and the caps clicked onto the rails as intended. Ellie liked that she kept the full range of motion in her wrist. The main drawback was putting the caps on: the probe had to sit in a very precise position in the seat for the cap to slide over it easily, which made swapping probes fiddly.

![Pressing the probe down on a table to test stability](/assets/images/ultrasound/v2-pressure-test.jpg)

## Material choice

I printed version 2 in **Nylon 12 on the Formlabs Fuse** (powder printing) instead of resin. Powder printing doesn't need supports, so the rails, grooves and palm surface came out clean, without the support marks that made the resin print rough. Nylon 12 is also slightly flexible, which suits a detent that is clicked on and off repeatedly.

Formlabs lists Nylon 12 as biocompatible for skin contact and notes that its prints absorb very little moisture and resist chemicals ([Formlabs](https://formlabs.com/products/nylon-12-powder/)), which matters for a part that will be wiped with germicidal wipes. The trade-off is that a powder-printed surface is slightly grainy, so it is harder to wipe completely clean than smooth moulded plastic.

Changing process meant changing tolerances. Following Formlabs' minimum assembly tolerance of 0.4 mm for larger features on Fuse printers ([Fuse Series SLS Design Guide](https://formlabs.com/global/white-papers/fuse-series-sls-design-guide/)), I increased the rail clearance from 0.25 mm to 0.4 mm and the detent height from 0.4 mm to 0.7 mm, so the cap still has 0.3 mm of interference to click over. Because these were parameters, the change only took a few edits.

## Limitations and future improvements

- **Rotating carriage:** I would mount the probe on a separate carriage attached to the plate that can rotate in the plane parallel to her wrist, with detents to lock it at set angles. That would give Ellie the extra degree of freedom the brief suggested without adding wobble under pressure.
- **Easier cap fitting:** sliding a cap on needed the probe to be lined up very precisely. I would add chamfered lead-ins at the top of the rails and the mouth of each cap, and a little more clearance in the probe channel, so the cap guides the probe into position as it slides on.
- **Padding:** I modelled a recess for a vinyl-covered neoprene liner but didn't add the liner. It would make the plate more comfortable over a full shift.
- **Strap hygiene:** nylon webbing is absorbent and can't be fully disinfected by wiping. A clinical version would use a vinyl-coated or silicone strap.
- **Surface finish:** the powder-printed surface could be smoothed or sealed to make wiping more effective.
- **Testing with Ellie:** the design was tested on a plaster model, not Ellie herself, so comfort over a full shift and the probe angle still need confirming with her.

## Assembly instructions

1. Thread the webbing through the top tab and fix it with a tri-glide. Thread the other end through the bottom tab and attach the buckle.
2. Place the plate against the palm and fasten the buckle around the back of the hand. Tighten by pulling the loose end.
3. Seat the probe in the plate, then slide its cap down the rails until it clicks.

## Picture gallery

{% include gallery caption="Prototypes, parts and the holder in use" %}
