# 项目索引

本页是学习状态的唯一维护位置。初始候选来自已有探索线索；核验和复现程度以各项目学习记录为准。

| 项目 | 初步方向 | 状态 | 下一步 | 学习入口 |
| --- | --- | --- | --- | --- |
| [SG13G2_2.4GHz_LC_VCO_FPLL](https://github.com/Manimohan05/SG13G2_2.4GHz_LC_VCO_FPLL) | 电路 / PLL、VCO | 学习中 | 配置上游容器与 PDK，运行独立 VCO 瞬态并核验频率 | [学习页](projects/sg13g2-vco-fpll/index.md) |
| [serdes_sky130](https://github.com/whitedeerpro-arch/serdes_sky130) | 电路 / SerDes | 待评估 | 确认模块范围与仿真入口 | — |
| [vco-design-studio](https://github.com/chloeyntu-byte/vco-design-studio) | 工具 / VCO 设计 | 待评估 | 确认 EDA 及 AI 的实际职责 | — |
| [gmoverid-skill](https://github.com/Arcadia-1/gmoverid-skill) | 工具 / gm/Id | 待评估 | 确认可运行示例、环境和输出 | — |
| [analog-canvas](https://github.com/cascode-ai/analog-canvas) | AI / 原理图自动化、EDA MCP、规格验证 | 待学习 | 固定 CLI 版本，运行共源放大器示例并核对 SVG、网表和参数扰动 | [学习页](projects/analog-canvas/index.md) |
| [analog-design-bench](https://github.com/Arcadia-1/analog-design-bench) | AI / 模拟设计 benchmark、Agent 验证 | 待评估 | 打开 tasks/，挑 1 个任务手动跑 ngspice testbench 并对照验证器 | — |
| [AnalogSAGE](https://github.com/xz-group/AnalogSAGE) | AI / 多 Agent 模拟设计、尺寸优化 | 待评估 | 跑 1 个 opamp 任务，检查 netlist_refined 与仿真日志 | — |
| [AnalogGym-Opt](https://github.com/Computing-Intelligent-Decision-Team/AnalogGym-Opt) | AI / GRPO 尺寸优化、MCP | 待评估 | 跑 evaluate_design 单点，再短跑 GRPO 看奖励变化 | — |
| [layout-canvas](https://github.com/Kairos2425/layout-canvas) | 工具 / 模拟版图、DRC/LVS/PEX、MCP | 待评估 | 编译 examples/diffamp.json，跑 verify 看 DRC/LVS | — |
| [OpenSERDES](https://github.com/SparcLab/OpenSERDES) | 电路 / SerDes、全数字 | 待评估 | 读过采样 CDR，与 serdes_sky130 的模拟前端对照 | — |
| [gator](https://github.com/FengyanWong/gator) | AI / 强化学习尺寸优化、ngspice 与 Virtuoso/Spectre | 待评估 | 用内置 Level-1 五管 OTA 完成一轮 ngspice 尺寸搜索，再把同一契约映射到自己的 SPICE testbench | — |
| [gmid（Mosplot）](https://github.com/medwatt/gmid) | 工具 / gm/Id、跨角尺寸优化、SPICE 验证网表 | 待评估 | 先读两级 Miller OTA 的 design.py，再用一个公开 PDK 建立最小 LUT 并核对生成网表 | — |
| [DesignTools / LCDCO](https://github.com/emmanestallo/DesignTools) | 工具与电路 / IHP SG13G2 DCO、EM、PEX、DRC/LVS | 待评估 | 打开 LCDCO workspace，先运行 tb_ind 的 AC 分析，再确认顶层长瞬态的可承受运行时间 | — |
| [aispice](https://github.com/danieltyukov/aispice) | AI / 原理图 Agent、MCP、规格验证、IHP SG13G2 | 待评估 | 用无 PDK 的 RC 任务跑 aispice eval 单项，再核验 IHP StrongARM + counter 示例的 netlist、测量与结果 | — |
| [sg13g2-lc-pll](https://github.com/2AMLogic/sg13g2-lc-pll) | 电路与 AI / IHP SG13G2 整数 N LC-PLL、证据驱动验证 | 待评估 | 先运行 VCO smoke 与 charge-pump DC，再对照 signoff manifest 复核哪些结论仍是未达成目标 | — |

## 状态说明

- **待评估**：仅发现，尚未充分阅读源码。
- **待学习**：已确认学习价值、前提与最小实验。
- **学习中**：正在拆解、运行或分析。
- **已复现**：已有真实运行证据，明确复现范围，不代表整个项目成功。
- **暂时阻塞**：记录具体阻塞和恢复条件。
- **已总结**：已有学习总结；明确复现成功、部分成功或未成功的范围。
- **已归档**：不再推进，有理由可查。

作者发现线索：[Arcadia-1](https://github.com/Arcadia-1)（不是单独学习项目；发现具体仓库后再加入表格）。

## 近期核验记录

- **2026-12-07 · gator**。核验上游提交 [f9b0582](https://github.com/FengyanWong/gator/commit/f9b0582f8a2da8cc1a38d566ad0d87cb4e6b295e)。README 给出 ngspice 与 Virtuoso/Spectre 两条执行路径及限制，[内置五管 OTA deck](https://github.com/FengyanWong/gator/blob/f9b0582f8a2da8cc1a38d566ad0d87cb4e6b295e/examples/circuits/ngspice_ota5_level1.cir) 明确可变 W/L、负载与 gain_db、ugf_hz、phase_margin_deg 测量。许可证为 MIT。
- **2026-12-07 · gmid（Mosplot）**。核验上游提交 [6c4c5e1](https://github.com/medwatt/gmid/commit/6c4c5e164295c60a8b996f9dff8a79c64456ddaf)。[优化说明](https://github.com/medwatt/gmid/blob/6c4c5e164295c60a8b996f9dff8a79c64456ddaf/docs/optimization.md) 与 [Miller OTA 模型](https://github.com/medwatt/gmid/blob/6c4c5e164295c60a8b996f9dff8a79c64456ddaf/examples/designs/VoltageAmplifiers/SingleEnded/Miller/nmos/design.py) 证实该流用 LUT、手写拓扑方程、跨角规格与生成网表协同工作。README 声明支持 ngspice、HSPICE 和 Spectre。许可证为 Apache-2.0。
- **2026-12-07 · DesignTools / LCDCO**。核验上游提交 [62fcdd3](https://github.com/emmanestallo/DesignTools/commit/62fcdd3e9c7fcdc1d6a0184ed6701d983623152f)。[LCDCO 项目说明](https://github.com/emmanestallo/DesignTools/blob/62fcdd3e9c7fcdc1d6a0184ed6701d983623152f/Design/IHP130/LCDCO/README.md) 列出了 IHP SG13G2 workspace、EM 结果、testbench、GDS 与 DRC/LVS 声称的结果。作者明确表示设计报告及已保存仿真结果未纳入仓库，因此结果尚待本地复跑核对。许可证为 MIT。

- **2026-12-14 · aispice**。核验上游提交 [498225d](https://github.com/danieltyukov/aispice/commit/498225dcad2c7754691740ffb227886741b94e9d)。[评测套件](https://github.com/danieltyukov/aispice/blob/498225dcad2c7754691740ffb227886741b94e9d/evals/README.md) 将 Agent 输出交由独立 ngspice judge 按规格、lint 与约束复核，也提供 IHP SG13G2 [StrongARM 与数字计数器协同仿真](https://github.com/danieltyukov/aispice/blob/498225dcad2c7754691740ffb227886741b94e9d/examples/mixed_signal_ihp/README.md)。需 Rust 1.88+、ngspice，IHP 例子另需 IHP PDK、Verilator、OpenVAF 与 Linux sandbox 支持。许可证为 MIT。README 所列完整 layout/PEX 能力尚未在本次运行中执行。
- **2026-12-14 · sg13g2-lc-pll**。核验上游提交 [caa2211](https://github.com/2AMLogic/sg13g2-lc-pll/commit/caa2211f84da26448a515b910380a7f603d51f26)。项目提供 xschem 源、ngspice testbench、layout 与可追溯的 [signoff manifest](https://github.com/2AMLogic/sg13g2-lc-pll/blob/caa2211f84da26448a515b910380a7f603d51f26/manifests/sg13g2-lc-pll.signoff.json)。[testbench 清单](https://github.com/2AMLogic/sg13g2-lc-pll/blob/caa2211f84da26448a515b910380a7f603d51f26/sim/testbench-inventory.md) 明确区分已覆盖的标称仿真与未完成的真实 VCO 闭环、LVS、完整 PVT、Monte Carlo 和 post-layout 验证。需 IHP SG13G2 PDK、ngspice、xschem、KLayout 工具链。许可证为 Apache-2.0，全部结论均为仿真，未含硅后实测。
