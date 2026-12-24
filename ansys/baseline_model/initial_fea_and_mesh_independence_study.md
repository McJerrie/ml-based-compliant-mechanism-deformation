# Initial Finite Element Analysis and Mesh Independence Study

## 1. Introduction

This document presents the initial finite element analysis (FEA) and mesh independence study conducted for the baseline compliant mechanism developed for the research project, *Machine Learning-Based Predictive Modelling of Compliant Mechanism Deformation*.

The purpose of this initial analysis was to establish a reliable finite element simulation model, examine the structural response of the compliant mechanism under an applied load, verify the numerical behaviour of the model and identify an appropriate mesh density for subsequent simulations.

The analysis was performed using ANSYS Mechanical 2024 R1.

The study consisted of the following stages:

1. Development of the baseline finite element model.
2. Definition of material properties and boundary conditions.
3. Execution of the initial static structural simulation.
4. Verification of the numerical results using reaction forces.
5. Investigation of mesh sensitivity using three mesh configurations.
6. Comparison of stress and deformation results.
7. Selection of a suitable mesh for subsequent simulation and machine-learning dataset generation.

## 2. Baseline Geometry

The geometry used for the initial FEA is a symmetric double-notch circular flexure hinge.

The mechanism consists of a narrowed central section formed by opposing circular notches. This geometry provides a compliant region in which deformation and stress concentration can be investigated.

The baseline geometry was developed in ANSYS SpaceClaim 2024 R1 and transferred to ANSYS Mechanical for structural analysis.

The geometry was treated as a single solid body.

### 2.1 Geometric parameters

The baseline geometric dimensions are:

| Parameter | Symbol | Value |
|---|---|---:|
| Overall length | L | 40 mm |
| Overall height | H | 10 mm |
| Minimum thickness | t | 2 mm |
| Notch radius | R | 10 mm |
| Extrusion width | b | 10 mm |
| Shoulder fillet radius | r_f | 0.5 mm |

These dimensions were maintained throughout the initial simulation and mesh independence study.

## 3. Material Properties

Aluminium 6061-T6 was assigned to the compliant mechanism.

The material was modelled as linear elastic and isotropic.

The material properties used in the simulation were:

| Property | Symbol | Value |
|---|---|---:|
| Young's modulus | E | 69,000 MPa |
| Poisson's ratio | ν | 0.33 |
| Density | ρ | 2700 kg/m³ |

The density was not required for the present static structural analysis because gravitational and inertial effects were not included.

The material model was restricted to linear elastic behaviour. Plastic deformation and nonlinear material effects were not considered in this initial study.

## 4. Static Structural Model

A Static Structural analysis was established in ANSYS Mechanical 2024 R1.

### 4.1 Boundary conditions

The following boundary conditions were applied:

**Fixed Support**

The left end face of the flexure hinge was constrained using a Fixed Support.

This prevented translation and rotation at the supported end.

**Applied Force**

A force of 10 N was applied to the right end face in the negative Y direction.

The applied loading and support conditions were maintained consistently throughout all simulations.

### 4.2 Analysis settings

The principal analysis settings were:

| Setting | Configuration |
|---|---|
| Analysis type | Static Structural |
| Solver | ANSYS Mechanical solver |
| Large Deflection | Off |
| Material behaviour | Linear elastic isotropic |
| Applied force | 10 N |
| Force direction | Negative Y |
| Support | Fixed Support |

### 4.3 Requested solution results

The following result quantities were inserted into the Solution branch:

1. Total Deformation.
2. Equivalent (von Mises) Stress.
3. Directional Deformation (Y direction).
4. Force Reaction.

These quantities were used to evaluate the structural response and verify the simulation.

## 5. Initial Simulation

The first simulation was completed using the initial mesh settings, with adaptive sizing enabled.

The initial mesh had the following characteristics:

| Parameter | Value |
|---|---:|
| Global element size | 0.50 mm |
| Local edge sizing | 0.25 mm |
| Local sizing scope | 4 edges |
| Adaptive sizing | Yes |
| Resolution | 6 |
| Element order | Program Controlled |
| Transition | Fast |
| Mesh defeaturing | Yes |
| Sizing behaviour | Soft |
| Bias type | No Bias |

### 5.1 Initial mesh statistics

| Parameter | Result |
|---|---:|
| Number of nodes | 198,081 |
| Number of elements | 45,360 |

### 5.2 Initial simulation results

The initial simulation produced the following results:

| Result quantity | Minimum | Maximum |
|---|---:|---:|
| Total deformation | 0 m | 4.9892 × 10⁻⁵ m |
| Equivalent stress | Not recorded | 3.0583 × 10⁷ Pa |
| Directional deformation (Y) | -4.7567 × 10⁻⁵ m | 1.8195 × 10⁻⁹ m |

The maximum total deformation was:

The maximum total deformation was:

$$
D_{\max}=4.9892\times10^{-5}\ \text{m}
$$

Converting to millimetres:

$$
\boxed{D_{\max}=0.049892\ \text{mm}}
$$

The maximum equivalent stress was:

$$
\sigma_{\mathrm{vM,max}}=3.0583\times10^{7}\ \text{Pa}
$$

Converting to megapascals:

$$
\boxed{\sigma_{\mathrm{vM,max}}=30.583\ \text{MPa}}
$$

The directional deformation in the Y direction was:

$$
\boxed{D_{Y,\min}=-0.047567\ \text{mm}}
$$

The small positive maximum value was approximately zero.

## 6. Initial Numerical Verification

The reaction force at the fixed support was evaluated to verify the equilibrium of the structural model.

The initial simulation produced:

| Reaction component | Value |
|---|---:|
| X direction | 1.9341 × 10⁻⁷ N |
| Y direction | 10 N |
| Z direction | 1.1778 × 10⁻⁸ N |

The reaction force in the Y direction balanced the applied 10 N load.

The reaction components in the X and Z directions were negligible compared with the applied load.

This indicated that the model satisfied the expected global force equilibrium.

## 7. Controlled Mesh Refinement

Following the initial simulation, adaptive sizing was disabled to provide a more controlled comparison between different mesh densities.

A three-level mesh independence study was subsequently conducted.

The global element size and local element sizing around the notch region were varied while maintaining the same geometry, material properties, boundary conditions and principal analysis settings.

### 7.1 Mesh configurations

Three mesh configurations were investigated:

| Configuration | Global element size | Local element size |
|---|---:|---:|
| Coarse | 1.00 mm | 0.50 mm |
| Medium | 0.50 mm | 0.25 mm |
| Fine | 0.25 mm | 0.125 mm |

The local sizing was applied to the same four notch-region edges for all three configurations.

Adaptive sizing remained disabled throughout the controlled mesh study.

### 7.2 Coarse mesh statistics

| Parameter | Value |
|---|---:|
| Number of nodes | 25,200 |
| Number of elements | 5,290 |

### 7.3 Medium mesh statistics

| Parameter | Value |
|---|---:|
| Number of nodes | 169,407 |
| Number of elements | 38,600 |

### 7.4 Fine mesh statistics

| Parameter | Value |
|---|---:|
| Number of nodes | 1,184,123 |
| Number of elements | 282,000 |

## 8. Mesh Independence Results

The maximum total deformation and maximum equivalent (von Mises) stress were extracted from the three controlled mesh configurations.

### 8.1 Comparison of maximum deformation and stress

| Parameter | Coarse | Medium | Fine |
|---|---:|---:|---:|
| Maximum total deformation (mm) | 0.049887 | 0.049894 | 0.049893 |
| Maximum von Mises stress (MPa) | 30.339 | 30.599 | 30.662 |

The results show that the maximum deformation and stress values remained relatively stable as the mesh was refined.

### 8.2 Coarse-to-medium comparison


The percentage difference was calculated using:

$$
\Delta(\%) =
\frac{|Q_{\mathrm{medium}}-Q_{\mathrm{coarse}}|}
{Q_{\mathrm{medium}}}\times 100
$$

**For maximum total deformation:**

$$
\Delta_D =
\frac{|0.049894-0.049887|}
{0.049894}\times 100
$$

$$
\boxed{\Delta_D = 0.0140\%}
$$

**For maximum equivalent stress:**

$$
\Delta_\sigma =
\frac{|30.599-30.339|}
{30.599}\times 100
$$

$$
\boxed{\Delta_\sigma = 0.850\%}
$$

### Medium-to-fine mesh comparison

**For maximum total deformation:**

$$
\Delta_D =
\frac{|0.049893-0.049894|}
{0.049893}\times 100
$$

$$
\boxed{\Delta_D \approx 0.0020\%}
$$

**For maximum equivalent stress:**

$$
\Delta_\sigma =
\frac{|30.662-30.599|}
{30.662}\times 100
$$

$$
\boxed{\Delta_\sigma = 0.2055\%}
$$

### 8.3 Medium-to-fine comparison


### Medium-to-Fine Mesh Comparison

**For maximum total deformation:**

$$
\Delta_D =
\frac{|0.049893-0.049894|}
{0.049893}\times 100
$$

$$
\boxed{\Delta_D \approx 0.0020\%}
$$

**For maximum equivalent stress:**

$$
\Delta_\sigma =
\frac{|30.662-30.599|}
{30.662}\times 100
$$

$$
\boxed{\Delta_\sigma = 0.2055\%}
$$

The medium-to-fine comparison demonstrates that further refinement produced only a very small change in the two principal response quantities.

## 9. Directional Deformation and Reaction Force Verification

The directional deformation and reaction force results were also examined.

### 9.1 Directional deformation

| Mesh | Minimum Y deformation (m) | Maximum Y deformation (m) |
|---|---:|---:|
| Coarse | -4.7563 × 10⁻⁵ | 1.6887 × 10⁻⁹ |
| Medium | -4.7568 × 10⁻⁵ | 1.82 × 10⁻⁹ |
| Fine | -4.7568 × 10⁻⁵ | 1.8125 × 10⁻⁹ |

The minimum directional deformation values were very close across the three mesh configurations.

### 9.2 Reaction forces

The reaction forces obtained from the controlled mesh simulations were:

| Reaction component | Coarse (N) | Medium (N) | Fine (N) |
|---|---:|---:|---:|
| X | 6.9103 × 10⁻⁸ | -3.9343 × 10⁻⁷ | 1.3256 × 10⁻⁷ |
| Y | 10 | 10 | 10 |
| Z | 1.2092 × 10⁻⁸ | -6.3855 × 10⁻⁹ | 1.1473 × 10⁻⁸ |

The reaction force in the Y direction remained equal to the applied load for all three mesh configurations.

The X and Z components were negligible, confirming consistency in the global equilibrium of the model.

## 10. Stress Contour Comparison

The Equivalent (von Mises) Stress contours were compared for the medium and fine mesh configurations.

The contour plots showed:

- Stress concentration in the central flexure region.
- Similar overall stress distribution through the narrowed section.
- Comparable transitions between the central flexure region and the outer sections.

The visual comparison supported the numerical results, indicating that both meshes captured a similar overall stress-concentration pattern.

The maximum stress values were 30.599 MPa for the medium mesh and 30.662 MPa for the fine mesh.

The difference between the two values was approximately 0.206%.

The contour comparison was qualitative. It did not establish convergence of every local stress value or independently verify element quality.

## 11. Discussion

The initial simulation established the baseline structural response of the double-notch flexure hinge under a 10 N applied load.

The preliminary adaptive-sizing simulation produced a maximum deformation of 0.049892 mm and a maximum equivalent stress of 30.583 MPa.

A subsequent controlled mesh refinement study was conducted to investigate the sensitivity of the results to mesh density.

The coarse-to-medium comparison produced differences of approximately 0.0140% in maximum deformation and 0.850% in maximum equivalent stress.

Further refinement from medium to fine produced differences of approximately 0.0020% and 0.2055%, respectively.

These values are considerably smaller than the preliminary 5% acceptance criterion adopted for this study.

The results suggest that the maximum deformation and maximum equivalent stress are relatively insensitive to further refinement beyond the medium mesh configuration.

However, the fine mesh required substantially more computational resources. It contained 1,184,123 nodes compared with 169,407 nodes for the medium mesh.

The medium mesh therefore provides a practical balance between computational efficiency and numerical stability for the intended subsequent simulations.

## 12. Selection of the Baseline Mesh

Based on the numerical comparisons, the medium mesh was selected as the preferred configuration for subsequent simulations.

The selected mesh parameters are:

| Parameter | Selected value |
|---|---:|
| Global element size | 0.50 mm |
| Local element size | 0.25 mm |
| Number of nodes | 169,407 |
| Number of elements | 38,600 |
| Adaptive sizing | Disabled |

The medium mesh will serve as the default mesh configuration for the subsequent simulation and machine-learning dataset generation stages.

The fine mesh results will be retained as evidence supporting the mesh selection.

The selection is based on convergence of the reported maximum deformation and maximum equivalent stress. Further element-quality assessment and local stress-field verification should be completed as part of the broader model validation.

## 13. Conclusion

The initial finite element analysis and three-level mesh independence study were successfully completed for the baseline double-notch flexure hinge using ANSYS Mechanical 2024 R1.

The initial simulation established the structural response under a 10 N applied load and provided a basis for subsequent mesh refinement.

The controlled mesh study demonstrated that refinement from the medium to fine mesh resulted in only approximately 0.0020% change in maximum total deformation and 0.2055% change in maximum equivalent stress.

These differences are substantially below the preliminary 5% acceptance criterion adopted for the study.

Consequently, the medium mesh was selected for subsequent simulations because it provides sufficiently stable values for the principal response quantities at a substantially lower computational cost than the fine mesh.

This model will serve as the initial finite element baseline for the development of the machine-learning predictive model of compliant mechanism deformation.

**Study status:** Initial static structural simulation completed. Three-level mesh comparison completed. Medium mesh selected for subsequent simulations. Final element-quality and local stress-field verification remain outstanding.
