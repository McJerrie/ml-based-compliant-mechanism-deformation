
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


## 6. Controlled Medium Mesh Results

### 6.1 Mesh Configuration

- Global element size: 0.50 mm
- Local element size: 0.25 mm
- Adaptive sizing: Disabled
- Local sizing scope: Four notch-region edges

### 6.2 Mesh Statistics

| Parameter | Value |
|---|---:|
| Number of nodes | 169407 |
| Number of elements | 38600 |

### 6.3 Structural Results

| Result | Minimum | Maximum |
|---|---:|---:|
| Total deformation (mm) | 0 | 0.049894 |
| Equivalent stress (MPa) | 0.0025128 | 30.599 |
| Y-direction deformation (mm) | -0.047568 | 0.00000182 |

### 6.4 Reaction Force

| Direction | Reaction Force (N) |
|---|---:|
| X | -3.9343e-7 |
| Y | 10 |
| Z | -6.3855e-9 |
| Total | 10 |

### 6.5 Preliminary Assessment

The vertical reaction force balances the applied
10 N downward load.

Disabling adaptive sizing produced only small
differences in maximum deformation and stress
compared with the original simulation.

The controlled medium mesh is established as the
reference configuration for the mesh independence study.


## 7. Coarse Mesh Simulation Results

### 7.1 Mesh Configuration

- Global element size: 1.00 mm
- Local element size: 0.50 mm
- Adaptive sizing: Disabled
- Local sizing scope: Four notch-region edges

### 7.2 Mesh Statistics

| Parameter | Value |
|---|---:|
| Number of nodes | 25200 |
| Number of elements | 5290 |

### 7.3 Structural Results

| Result | Minimum | Maximum |
|---|---:|---:|
| Total deformation (mm) | 0 | 0.049887 |
| Equivalent stress (MPa) | 0.0082641 | 30.339 |
| Y-direction deformation (mm) | -0.047563 | 0.0000016887 |

### 7.4 Reaction Force

| Direction | Reaction Force (N) |
|---|---:|
| X | 6.9103e-8 |
| Y | 10 |
| Z | 1.2092e-8 |
| Total | 10 |

### 7.5 Preliminary Comparison

The coarse mesh was compared with the controlled
medium mesh.

| Parameter | Percentage Difference |
|---|---:|
| Maximum deformation | 0.0140% |
| Maximum von Mises stress | 0.850% |

Both differences are below the preliminary
5% convergence target.

Further investigation using a fine mesh is required.

### 7.6 Status

Coarse mesh simulation completed.
Medium mesh simulation completed.
Fine mesh simulation pending.


