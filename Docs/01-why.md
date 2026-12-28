# Why I designed my own cockpit

## Starting point

The first cockpit was an Oplite GT3 Superfast: steel tubes, sliding seat, adjustable pedal plate and wheel angle... It fit the room, assembled quickly, and was enough for a non-direct drive wheel and no load cell pedals (G29).

![Old cockpit overview](../Photos/Old-cockpit/Overview.jpg)

What the old cockpit was not:

- Not **stiff**. Once the wheelbase becomes direct drive.
- Not **scalable**. A firmer bucket seat, a load-cell pedal set, a shifter, a button box...
- Not fully **compatible**. Holes sit where the brand placed them. A new pedal set either matches that pattern, gets a new plate, or gets extra holes drilled, which is not optimal.

The Oplite wheelbase plate hole pattern: ![wheelbase plate hole pattern](../Photos/Old-cockpit/Mounting%20pattern.jpg)

It matches products from some brands, but not every piece of hardware.

## Why DIY instead of another commercial kit

Three reasons, in this order:

1. **Learning process:** drawing it, listing requirements, planning, ordering every part needed, assembling it and fixing what failed (the underside seat brackets, the pedal plates, the fans that did not fit) taught me more than a kit would have.
2. **My geometry, not limited by a brand:** a commercial chassis comes with its own hole patterns, accessories and its own ecosystem. With slot + T-nut, any wheelbase, pedal set or seat can be mounted, there is always a solution.
3. **Stiffness per euro:** a commercial chassis in the same class (strong DD + load-cell pedals + a serious bucket) was out of budget.

## What the new design had to solve

Change platform so the incoming hardware would not eat the structure:

- Asetek La Prima **12Nm** base (high torque; the wheel deck cannot nod).
- A Simgrade VX Pro **200kg load-cell** pedal set that no longer fit the old cockpit tray cleanly and caused the entire structure to flex.
- Later, a **robust** NLR ES1 **Haptic** on side bracket mounts - more mass and, being a single rigid piece, the seat no longer absorbs part of the braking force, so the frame has to carry it.

If the chassis could not take that without flex or new drillings, swapping platforms was pointless.

Then, it had to be as adaptable as possible:
- [x] Adjustable height seat, wheel and pedals
- [x] Angle seat*, wheel and pedals
- [x] Adjustable seat-wheel and seat-pedals relative distance

*Not available at the moment, see [project from scratch](03-if-i-started-over.md)

## What was out of scope

- Not a Sim-Lab or similar cockpit clone.
- Not motion.
- Not an integrated single/triple screen (a cockpit intended for VR).