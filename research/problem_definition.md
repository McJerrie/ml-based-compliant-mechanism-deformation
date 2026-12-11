# Research Problem Definition

## Research Title

**Machine Learning-Based Predictive Modelling of Compliant Mechanism Deformation**

## 1. Research Background

Compliant mechanisms achieve movement through elastic deformation rather than conventional mechanical joints. Their deformation behaviour depends on geometric parameters, material properties and applied loading conditions.

Finite Element Analysis (FEA) provides a numerical approach for evaluating the structural behaviour of compliant mechanisms. However, repeated simulations across numerous design configurations can be computationally expensive.

This research investigates the use of machine learning to predict compliant mechanism deformation using simulation-generated data.

## 2. Research Problem

The structural response of compliant mechanisms is strongly influenced by their geometric configuration and operating conditions. Evaluating multiple design configurations through repeated finite element simulations can require considerable computational effort.

There is therefore a need to investigate computationally efficient predictive approaches capable of estimating deformation and stress responses from design parameters.

This research proposes developing machine learning models trained on FEA-generated datasets to predict the structural response of a notch-type compliant mechanism.

## 3. Research Aim

To develop and evaluate machine learning models for predicting the deformation behaviour and stress response of a notch-type compliant mechanism.

## 4. Research Objectives

1. Develop a parametric notch-type flexure hinge geometry.
2. Perform structural simulations using ANSYS 2024 R1.
3. Investigate the influence of geometric and loading parameters on structural response.
4. Generate an FEA-based numerical dataset.
5. Develop machine learning regression models for predicting deformation and stress.
6. Evaluate predictive performance against independent FEA simulations.
7. Identify the most influential design parameters affecting structural response.

## 5. Research Questions

1. How do geometric parameters influence the deformation behaviour of a notch-type flexure hinge?
2. How accurately can machine learning models predict flexure hinge deformation using FEA-generated data?
3. Which machine learning algorithm provides the most reliable predictive performance?
4. Which geometric and loading parameters have the greatest influence on deformation and stress?
5. Can machine learning provide a computationally efficient alternative to repeated FEA simulations within the investigated design space?

## 6. Proposed Input Variables

The initial model will investigate the following independent variables:

| Parameter | Symbol | Description |
|---|---|---|
| Flexure length | L | Overall flexure length |
| Minimum thickness | t | Minimum thickness at the hinge |
| Notch radius | R | Radius of the notch |
| Flexure width | b | Out-of-plane width |
| Young's modulus | E | Material elastic modulus |
| Applied force | F | External applied load |

Material properties will initially be held constant to establish a controlled baseline investigation. Their inclusion as additional predictive variables may be considered in a subsequent study.

## 7. Proposed Prediction Outputs

The initial machine learning models will predict:

1. Maximum total deformation (mm).
2. Maximum von Mises stress (MPa).

Additional outputs, such as rotational stiffness and deformation profiles, may be considered as the research develops.

## 8. Simulation Environment

- ANSYS Workbench 2024 R1
- ANSYS Mechanical 2024 R1
- ANSYS SpaceClaim, subject to availability in the installation.

The initial investigation will employ static structural analysis.

## 9. Machine Learning Environment

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

The initial regression algorithms will include:

1. Linear Regression
2. Random Forest Regression
3. Artificial Neural Network

## 10. Initial Modelling Assumptions

The initial numerical investigation will adopt the following assumptions:

1. The material is homogeneous and isotropic.
2. The material exhibits linear elastic behaviour.
3. The flexure is initially undeformed.
4. Loading is quasi-static.
5. The mechanism is analysed under prescribed boundary conditions.
6. Material failure and plastic deformation are excluded from the initial study.
7. Geometric nonlinearity will initially be excluded, subject to verification that the small-deformation assumption is appropriate.

These assumptions will be reviewed against the geometry, loading conditions and simulation results.

## 11. Research Methodology

The proposed methodology follows these stages:

1. Parametric geometry development.
2. Finite Element Analysis using ANSYS 2024 R1.
3. Mesh independence and numerical model verification.
4. Design of Experiments and dataset generation.
5. Dataset preprocessing and exploratory analysis.
6. Machine learning model development and training.
7. Predictive model validation and performance comparison.
8. Engineering interpretation and sensitivity analysis.
9. Research paper preparation and GitHub documentation.

## 12. Expected Research Contributions

The anticipated contributions include:

- A parametric FEA model of a notch-type compliant mechanism.
- A simulation-generated dataset linking design parameters to structural responses.
- Comparative evaluation of machine learning regression algorithms.
- Validated predictive models for deformation and stress estimation.
- Identification of influential geometric and loading parameters.
- An organised and reproducible research workflow.

## 13. Research Software and Version Control

All simulation procedures, datasets, Python scripts, analysis results and research documentation will be organised in a GitHub repository.

**Repository:** `ml-based-compliant-mechanism-deformation`

**Primary simulation software:** ANSYS 2024 R1

**Research documentation:** Markdown (`.md`)

---

*Document status: Initial research formulation.*

*Note: The geometry, material properties, parameter ranges, loading conditions and final modelling assumptions will be refined during subsequent research phases.*
