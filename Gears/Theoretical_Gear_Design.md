# Mini-Skidster — Theoretical Spur Gear Dimensions
**Document status:** Revision 0 — theoretical reference  
**Reference pair:** two identical external spur gears, module 1, 25 teeth each

> **Purpose:** Establish the ideal geometric dimensions before comparing the SolidWorks model, printed parts and assembled gearbox. No printer compensation, fit allowance or backlash adjustment is included in this reference.

## 1. Practical reference configuration

| Design input | Symbol | Gear 1 | Gear 2 |
|---|---:|---:|---:|
| Number of teeth | Z | 25 | 25 |
| Module | m | 1 mm | 1 mm |
| Pressure angle | α | 20° | 20° |
| Profile shift coefficient | x | 0 | 0 |
| Tooth system | — | Standard full-depth involute | Standard full-depth involute |

### 1.1 Calculated individual gear dimensions

| Dimension | Symbol | Gear 1 | Gear 2 |
|---|---:|---:|---:|
| Outside diameter | Da | **27.00 mm** | **27.00 mm** |
| Number of teeth | Z | 25 | 25 |
| Module | m | 1.00 mm | 1.00 mm |
| Pitch diameter | d | **25.00 mm** | **25.00 mm** |
| Root diameter | df | **22.50 mm** | **22.50 mm** |

### 1.2 Calculated pair / assembly dimensions

| Dimension | Symbol | Calculated value |
|---|---:|---:|
| Centre distance | a | **25.00 mm** |
| Maximum overall length, along the line of centres | L | **52.00 mm** |
| Maximum overall width, perpendicular to the line of centres | W | **27.00 mm** |
| Furthest radial reach from either shaft centre to the far outside edge of the other gear | Rmax | **38.50 mm** |

![Dimensioned schematic of two identical spur gears](gear_pair_schematic.svg)

*Figure 1. Reference circles and the two-gear outside envelope. The drawing is explanatory, not a tooth-profile or manufacturing drawing.*

## 2. Basic terminology

- **Number of teeth (Z):** count of teeth on one gear; it is an integer.
- **Module (m):** metric tooth-size parameter, in millimetres. Two standard gears must have the same module to mesh correctly.
- **Pitch diameter (d):** theoretical reference diameter used to define gear size and the rolling relationship.
- **Outside diameter (Da):** diameter over the tooth tips.
- **Root diameter (df):** diameter at the bottoms of the tooth spaces.
- **Centre distance (a):** distance between the two gear shaft axes.

## 3. Individual gear formulas

The following formulas apply to standard, unshifted, full-depth external involute spur gears with addendum = 1m and dedendum = 1.25m.

### 3.1 Pitch diameter

`d = m × Z`

For the reference gear: `d = 1 × 25 = 25 mm`.

### 3.2 Module

`m = d / Z`

### 3.3 Number of teeth

`Z = d / m`

In a design, choose an integer value for Z.

### 3.4 Outside diameter

`Da = d + 2m = m × (Z + 2)`

For the reference gear: `Da = 25 + 2 × 1 = 27 mm`.

### 3.5 Root diameter

Standard dedendum is `hf = 1.25m`. Therefore:

`df = d − 2hf = m × (Z − 2.5)`

For the reference gear: `df = 25 − 2 × 1.25 = 22.5 mm`.

## 4. Two external gears working together

For two standard external spur gears with the same module and zero profile shift, the theoretical reference centre distance is half the sum of their pitch diameters:

`a = (d1 + d2) / 2`

Since `d1 = m × Z1` and `d2 = m × Z2`:

`a = m × (Z1 + Z2) / 2`

For identical gears, where `Z1 = Z2 = Z`:

`a = m × Z`

Reference pair: `a = 1 × 25 = 25 mm`.

![Gear pair geometry](gear_pair_schematic.svg)

**Important:** The centre distance above is the theoretical standard reference value. Backlash, profile shift, tooth-thickness allowance and manufacturing clearances can affect the selected working centre distance in a real design. Those effects are intentionally excluded from Revision 0.

## 5. Overall outside envelope of the pair

For two equal gears whose shaft centres lie on the same straight horizontal line:

- Overall length along the line of centres: `L = a + Da`
- Overall width perpendicular to the line of centres: `W = Da`
- Furthest radial reach measured from either shaft centre to the far outside edge of the other gear: `Rmax = a + Da/2`

For the reference pair:

- `L = 25 + 27 = 52 mm`
- `W = 27 mm`
- `Rmax = 25 + 27/2 = 38.5 mm`

The two outside circles overlap in their 2D projection. Therefore, the overall length is **a + Da**, not 2Da.

## 6. Assumptions and limits

This reference uses:
- External spur gears.
- Involute tooth form.
- 20° pressure angle.
- Standard full-depth proportions: addendum = 1m; dedendum = 1.25m.
- Zero profile shift.
- Equal module and equal tooth count for the example.
- Ideal theoretical geometry only.

The root-diameter formula is the standard basic proportion used here; the detailed generated root fillet and actual tooth-root shape depend on the cutter / generating method. A complete gear design also requires tooth thickness, base circle, root fillet, face width, material and strength checks. These are outside the scope of this first dimensional reference.

## 7. Measurement investigation — next revisions

The theoretical values in this document will be the baseline for the following stages:

1. **SolidWorks:** record the dimensions of the CAD gears and compare them with this reference.
2. **Printed gears:** measure the physical parts and calculate deviations from CAD.
3. **Assembled gearbox:** measure shaft centre distance, shaft play, gear alignment and backlash.
4. **Improvement:** identify whether the largest contribution comes from geometry, CAD modelling, printing or assembly.

Do not alter the theoretical baseline to hide a manufacturing deviation. Record measured values and deviations separately so the source of the error remains traceable.
