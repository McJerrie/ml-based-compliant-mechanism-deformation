
# Notch-Type Flexure Hinge Geometry Definition

## 1. Geometry Configuration

The research uses a symmetric double-notch circular
flexure hinge.

The mechanism consists of two opposing circular
notches introduced into a rectangular beam.

## 2. Baseline Dimensions

| Parameter | Symbol | Value |
|---|---|---:|
| Overall length | L_total | 40 mm |
| Maximum height | H | 10 mm |
| Minimum thickness | t | 2 mm |
| Notch radius | R | 10 mm |
| Width | b | 10 mm |
| Notch depth | d | 4 mm |
| Half-notch length | a | 8 mm |
| Notch length | L_notch | 16 mm |
| End section length | L_end | 12 mm |
| Shoulder fillet radius | r_f | 0.5 mm |

## 3. Coordinate System

The origin is located at the centre of the beam.

- X-axis: longitudinal direction.
- Y-axis: vertical direction.
- Z-axis: extrusion direction.

The beam extends from x = -20 mm to x = 20 mm.

## 4. Circular Notch Definition

Upper circle centre:

C_upper = (0, 11) mm

Lower circle centre:

C_lower = (0, -11) mm

Both circles have a radius of 10 mm.

The upper notch boundary is:

y_upper(x) = 11 - sqrt(100 - x^2)

The lower notch boundary is:

y_lower(x) = -11 + sqrt(100 - x^2)

The theoretical circular arcs extend between:

x = -8 mm and x = 8 mm.

## 5. Geometric Relationships

Notch depth:

d = (H - t)/2

Half-notch length:

a = sqrt(2Rd - d^2)

Notch length:

L_notch = 2a

End section length:

L_end = (L_total - L_notch)/2

## 6. CAD Software

ANSYS SpaceClaim 2024 R1.

## 7. Baseline Geometry File

flexure_hinge_baseline.scdoc

## 8. Geometric Verification

The following must be checked before structural analysis:

- Overall dimensions.
- Minimum hinge thickness.
- Notch radius.
- Geometric symmetry.
- Extrusion width.
- Shoulder transition fillets.
- Solid-body integrity.

## 9. Design Status

Baseline geometry proposed.
FEA verification pending.
