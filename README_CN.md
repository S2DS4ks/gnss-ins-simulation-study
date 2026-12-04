# GNSS/INS 组合导航仿真笔记

[English](README.md)

基于合成观测的惯导积分与位置、速度校正课程仿真记录。

**技术栈** · MATLAB, Simulink, offline estimation

## 系统架构

```mermaid
flowchart LR
    A["Synthetic observations"]
    B["Inertial state propagation"]
    C["Observation residual and correction"]
    D["Offline comparison"]
    A --> B --> C --> D
```

## 观测修正

课程示意中，惯性状态通过传播得到先验，再利用观测残差修正。所查 Simulink 建模脚本使用固定增益。具备协方差传播的 EKF 还需要状态模型、过程协方差及随时间的线性化。

$$
\tilde z=z-H\hat x^{-},\quad \hat x^{+}=\hat x^{-}+K\tilde z
$$

## 历史结果与验证边界

证据为合成输入和说明性曲线，数值草稿的时间步及维度假设待核实。没有可核实的实飞精度。

## 运行方式

本页提供公开技术说明。实际运行依赖相应项目的完整输入、软件环境及授权。

## 证据与来源

来源：固定增益课程示意与离线数值研究笔记。
