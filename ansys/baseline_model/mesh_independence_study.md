
# Mesh Independence Study

## 1. Objective

To investigate the influence of mesh density on the
predicted deformation and equivalent stress of the
notch-type flexure hinge.

## 2. Simulation Conditions

- Software: ANSYS Mechanical 2024 R1
- Analysis: Static Structural
- Material: Aluminium 6061-T6
- Applied force: 10 N downward
- Fixed support: Left end face
- Adaptive sizing: Disabled

## 3. Mesh Configurations

| Configuration | Global Size (mm) | Local Size (mm) |
|---|---:|---:|
| Coarse | 1.00 | 0.50 |
| Medium | 0.50 | 0.25 |
| Fine | 0.25 | 0.125 |

## 4. Mesh Statistics

| Configuration | Nodes | Elements |
|---|---:|---:|
| Coarse | 25200 | 5290 |
| Medium | 169407 | 38600 |
| Fine | 1184123 | 282000 |

## 5. Simulation Results

| Configuration | Deformation (mm) | Stress (MPa) |
|---|---:|---:|
| Coarse | 0.049887 | 30.339 |
| Medium | 0.049894 | 30.599 |
| Fine | 0.049893 | 30.662 |

## 6. Convergence Assessment

### 6.1 Deformation

| Comparison | Percentage Difference |
|---|---:|
| Coarse to Medium | 0.0140% |
| Medium to Fine | 0.0020% |

### 6.2 Equivalent Stress

| Comparison | Percentage Difference |
|---|---:|
| Coarse to Medium | 0.850% |
| Medium to Fine | 0.2055% |

The maximum deformation and maximum equivalent
stress show stabilising trends with mesh refinement.

Both successive differences are below the preliminary
5% convergence criterion.

## 7. Engineering Interpretation

The medium and fine meshes produce very similar
maximum deformation and equivalent stress values.

The fine mesh contains substantially more nodes
and elements, increasing computational demand.

The medium mesh is therefore a provisional candidate
for subsequent parametric simulations.

Final mesh acceptance requires verification of
element quality and stress concentration behaviour
around the notch region.

## 8. Conclusion

The initial three-level mesh study indicates that
the predicted global deformation and maximum
equivalent stress are relatively insensitive to
further mesh refinement over the investigated range.

The medium mesh is provisionally selected for
subsequent investigations, subject to local
stress-field and mesh-quality verification.

## 9. Study Status

Three mesh configurations completed.

Global response convergence assessed.

Local stress-field verification pending.
