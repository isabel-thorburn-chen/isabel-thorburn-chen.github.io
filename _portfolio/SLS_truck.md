---
title: "Generative Design SLS Truck Hanger + Motor Mount"
excerpt: "A lightweight electric skateboard hanger with an integrated motor mount, generated in Fusion and printed in nylon by powder bed fusion."
header:
  teaser: /assets/images/sls-truck/teaser.jpg
gallery:
  - url: /assets/images/sls-truck/print-alone.jpg
    image_path: /assets/images/sls-truck/print-alone.jpg
    alt: "Printed nylon hanger on its own"
    title: "Printed hanger"
  - url: /assets/images/sls-truck/print-on-deck.jpg
    image_path: /assets/images/sls-truck/print-on-deck.jpg
    alt: "Printed hanger assembled onto the longboard deck"
    title: "Assembled on the deck"
  - url: /assets/images/sls-truck/print-name.jpg
    image_path: /assets/images/sls-truck/print-name.jpg
    alt: "Name cut into the printed hanger"
    title: "Name cut into the part"
  - url: /assets/images/sls-truck/print-pivot-closeup.jpg
    image_path: /assets/images/sls-truck/print-pivot-closeup.jpg
    alt: "Close-up of the pivot and kingpin area"
    title: "Pivot and kingpin close-up"
  - url: /assets/images/sls-truck/print-broken.jpg
    image_path: /assets/images/sls-truck/print-broken.jpg
    alt: "Broken hanger with darkened contact areas"
    title: "Broken hanger after fitting"
  - url: /assets/images/sls-truck/outcome-alsi10mg.jpg
    image_path: /assets/images/sls-truck/outcome-alsi10mg.jpg
    alt: "AlSi10Mg generative design outcome"
    title: "AlSi10Mg outcome"
  - url: /assets/images/sls-truck/outcome-174ph.jpg
    image_path: /assets/images/sls-truck/outcome-174ph.jpg
    alt: "17-4 PH generative design outcome"
    title: "17-4 PH outcome"
  - url: /assets/images/sls-truck/render-longboard.jpg
    image_path: /assets/images/sls-truck/render-longboard.jpg
    alt: "Rendering of the longboard with the generative design trucks"
    title: "Longboard render"
  - url: /assets/images/sls-truck/setup-preserves.jpg
    image_path: /assets/images/sls-truck/setup-preserves.jpg
    alt: "Preserve geometry for the study"
    title: "Preserve geometry"
  - url: /assets/images/sls-truck/setup-obstacles.jpg
    image_path: /assets/images/sls-truck/setup-obstacles.jpg
    alt: "Obstacle geometry for the study"
    title: "Obstacle geometry"
  - url: /assets/images/sls-truck/setup-loads.jpg
    image_path: /assets/images/sls-truck/setup-loads.jpg
    alt: "Rider weight loads and fixed constraints"
    title: "Loads and constraints"
---

![Printed generative design hanger on the longboard](/assets/images/sls-truck/hero.jpg)

## Objective

The aim of this project was to use generative design to create a lightweight skateboard truck hanger with an integrated mount for a Flipsky 6374 brushless DC motor. On a normal electric board, the hanger and the motor mount are separate parts clamped together. Merging them into one part lets the software optimise both at once, so loads from the motor and the rider take the most direct path into the board. The study was run for two metals used in powder bed fusion, AlSi10Mg aluminium and 17-4 PH stainless steel, and one outcome was printed in nylon to check fit and assembly.

## Embedded models

**AlSi10Mg outcome**

<iframe src="https://a360.co/4Bqt7BE" width="100%" height="500" frameborder="0" allowfullscreen></iframe>

**17-4 PH outcome**

<iframe src="https://a360.co/4CYO881" width="100%" height="500" frameborder="0" allowfullscreen></iframe>

## Study setup

### Preserve geometry

Preserve geometry is the part of the design that the software has to keep. I used five preserve bodies:

- **Both axle ends**, so the bearing seat diameter and spacing stay exactly the same.
- **The pivot nose**, cut from a copy of the original hanger with a plane just behind where the nose meets the body.
- **A ring around the kingpin hole**, made by offsetting the hole outline by 5 mm and intersecting it with a copy of the hanger. This keeps the oval cutout that lets the hanger rotate onto the kingpin, and both bushing seat faces.
- **The whole motor mounting plate**, which keeps the bolt slots, the shaft hole and the flat face against the motor.

![Preserve geometry](/assets/images/sls-truck/setup-preserves.jpg)

### Obstacle geometry

Obstacles are regions the design can't grow into. I used the real parts of the assembly as obstacles. This included the wheels, both pulleys, the motor, the bushings, kingpin, nut and washers, the baseplate, pivot cup and axle washers. The belt was a surface body, which generative design won't accept, so I thickened it into a solid. I also added four cylinders coming out of the motor bolt slots, so there is always room for the bolt heads and an Allen key.

A 3 mm obstacle offset was added around the belt, motor, kingpin, nut and washers, so nothing rubs and there is some allowance for print inaccuracy. I didn't offset the bushings, wheels, pulleys or pivot cup, because the hanger has to touch them.

![Obstacle geometry](/assets/images/sls-truck/setup-obstacles.jpg)

### Constraints, materials and criteria

In reality the hanger is held by compressible bushings and a pivot that can rotate, but generative design needs fixed supports. As the brief specified, I fixed the pivot nose and the bushing seat faces of the kingpin ring, and left the axle ends and motor plate free. The study used AlSi10Mg and 17-4 PH, with the objective of minimising mass, a minimum safety factor of 2, and the manufacturing method set to Unrestricted.

## Loads

I set up five separate load cases instead of applying everything at once. This makes the design survive each situation on its own without having to survive all of them at the same moment, which would make it heavier than it needs to be.

| Load case | Force | Magnitude | Location | Rationale |
|---|---|---|---|---|
| 1 Riding | Rider force L / R | 550 N each, towards the deck | Left and right bearing seats | 90 kg rider = 883 N, shared between 4 wheels, × 2.5 for bumps and pushing |
| 2 Carving | Rider force L / R | 550 N each | Bearing seats | As load case 1 |
|  | Lateral carve L / R | 300 N each, along the axle | Bearing seats | Cornering grip of about 0.5× the load on each wheel |
| 3 Accelerating | Rider force L / R | 550 N each | Bearing seats | As load case 1 |
|  | Motor torque | 8 N·m | Motor mounting plate | Rated torque of the Flipsky 6374 |
|  | Belt pull on motor | 560 N, towards the axle | Motor shaft hole | 8 N·m ÷ 14.3 mm pitch radius of the 18T pulley |
|  | Belt pull on axle | 560 N, towards the motor | Drive-side axle end | Equal and opposite belt force at the 36T pulley |
| 4 Regen braking | As load case 3, torque reversed | 8 N·m / 560 N | As load case 3 | Regenerative braking reverses the motor torque |
| 5 Impact | Impact L | 1100 N, towards the deck | One axle end | The whole truck's share of the load landing on one wheel, such as dropping off a kerb |

![Rider weight loads and fixed constraints](/assets/images/sls-truck/setup-loads.jpg)

## Results

![AlSi10Mg outcome](/assets/images/sls-truck/outcome-alsi10mg.jpg)

![17-4 PH outcome](/assets/images/sls-truck/outcome-174ph.jpg)

| | AlSi10Mg | 17-4 PH |
|---|---|---|
| Mass | 173 g | 505 g |
| Volume | 64,764 mm³ | 64,700 mm³ |
| Maximum von Mises stress | 82.6 MPa | 83.1 MPa |
| Minimum safety factor | 2.9 | 7.2 |
| Maximum displacement | 0.60 mm | 0.21 mm |

I printed the AlSi10Mg outcome, because it is about a third of the mass of the steel one and its safety factor is closest to the target of 2.

## Rendering

![Rendering of the longboard with the generative design trucks](/assets/images/sls-truck/render-longboard.jpg)

## Printed prototype

The printed part is nylon, made on the powder bed printer. It is only for checking fit and assembly, not strength. Unfortunately if anyone hopped on a skateboard with the wheels attached with the nylon hanger, they would probably get injured.

The motor, pulleys and belt all fitted and turned freely, and the pivot sat properly in the pivot cup. However, the hanger would not go onto the kingpin with the bottom bushing in place. I had considered this risk during the design. In Fusion, I rotated the outcome about the pivot and ran interference checks against the kingpin and bushings. The overlaps were small and sat on the kingpin ring, which was copied from the original hanger, so I expected it to fit once the bushing compressed. In reality it was much tighter than that. I tried angling the hanger and applying pressure to force it over the bushing, but the nylon snapped. I then assembled it without the bottom bushing, which is how it appears in the photos and GIFs.

Looking at the broken hanger, the nylon has darkened wherever it was forced against the bushing and kingpin, probably where the rough sintered surface was rubbed smooth. That shows exactly where the clash was. The cause was that my obstacles covered the bushings and kingpin only in their final, installed position, not the path the hanger sweeps through while it is being fitted. The generated geometry was free to sit right up against the bushing. Adding an obstacle for that swept path, or a clearance offset on the bushing obstacles, would fix this in the next version.

![Broken hanger, with darkened areas where it was forced against the bushing](/assets/images/sls-truck/print-broken.jpg)

![Printed hanger on its own](/assets/images/sls-truck/print-alone.jpg)

![Printed hanger on the longboard deck](/assets/images/sls-truck/print-on-deck.jpg)

### Turning clearance

![Truck turning on the deck, assembled without the bottom bushing](/assets/images/sls-truck/turning.gif)

### Motor, belt and wheels

![Turning the pulley, belt and wheels by hand](/assets/images/sls-truck/motor-belt.gif)

## Discussion

### Powder bed fusion and generative design

Generative design and powder bed fusion suit each other because each one solves the other's main problem. Generative design produces organic, branching shapes with hollow sections and undercuts that would be very difficult or expensive to machine or cast. Powder bed fusion can build almost any of these shapes, because the loose powder supports the part during the build and no tooling is needed. Together they make it possible to merge several parts into one, which saves weight, cuts assembly time and removes joints that can loosen or leak.

A good commercial example is the 21C Spyder hypercar from Czinger. Its 3D printed brake node merges the suspension upright, the brake caliper and the hydraulic fluid passages into one structure, which reduced unsprung mass across the car by a further 2.7 kg ([TCT Magazine](https://www.tctmagazine.com/czinger-debuts-23-3d-printed-21c-spyder-2-75m-hypercar/)). This is very similar to this project. The brake node absorbs the caliper into the upright, and my hanger absorbs the motor mount. Unsprung mass is a big deal in cars, because the lighter the wheels and everything attached to them, the better the suspension can keep the tyres on the road. The same logic applies to an electric skateboard, where the hanger, motor and wheels all move together over bumps.

### Load cases

Generative design only optimises for the loads it is given. If a load is missing or too small, the outcome looks good on screen but fails in use. If loads are too big or arbitrary, the outcome is heavier than it needs to be, which defeats the purpose. To decide on my loads, I started with a 90 kg rider shared between four wheels, with a factor of 2.5 for bumps. I added lateral loads for carving, converted the motor's 8 N·m into belt tension using the pulley radius, and added regenerative braking and a one-wheel impact because those are real situations for an electric board.

Setting up the loads also showed how easy mistakes are. Small errors, like a tilted force direction, two lateral forces pointing opposite ways, or Fusion applying a force to every selected face instead of sharing it, would have changed the design without any warning. Checking every arrow and magnitude of force entered was essential. To improve the process, I would measure real forces using strain gauges or data logging on a ride, model the bushings as springs instead of fixed supports, and run a separate simulation on the final outcome to check it.

### AlSi10Mg vs 17-4 PH

I expected the 17-4 PH outcome to have much thinner members, because steel is about three times as dense as AlSi10Mg but much stronger and stiffer. In fact, the two outcomes came out almost identical, with volumes within 0.1% of each other. That made the steel version about three times heavier (505 g against 173 g), with a safety factor of 7.2, far above the target of 2. The aluminium version reached 2.9 and deflected 0.6 mm, against 0.2 mm for steel.

I think this is because a large share of the volume is fixed preserve geometry, especially the full motor plate, and the generated members were already close to the minimum thickness the solver allows. The steel design couldn't get any thinner, so its extra strength was wasted. Preserving only rings around the motor bolt slots would probably let the two materials diverge more. For a real skateboard, the AlSi10Mg outcome is clearly better as it is lighter, closer to the target safety factor, and similar to the cast aluminium used in real trucks.

### Critique of generative design

Generative design is useful for exploring shapes a person wouldn't think of and for merging parts. It also gives a range of outcomes for different materials at once, so comparing options is quick once the study is set up. However, it is not automatic. Most of my time went into the setup, completing tasks such as making preserve bodies from the original hanger, converting the belt into a solid, fixing broken obstacle links and clearing interferences before the study would run. The outcome is only as good as that setup. The software doesn't know about assembly motions, so I still had to check by hand that the hanger could rotate onto the kingpin. Even then, my check underestimated how tight the fit was, and the printed hanger snapped when I tried to force it on. The software also doesn't consider fatigue, which matters for a part loaded thousands of times on every ride. The shapes usually need cleaning up, and they are often only practical with additive manufacturing, which is expensive per part.

Generative design is most useful for low-volume, high-value parts where weight really matters, such as aircraft brackets, motorsport parts and custom medical implants. For cheap, high-volume parts like most skateboard trucks, casting a conventional design is still more economical.

## Picture gallery

{% include gallery caption="Study setup, outcomes and the printed hanger" %}
