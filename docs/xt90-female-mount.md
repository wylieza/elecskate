# XT90 female panel mount — how to build it

Notes for re-creating the built-in XT90 female socket used in `battery-pack-v2`
(connector compartment). Test-printed and confirmed: the XT90 fits well, the
male mates cleanly. The first stopper design (3 mm post) snapped — use the rib
described below.

Reference implementation: `battery-pack-v2/battery-32-cell.FCStd`, features
`xt90_male_recess*`, `xt90_body*`, `xt90_wire_slots*`, `xt90_stopper_rib*`,
driven by the `dim` spreadsheet.

## Concept

- The female is mounted **horizontal**, lying in an open-topped pocket. The
  part is open on one face (the "open side"); the connector drops in from
  there, wires already soldered. A cap closes the open side later.
- Three cuts, in order along the connector axis (outside → inside):
  1. **Male recess** at the outer face: room for the male housing to slide over
     the female nose, with generous clearance.
  2. **Body pocket**: snug pocket for the female body behind the nose. Its rear
     face is the push-back stop.
  3. **Wire slots**: two slots behind the body for the two leads, separated by
     the **stopper rib**, which takes the insertion force.

```
 outside face                                              inside
   |<-setback->|<------ nose 14.2 ------>|<---- body 17.8+tol ---->|<- wires ->
   |  recess (male clear +2 each side)   |  pocket (body + 0.5)    | slot|rib|slot
```

## Connector dimensions (Amass XT90, measured + online)

| alias | value | what |
|---|---|---|
| `xt90TotalLen` | 32 | female front to back, **including rear wire-protection cap** (21.5 without cap) |
| `xt90NoseLen` | 14.2 | length of the nose the male overlaps when mated |
| `xt90BodyW` × `xt90BodyH` | 20.8 × 10.9 | female body cross-section (behind the nose) |
| nose W × H | 19.5 × 8.3 | part the male slides over (not needed for cuts, useful for checks) |
| `xt90MaleW` × `xt90MaleH` | 20.8 × 10.9 | male housing outer (assumed = female body) |

> If you use the connector **without** the rear cap, set `xt90TotalLen` to ~21.5
> or the connector will have ~10 mm of play before it hits the stopper.

## Fit parameters (these worked)

| alias | value | purpose |
|---|---|---|
| `xt90Tol` | 0.5 | added to body W, H and length → snug but drops in |
| `xt90MaleClear` | 2 | clearance per side around the male housing in the recess |
| `xt90NoseSetback` | 1 | nose tip sits 1 mm inside the outer face (protected) |
| `xt90StopperW` | 4.5 | rib width where it meets the connector body |
| `xt90StopperLen` | 6 | length of the narrow rib section behind the body (wire slot length − 1) |
| `xt90RibWiden` | 3 | rib width multiplier at its far (anchored) end |
| `xt90RibCornerR` | 2 | rounding on the rib's far corners (cables wrap round them) |

Derived:

```
xt90RecessW = xt90MaleW + 2*xt90MaleClear        = 24.8
xt90RecessH = xt90MaleH + 2*xt90MaleClear        = 14.9
xt90PocketW = xt90BodyW + xt90Tol                = 21.3
xt90PocketH = xt90BodyH + xt90Tol                = 11.4
recess length = xt90NoseLen + xt90NoseSetback    = 15.2
pocket length = xt90TotalLen + xt90Tol - xt90NoseLen = 18.3
```

Pick the connector centre (`xt90Y`, `xt90Z`) so there is ≥ 3 mm wall
(`std_thickness`) around the recess. In v2 the recess touches the inside of the
roof: `xt90Z = compH - std_thickness - xt90RecessH/2`.

## Build steps (FreeCAD PartDesign)

All sketches on the plane of the open face; all cuts are Pockets going *into*
the part (in v2: XY plane at z=0, `Reversed=True`). Lengths are measured from
the open face.

1. **Male recess** — rectangle `recess length × xt90RecessW`, flush with the
   outer face, centred on `xt90Y`. Pocket depth `xt90Z + xt90RecessH/2`.
2. **Body pocket** — rectangle `pocket length × xt90PocketW`, starting where the
   recess ends. Pocket depth `xt90Z + xt90PocketH/2`.
   Its rear edge is the **stop face**.
3. **Wire slots** — two rectangles behind the stop face, each
   `(xt90StopperLen + 1) × (xt90PocketW - xt90StopperW)/2`, one each side of the
   centreline, leaving a `xt90StopperW` strip between them. Same depth as the
   body pocket.
4. **Stopper rib** (Pad, full cavity depth) — this is the important bit:
   - `xt90StopperW` wide at the stop face, constant for `xt90StopperLen`.
   - Then tapers out evenly on both sides to `xt90RibWiden × xt90StopperW` and
     runs all the way to a solid wall/channel edge so it is anchored at the end
     as well as to the floor. Define the taper with construction points at the
     virtual corners and `PointOnObject` on the taper lines.
   - Round the far corners (`xt90RibCornerR`) — make sure the initial arc
     centres are *inside* the profile or the sketch solver keeps an inverted
     (bulging) solution.
5. **Cable passages** either side of the rib — keep them mirror images about
   the connector centreline; v2 uses R17 curves with a 3 mm wall (the outer wall
   is the connector blend at R14, concentric with the passage curve).

## Why the rib (lesson from the test print)

The original stopper was a free-standing 3 × 6 mm post hanging off the roof,
~17 mm tall. Printed roof-down, its layer lines run across the load, and the
insertion push snapped it off. Extending it back between the two cables and
widening it gives ~7× the bending stiffness even before it is tied to the far
wall. Any new mount should use the rib, not a post.

## Variant: stop frame (both cables arrive from one side)

If both leads come into the bend chamber from the same side (e.g.
`electronics-mount-v2`), a centre rib can't be anchored behind the connector
without blocking one cable, and a short free rib is the brittle post again.
Use a **stop frame** instead: the `xt90StopperLen` (6 mm) zone behind the body
pocket stays solid, tied into the side walls and roof, with one **wire window**
cut from the open side:

- window width `xt90WireWindowW` = 18.4 (pin pitch ~10.9 + heat-shrunk cups)
- window height `xt90WireWindowTop` = `xt90Z + xt90WireClear` (3.5 = wire
  radius + 0.5)
- the body bears on ~1.2 mm shoulders each side plus ~2 mm across the top
  (≈62 mm² contact, vs ≈50 mm² for the 4.5 mm rib)

Both soldered leads drop in through the window from the open side.

## Checks to run after building

- Dummy female (body box + nose box at `xt90Z`, `xt90Y`) has **zero overlap**
  with the part, and ≈0.5 mm gap to the stop face.
- Dummy male shell (20.8 × 10.9 outer, 19.5 × 8.3 inner, over the nose) has
  zero overlap.
- 6 mm cylinders straight back from the pins (pin pitch ≈ 10.9 mm, i.e.
  ±5.45 from centre) clear the rib — the heat-shrunk solder cups are the tight
  spot right behind the body.
- Wall ≥ 3 mm around the recess and passages.

## Known gaps

- Nothing retains the connector against pull-out or lifting out of the open
  side — plan a tab on the cap that presses on the body.
- Lead gauge assumed 10 AWG (~5.5–6 mm OD); re-check passage widths for thicker
  wire.
