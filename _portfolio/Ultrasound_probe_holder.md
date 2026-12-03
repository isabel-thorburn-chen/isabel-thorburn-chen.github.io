---
title: "Ultrasound Probe Holder for Nurse Ellie"
excerpt: "A custom-fitted, top-down modelled holder that lets an ER nurse use either ultrasound probe without a hand."
header:
  teaser: /assets/images/ultrasound/teaser.jpg
gallery:
  - url: /assets/images/ultrasound/v1-print.jpg
    image_path: /assets/images/ultrasound/v1-print-th.jpg
    alt: "First prototype with press-fit peg caps"
    title: "Version 1: press-fit peg caps"
  - url: /assets/images/ultrasound/v2-palm-plate.jpg
    image_path: /assets/images/ultrasound/v2-palm-plate-th.jpg
    alt: "Version 2 palm plate on its own"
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

The holder has three printed parts and off-the-shelf fastenings:

- **Palm plate:** a custom-fitted plate that sits against Ellie's palm, with a recess for a padded liner, two strap tabs, and dovetail rails either side of the probe seat.
- **Two probe caps,** one per probe: each cap wraps the front of its probe and slides onto the rails until a detent clicks it into place.
- **Strap and pad:** 1" nylon webbing with a side-release buckle runs diagonally around the back of her hand, and a vinyl-covered 2 mm neoprene pad lines the plate.

To swap probes, Ellie slides one cap off, lifts the probe out of its seat, drops in the other probe and slides its cap on. No tools are needed.

<iframe src="https://a360.co/4lqhPbQ" width="100%" height="500" frameborder="0" allowfullscreen></iframe>

## Top-down modelling

Top-down modelling means designing parts inside the assembly, using the existing geometry as references, so parts fit by construction and update when that geometry changes. I used a hybrid approach: printed parts were modelled in context, and off-the-shelf parts were brought in separately.

I started by inserting the 3D scan of Ellie's arm and grounding it, then positioned the slim and large probe models with their handles overlapping near her palm and fixed them to the arm with As-Built joints.

**Palm plate (driven by the scan and the probes).** I projected the scan's outline onto a sketch plane through the middle of her hand and closed it at the wrist with a line, so the plate stops short of the wrist joint and leaves her wrist free. I extruded this outline towards the probes, then cut it with the scan to give a surface matching her palm, and with both probes to create a seat. A second instance of the scan, offset 2.5 mm, cut the recess for the pad. The plate's outline, palm surface, seat and pad recess all come directly from other components.

**Probe caps (driven by the probes and the plate).** Each cap started as a block spanning the plate's flanges, extruded to just past the front of its probe. Cutting it with its own probe created the channel, and cutting it with the plate created the dovetail grooves and detent notch automatically. Clearances were then added with Press Pull.

The design is parametric, therefore, strap slot sizes, tab angle, rail dimensions, clearances and cap height are all user parameters, so I can adjust the fit after testing without remodelling. The caps are joined to the plate with As-Built Slider joints, which show how they slide on.

## Why this design, and testing

My first prototype used press-fit caps on small pegs. When printed, the pegs wouldn't go into the holes since the holes had been cut by the pegs themselves, leaving zero clearance. Several edges were also sharp. Screwing the caps on would have been more secure, but it would have meant Ellie needing a tool every time she changed probes, which isn't practical in an ER.

![First prototype with press-fit peg caps](/assets/images/ultrasound/v1-print.jpg)

I switched to dovetail rails with a 0.25 mm clearance and a 0.4 mm detent. These hold the cap firmly against pulling off, while still letting Ellie slide it off by hand. Pressing down pushes the probe into the seat, and the flare at the probe's head stops it sliding up. I also slimmed the plate, rounded the caps to follow the probe, filleted the outer edges, and added a padded liner for comfort.

The strap runs diagonally across the back of her hand, so it pulls the plate into her palm and resists it sliding off the end of the hand. A side-release buckle can be done up and released one-handed.

[Version 2 testing: fit on the plaster hand, whether each probe stayed in place under firm pressure, how easily the caps slid on and off, comfort of the edges and pad, and whether the strap held the plate snugly.]

![Pressing the probe down on a table to test stability](/assets/images/ultrasound/v2-pressure-test.jpg)

## Limitations and future improvements

- **Strap hygiene:** nylon webbing is absorbent and can't be fully disinfected by wiping. A clinical version would use a vinyl-coated or silicone strap.
- **Thumb tab:** the caps would be easier to remove one-handed with a thumb tab.
- **Tolerances:** the rail clearance and detent are first estimates and may need adjusting after testing.
- **Scan resolution:** the scan's faceted surface gives a slightly rough palm side. A smoothed scan would give a cleaner fit.
- **Testing with Ellie:** the design was tested on a plaster model, not Ellie herself, so comfort over a full shift and the probe angle still need confirming with her.

## Material choice

The plate and caps are printed in **Formlabs Tough 1500 Resin** on the Form 4. Formlabs has evaluated it for skin contact under ISO 10993-1, and it passed as not cytotoxic, not an irritant and not a sensitiser, as long as the published post-processing is followed ([Formlabs](https://formlabs.com/global/blog/tough-1500-certified-for-skin-contact/)). For wipe compatibility, the V2 datasheet reports 24-hour immersion weight gains of 6.54% in isopropyl alcohol, −0.05% in ~5% bleach and 0.31% in 3% hydrogen peroxide ([Tough 1500 V2 datasheet](https://formlabs-media.formlabs.com/datasheets/25011041-TDS-ENUS-0.pdf)). Germicidal wipes only contact the surface briefly, so alcohol wipes should be acceptable, and bleach and peroxide wipes are the best match. The pad uses **2 mm neoprene covered in vinyl**, so the surface touching her skin can be wiped.

## Assembly instructions

1. Glue the vinyl-covered neoprene pad into the plate's recess with E6000 and let it cure.
2. Thread the webbing through the top tab and fix it with a tri-glide. Thread the other end through the bottom tab and attach the buckle.
3. Place the plate against the palm and fasten the buckle around the back of the hand. Tighten by pulling the loose end.
4. Seat the probe in the plate, then slide its cap down the rails until it clicks.

## Picture gallery

{% include gallery caption="Prototypes, parts and the holder in use" %}
