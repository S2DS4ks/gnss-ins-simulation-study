# GNSS/INS Simulation Study

[简体中文](README_CN.md)

Course simulation evidence for inertial integration and position/velocity correction with synthetic observations.

**Technical stack** · MATLAB, Simulink, offline estimation

## System architecture

```mermaid
flowchart LR
    A["Synthetic observations"]
    B["Inertial state propagation"]
    C["Observation residual and correction"]
    D["Offline comparison"]
    A --> B --> C --> D
```

## Observation correction

In the course schematic, an inertial estimate is propagated and corrected with an observation residual. The inspected Simulink builder uses fixed gain. A covariance-propagating EKF would require a state model, process covariance and time-varying linearization, which are outside this schematic.

$$
\tilde z=z-H\hat x^{-},\quad \hat x^{+}=\hat x^{-}+K\tilde z
$$

## Existing results and validation boundary

The evidence uses synthetic inputs and illustrative comparisons. Timing and shape assumptions remain unresolved in numerical drafts. Flight-measured accuracy is unverified.

## How to run

The public edition is a technical study. Executing the original workflow requires the original inputs, software and applicable permissions.

## Evidence and provenance

Source: fixed-gain course schematic and offline numerical-study notes.
