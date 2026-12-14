
# Initial Static Structural Simulation Results

## 1. Simulation Environment
- Software: ANSYS Mechanical 2024 R1
- Analysis: Static Structural
- Geometry: Baseline notch-type flexure hinge
- Material: Aluminium 6061-T6
- Loading: 10 N downward force

## 2. Boundary Conditions
- Left end: Fixed Support
- Right end: Applied Force
- Force direction: Negative Y-axis
- Force magnitude: 10 N

## 3. Initial Simulation Results

| Result | Value | Unit |
|---|---:|---|
| Maximum total deformation | 0.049892 | mm |
| Average total deformation | 0.013363 | mm |
| Minimum total deformation | 0 | mm |
| Maximum von Mises stress | 30.583 | MPa |

## 4. Preliminary Observations

1. Maximum deformation occurs towards the loaded end.
2. The central flexure region exhibits higher stress.
3. The deformation magnitude is relatively small.
4. The initial stress is below the provisional
   Aluminium 6061-T6 yield strength.

## 5. Numerical Verification

### 5.1 Directional Deformation

The directional deformation was evaluated along
the global Y-axis.

| Parameter | Value |
|---|---:|
| Minimum Y deformation | -0.047567 mm |
| Maximum Y deformation | 0.0000018195 mm |

The negative minimum displacement confirms that
the mechanism deforms in the direction of the
applied downward force.

### 5.2 Reaction Force Verification

The reaction force was evaluated at the fixed support.

| Direction | Reaction Force |
|---|---:|
| X | 1.9341e-7 N |
| Y | 10 N |
| Z | 1.1778e-8 N |

The applied vertical force is -10 N.

The vertical reaction force is +10 N.

Therefore, the vertical force equilibrium condition
is satisfied:

Sum(Fy) = 10 - 10 = 0 N.

The lateral reaction components are negligible.

### 5.3 Verification Status

- Directional deformation: Verified.
- Vertical force equilibrium: Verified.
- Lateral reaction components: Negligible.
- Initial structural solution: Successfully completed.

Initial simulation completed.
Initial numerical verification completed.
Mesh independence study pending.
