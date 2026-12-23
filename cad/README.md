# CAD models

3D-printed parts for the enclosure, designed in SolidWorks and printed in PLA on a Prusa MK4.

## Layout

```
solidworks/   SolidWorks part files (.SLDPRT) and the assembly
stl/          Print-ready STL exports, oriented for the bed
```

## Parts

| Part | File | Size (mm) | Print notes |
|---|---|---|---|
| Enclosure | `enclosure` | 80 x 80 x 60, 1.2 mm walls, 1.6 mm floor | Open side up, 2 walls, 15% infill |
| Lid | `lid` | 80 x 80 x 2 plate with a 3 mm locating lip | Plate down, lip up |
| Fan shroud | `shroud` | 60 x 60 x 3 plate, 40 mm opening, 20 mm motor pocket | Plate down, pocket up, 3 walls |
| Fan blade | `fan` | 36 mm diameter, 4 blades at 30 degrees, 12 mm hub | Hub down, 0.15 mm layers, 3 walls |

## Key dimensions

- Fan opening in the enclosure wall: 40 mm, centred 30 mm above the floor
- Shroud mounting holes: four, on a 48 mm circle. 2.8 mm in the enclosure (M3 self-tapping), 3.2 mm clearance in the shroud
- Motor pocket: 17.8 x 24.2 x 20 mm deep, closed end at the plate with a 7 mm hole for the shaft
- Fan hub bore: 6.0 mm, press fit over the motor's 6 mm pinion
- Exhaust: seven 3 x 30 mm slots at 6 mm pitch on the wall opposite the fan
- Heater pads: two 6 x 10 x 5 mm pads, 36 mm apart, 15 mm in from the fan wall
- Sensor post: 6 x 6 x 25 mm at the box centre, with a 5 x 5 x 4 mm pocket for the TMP36
- Wire holes: two 2.5 mm holes, 8 mm up the back wall

## Fit notes from printing

Printed holes and pockets come out 0.2 to 0.4 mm under the modelled size. The first shroud pocket (17.4 x 22.7) and fan bore (5.6) were both too tight; the sizes above are the corrected ones. Add about 0.3 mm to any hole or pocket that something has to fit into.

The shroud's motor pocket must be open on the side away from the box, with the closed end (and the shaft hole) at the plate. The motor goes in from outside, shaft first, and the blade sits inside the box.

## Assembly

1. Press the fan blade onto the motor pinion.
2. Slide the motor into the shroud pocket, shaft first, until its face meets the plate.
3. Screw the shroud to the fan wall with four M3 screws, blade inside the box.
4. Rest the heater resistor across the two floor pads near the fan wall.
5. Seat the TMP36 in the pocket on the centre post, legs up, and run three jumper wires out the back wall.
6. Run the heater leads out the other back-wall hole.
7. Fit the lid.
