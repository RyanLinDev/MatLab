# FOC / SPWM / SVPWM Simulink 模型

用 MATLAB/Simulink 搭的三个电机控制调制模型，用来对照理解 FOC 的电压调制链路，以及 SPWM 与 SVPWM 的差别。

| 模型 | 内容 |
| --- | --- |
| `FOC_Ctrl.slx` | FOC 电压调制链路：逆 Park → 逆 Clarke → SVPWM（min-max 零序注入）→ 三相马鞍波 |
| `SPWM.slx` | 正弦调制波与三角载波比较生成 SPWM，含滑动平均滤波与示波器对比 |
| `SVPWM.slx` | SVPWM 零序注入最小验证：三相正弦 → max/min → −0.5(max+min) → 马鞍波 |

## FOC_Ctrl.slx

```
Id* = 0 ─┐
         ├─► 逆 Park (dq→αβ, θe) ─► Vα, Vβ ─► 逆 Clarke (αβ→abc) ─► Va, Vb, Vc
Iq* = 1 ─┘                                                              │
                                                                        ▼
                                        SVPWM（min-max 零序注入）──► U, V, W（马鞍波）
```

- 逆 Park：`Vα = Vd·cosθe − Vq·sinθe`，`Vβ = Vd·sinθe + Vq·cosθe`
- 逆 Clarke：`Va = Vα`，`Vb = −0.5·Vα + (√3/2)·Vβ`，`Vc = −0.5·Vα − (√3/2)·Vβ`
- SVPWM 零序注入：`v0 = −0.5·[max(a,b,c) + min(a,b,c)]`，`U = a + v0`，`V = b + v0`，`W = c + v0`
- 示波器：`Scope` 看 θe 电角度；`Scope1` 看 Vα、Vβ；`Scope2` 看 Va、Vb、Vc；`Scope3` 看 U、V、W（马鞍波）
- 仿真设置：StopTime `20 s`，FixedStep `0.0001 s`

## SPWM.slx

- 正弦调制波：`Sine Wave`，Frequency `2*pi` rad/s（1 Hz），`Gain2 = 2` 为正弦参考波增益
- 三角载波：`Repeating Sequence`，`rep_seq_t = [0 1 2]/10`，`rep_seq_y = [-1 1 -1]`（5 Hz 三角波）
- 比较：`Relational Operator`，正弦波 > 三角波输出 1，否则输出 −1
- 滤波：`Filter_MovingAvg`，`ones(1,200)/200`，步长 0.0001 s → 0.02 s 滑动平均
- 示波器：`Scope`、`Scope1`、`Scope_ModulatedSine`
- 仿真设置：StopTime `2 s`，FixedStep `0.0001 s`

## SVPWM.slx

- 三相正弦：`Sine Wave`（Phase 0）、`Sine Wave1`（2π/3）、`Sine Wave2`（4π/3）
- `Mux` 合成三相 → `Max` / `Min` → `Gain = −0.5` → `Add` 得到零序 `v0`
- 三相叠加 `v0` → 马鞍波，与原始三相一起送 `Scope` 对比
- 仿真设置：StopTime `10 s`，FixedStep `auto`

## 运行环境

- MATLAB + Simulink
- `FOC_Ctrl.slx` 的逆 Park / 逆 Clarke 来自 Motor Control Blockset（`mcblib`）
- 打开模型直接 Run，示波器里看波形；模型内带中文注释
