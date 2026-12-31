# MATLAB / Simulink 电机控制与 PWM 调制模型

四个 Simulink 模型，用来对照理解 SPWM、SVPWM、FOC 电压调制链路，以及从参考矢量到三相 RL 负载的完整七段式 SVPWM 流程。

## 模型导航

| 建议顺序 | 模型 | 主要内容 |
| --- | --- | --- |
| 1 | `SPWM.slx` | 正弦调制波与三角载波比较，生成 SPWM 并做滑动平均 |
| 2 | `SVPWM.slx` | 用最小模块验证 SVPWM 的 min-max 零序注入 |
| 3 | `FOC_Ctrl.slx` | 逆 Park → 逆 Clarke → SVPWM，包含库模块与自定义模块两套对照链路 |
| 4 | `SVPWM_Pipeline.slx` | 参考矢量 → 扇区与作用时间 → 七段式占空比 → PWM 门极 → 三相 RL 负载 |

## 目录结构

```text
.
├── FOC_Ctrl.slx
├── SPWM.slx
├── SVPWM.slx
├── SVPWM_Pipeline.slx
├── README.md
├── .gitignore
└── .gitattributes
```

## SPWM.slx

- 正弦调制波：`Sine Wave`，Frequency `2*pi` rad/s（1 Hz），`Gain2 = 2`
- 三角载波：`Repeating Sequence`，周期 `[0 1 2]/10` s（5 Hz）
- 比较：正弦波大于三角波时输出 1，否则输出 −1
- 滤波：`Filter_MovingAvg`，系数 `ones(1,200)/200`，步长 `0.0001 s`，对应 20 ms 滑动平均
- 示波器：`Scope`、`Scope1`、`Scope_ModulatedSine`
- 仿真设置：StopTime `2 s`，FixedStep `0.0001 s`

## SVPWM.slx

- 三相正弦：1 Hz，相位分别为 0、`2*pi/3`、`4*pi/3`
- `Mux` 合成三相 → `Max` / `Min` → `Gain = -0.5` → `Add` 得到零序分量
- 零序注入公式：`v0 = -0.5 * [max(a,b,c) + min(a,b,c)]`
- 三相分别叠加 `v0` 得到马鞍波，与原始三相一起送 `Scope` 对比
- 仿真设置：StopTime `10 s`，FixedStep `auto`

## FOC_Ctrl.slx

模型包含两条并行链路，便于比较库模块和自定义实现：

```text
库模块链路：
θe → 逆 Park（Vd=0, Vq=1）→ Vα, Vβ → 逆 Clarke → Va, Vb, Vc → SVPWM → U, V, W, U0

自定义链路：
θe → 自定义逆 Park → 自定义逆 Clarke → SVPWM1 → U, V, W
```

- 逆 Park：`Vα = Vd·cosθe - Vq·sinθe`，`Vβ = Vd·sinθe + Vq·cosθe`
- 逆 Clarke：`Va = Vα`，`Vb = -0.5·Vα + (sqrt(3)/2)·Vβ`，`Vc = -0.5·Vα - (sqrt(3)/2)·Vβ`
- SVPWM 零序注入：`v0 = -0.5·[max(a,b,c) + min(a,b,c)]`
- `Scope`：电角度 θe
- `Scope1`：逆 Park 输出的 Vα、Vβ
- `Scope2`：逆 Clarke 输出的 Va、Vb、Vc
- `Scope3`：SVPWM 输出的 U、V、W 与零序分量 U0
- `Scope4`：SVPWM1 输出的三相调制波
- `Scope5`：自定义逆 Clarke 输出的 Va、Vb、Vc
- 仿真设置：StopTime `10 s`，FixedStep `1e-5 s`，`FixedStepDiscrete`
- 库模块链路需要 Motor Control Blockset

## SVPWM_Pipeline.slx

按信号流拆成五个子系统：

1. `01_Reference_Vector`：生成参考电压矢量
2. `02_Sector_Dwell`：判断扇区并计算基本矢量作用时间
3. `03_SevenSegment_Duty`：生成七段式三相占空比
4. `04_PWM_Gates`：根据占空比生成 PWM 门极信号
5. `05_Inverter_RL`：驱动三相 RL 负载，观察相电流

模型工作区参数：

| 参数 | 数值 | 含义 |
| --- | --- | --- |
| `Vdc` | `24 V` | 直流母线电压 |
| `f_ref` | `50 Hz` | 参考频率 |
| `m_ref` | `0.8` | 调制比 |
| `Ts` | `0.0002 s` | PWM 周期 |
| `R_load` | `2 Ω` | 每相负载电阻 |
| `L_load` | `0.01 H` | 每相负载电感 |

- 示波器：`Scope_Dwell`、`Scope_Duty`、`Scope_Gates`、`Scope_Currents`
- 工作区记录：`Log_Uab`、`Log_Dwell`、`Log_Duty`、`Log_Gates`、`Log_Plant`
- 仿真设置：StopTime `0.06 s`，Solver `ode4`，FixedStep `2e-6 s`
- 模型包含 Stateflow 图表

## 运行环境

- MATLAB + Simulink
- Stateflow
- Motor Control Blockset（仅 `FOC_Ctrl.slx` 的库模块链路需要）
- 用 MATLAB 打开本目录，打开任一 `.slx` 后直接运行，在示波器中观察波形

Simulink 运行时生成的 `slprj/`、`*.slxc` 属于本机缓存，已在 `.gitignore` 中忽略。
