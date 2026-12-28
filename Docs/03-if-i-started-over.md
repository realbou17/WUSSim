# If I started over

This compares [**what was built**](../CAD/Current/Current.stl) with [**how I would draw it now**](../CAD/From-scratch/EVO.stl).

> Note: This document may be modified as I find solutions to current limitations.

## Limits of what is built

1. **Seat:**
   With four 4040 x 200mm posts and two 4040 x 600mm rails, there are two main limitations: The seat is already at maximum height and there is no practical way to change its angle. The side plates of the NLR ES1 do not allow it with this layout.

2. **Wheel-deck:**
   The wheelbase sits forward of two 4080 x 550mm uprights on a 4080 x 600mm bar. It works, but there is no clearance above the base and no room to raise the wheel further.

3. **Pedal-deck flex:**
   Even though I fix it with the three steel plates, it flexed.

4. **No born-in shifter / handbrake mount:**
   A 4040 arm on the right can be added, depending on how it mounts, but currently there's no possibility in the actual rig.

5. **No room for fans:**
   ~650mm uprights would have left a bay for the 200mm fan bars; 550mm does not. The black mounting plates work, so it's not a priority as it's solved and it's not a concern for everyone.

## What changes in the From-scratch (EVO) model

| Area | Current (built) | From-scratch (EVO) |
|---|---|---|
| Seat | 4040 x 200mm posts; underside brackets added later | 4040 x **300mm** posts + extra horizontal 4040 x 400mm profile. Brackets top **and** bottom from the start. Allows pitch angle. |
| Wheel uprights | 4080 x 550mm | **650mm** |
| Pedals | 4040 box + 4080 heel + 3 shop plates | Same solution for now (no better alternative found yet) |
| (Optional) Fan / QR bars | 2 x 200mm (1 used as QR hang) | Same 200mm bars kept for QR wall-mount hang |

## New seat system (pitch adjustment)

The current seat is locked in height and angle because the four posts and two rails form a fixed rectangle, and the new seat side plates have stacked holes that do not allow tilt.

In the EVO version the seat module is redesigned so the rails can be pitched:

- Longer vertical posts (4040 x 300mm) give more height range.
- An extra horizontal 4040 x 400mm profile acts as a pivot / sliding support.
- Brackets are placed both above and below the seat rails from the beginning.
- The front (or rear) of the seat rails can be raised or lowered independently while the opposite side stays fixed, creating a controlled pitch angle.

This is visible in the renders: one shows the seat rails level (neutral), the other shows them tilted (pitch). Because the adjustment happens in the extrusion structure itself, it no longer depends on the specific hole pattern of the seat.

| **Neutral Seat** | **Pitched Seat** |
|:---:|:---:|
| <img src="../CAD/From-scratch/Renders_evo/Neutral.png" alt="Seat neutral" width="600" height="270"/> | <img src="../CAD/From-scratch/Renders_evo/Pitch.png" alt="Seat pitched" width="600" height="270"/> |

### Other notes

- Wheel uprights at 650mm restore clearance above the base (fans or accessories can sit there if desired).
- The pedal solution stays the same for now. The three plates work; a single custom plate could be drawn later.
- (The 200mm bars remain useful as QR hang points even if fans stay on plates).

If you have not ordered material yet, the EVO model is the one to copy. If you already have the current bars, you can still add the underside seat brackets and the pedal plates; you just won’t get the pitch adjustment or the extra height without new profiles.