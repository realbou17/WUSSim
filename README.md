# DIY simracing cockpit

Highly adjustable simracing cockpit built from 40-series extrusion **under 400€**. Design, build and later upgrades are **documented** so someone else can copy it, and so the *why* behind each choice is visible.

![Render](CAD/Current/Renders_current/Overview.gif)   

## What it offers

- **Rock-solid**: Aluminum profile 40-series extrusions on this setup are strong enough to support a high torque DD wheelbase, high-end load cell pedals and a heavy bucket. Lifetime materials with maintenance-free.
- **Fully adjustable**: Seat, pedals and wheel can be moved along the slots without drilling new holes. Height, relative distances and (in most cases) angle can be fine-tuned to your driving position.
- **Upgradable**: There's always a solution in aluminum profile extrusions -find a t-nut and a screw and it will fit! New hardware can be added without redesigning the whole chassis.

## Resources

[**BOM**](BOM/BOM.md): *Bill of materials* ready for ordering

**CAD**:
- [STL](CAD/Current/Current.stl) - Mesh preview
- [MayCAD](CAD/Current/Current.scene) - Plan
- `CAD/From-scratch/` - How I would re-draw it now (see doc [03](Docs/03-if-i-started-over.md)).

**Docs**: Discover the *why* behind each decision and guides on [how to make it yours](Docs/02-make-it-yours.md) and [assemble](Docs/04-assembly.md) it.

**Photos**: See how everything looks IRL in `Photos/`

## How to copy it

1. **Read** [purpose](Docs/01-why.md) and limitations, not just the BOM.
2. [**Order**](BOM/BOM.md) extrusion, brackets, screws, nuts and everything required. Although this geometry will cover most cases, do not copy lengths blindly if your hardware needs something different: see [`02-make-it-yours.md`](Docs/02-make-it-yours.md). **Check** everything fits before ordering!
3. **Mount** as described in [Docs/04-assembly.md](Docs/04-assembly.md).

## EVO version (if I started over)

<video id="cockpit" width="800" autoplay loop muted playsinline>
  <source src="CAD/From-scratch/Renders_evo/EVO.mp4" type="video/mp4">
</video>

The **EVO** model (`CAD/From-scratch/`) is how I would design the cockpit today with the same goals and roughly the same budget.

Main differences from the current built version:

- Wheel uprights **650 mm** instead of 550 mm (more height and clearance above the base).
- Redesigned seat module with **300 mm** posts and an extra horizontal profile that allows **pitch angle** adjustment (not possible on the current four-post layout).
- Seat brackets planned top and bottom from the start.
- Same overall footprint and pedal solution.

The current rig (what is built and photographed) remains fully usable. The EVO is the improved reference if you are ordering material from scratch.

## Updates

As I'm aware of its current limitations, the project continues to receive updates and upgrades that will also be documented in [CHANGELOG](CHANGELOG.md), and visible in `Photos/Upgrades`.