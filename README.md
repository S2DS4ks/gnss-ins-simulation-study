# GNSS/INS Simulation Study

[简体中文](README_CN.md)

**Technical stack** · MATLAB, Simulink, offline estimation

## Project Overview

Course simulation evidence for inertial integration and position/velocity correction with synthetic observations.

## System Architecture

```mermaid
flowchart LR
    A["Synthetic observations"]
    B["Inertial state propagation"]
    C["Observation residual and correction"]
    D["Offline comparison"]
    A --> B --> C --> D
```


## Mathematical Modeling

$$
\hat{x}^{+}=\hat{x}^{-}+K(z-H\hat{x}^{-})
$$

## Algorithms and Implementation

The reviewed material distinguishes an offline numerical fusion attempt, a fixed-gain Simulink schematic and a script that draws illustrative error histories.

## Experimental or Simulation Results

Illustrative fitted curves and generated samples provide no field measurements or verified EKF performance. The reviewed numerical variants have unresolved input shapes or timing assumptions.



## Repository Structure

This public edition includes bilingual technical notes and a system diagram. The setup section describes the historical engineering environment and entry points.

## Installation and Usage

MATLAB/Simulink. The fixed-gain schematic is a teaching artifact. This entry provides a methods summary and locally reviewed schematic only.

## References and Attribution

build_GNSS_INS_EKF_FULL.m defines a fixed-gain educational schematic.

Confirm course provenance and rights. The display entry is limited to general offline fusion concepts and observed evidence boundaries.

Redistribution of source artifacts is subject to their respective owners' permission.
