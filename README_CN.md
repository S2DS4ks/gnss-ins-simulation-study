# GNSS/INS 组合导航仿真笔记

[English](README.md)

**技术栈** · MATLAB, Simulink, offline estimation

## 项目简介

基于合成观测的惯导积分与位置、速度校正课程仿真记录。

## 系统架构

```mermaid
flowchart LR
    A["Synthetic observations"]
    B["Inertial state propagation"]
    C["Observation residual and correction"]
    D["Offline comparison"]
    A --> B --> C --> D
```


## 数学模型

$$
\hat{x}^{+}=\hat{x}^{-}+K(z-H\hat{x}^{-})
$$

## 算法与实现

已发现离线数值融合尝试、固定增益 Simulink 示意及绘制示例误差曲线的脚本。

## 实验或仿真结果

拟合示例曲线和生成样本无法支撑实测或已验证 EKF 性能；数值版本存在输入维度与时间步假设疑点。



## 仓库结构

公开版本提供双语技术说明和架构图。下方运行说明对应历史工程环境与入口。

## 环境与用法

需要 MATLAB 和 Simulink。固定增益图为教学示意，本条目提供方法摘要及本地审阅的示意资产。

## 证据来源与署名

build_GNSS_INS_EKF_FULL.m 定义固定增益教学示意。

核实课程来源与权属。本条目仅展示一般离线融合概念及现有证据边界。

原始资产的再分发须获得相应权利人的许可。
