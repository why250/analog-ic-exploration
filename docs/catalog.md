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
| [gmid-skill](https://github.com/chennakeshavadasa/gmid-skill) | 工具与 AI / gm/Id Agent Skill、SG13G2/SKY130A/GF180 LUT | 待评估 | 跑 gmid.py op 与 selftest.py，再用 SKILL.md 尺寸一个 SG13G2 5T OTA 并用 ngspice 复核增益裕量 | — |
| [ams-grand-challenges](https://github.com/ETH-EECIS/ams-grand-challenges) | AI / 三 PDK FoM benchmark、VCO/比较器/放大器 | 待评估 | 在固定容器里重测一个 sky130 baseline（如 Q6 VCO），对照 sim/out/ 记录核对 FoM 与门限 | — |
| [SGAnalog](https://github.com/Li-Yueting/SGAnalog) | AI / Tiny Tapeout 流片设计 benchmark、原理图转网表与尺寸 | 待评估 | 用 Docker simui 跑一个已验证 circuit–testbench pair，再读 benchmark-guide 的评分与局限 | — |
| [oa-gnss-lna](https://github.com/Arcadia-1/oa-gnss-lna) | 电路 / IHP SG13G2 GNSS LNA、封装与板级建模、DRC/LVS | 待评估 | 在 iic-osic-tools（IHP SG13G2）下运行 make sim 对比 lna_c.spice 与 lna_rc.spice，再执行 make lvs | — |
| [tt-vco-adc](https://github.com/Arcadia-1/tt-vco-adc) | 电路 / SKY130 二阶闭环 VCO ΔΣ ADC、数模混合 | 待评估 | 运行 make model 完成 Python 环路扫描，再对照 docs/VERIFICATION.md 核查 SKY130 瞬态与 signoff 目标 | — |
| [virtuoso-bridge-lite](https://github.com/Arcadia-1/virtuoso-bridge-lite) | 工具 / Virtuoso 与 Spectre Python/CLI/MCP 桥接 | 待评估 | 本地运行离线 pytest 套件并阅读 examples/02_spectre/01_inverter_tran.py 与 mcp_server.py | — |
| [virtuoso-circuit-skills](https://github.com/w1213ph/virtuoso-circuit-skills) | AI / Virtuoso Agent 技能库、Spectre 节点诊断 | 待评估 | 运行 demo.py 离线演示，拆解 skills/ 中的拓扑选型与瓶颈器件追踪流程 | — |
| [cicsim](https://github.com/wulffern/cicsim) | 工具 / ngspice 工艺角批量仿真、只读 MCP | 待评估 | 安装 .[mcp] 并在本地 ngspice 仿真目录试用 cicsim-mcp 的 raw_info 与 sim_status | — |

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

- **2026-12-21 · gmid-skill**。核验上游提交 [67682a2](https://github.com/chennakeshavadasa/gmid-skill/commit/67682a2fae02b189c8ff6517c4685c9a347d5a70)。[README](https://github.com/chennakeshavadasa/gmid-skill/blob/67682a2fae02b189c8ff6517c4685c9a347d5a70/README.md) 给出三 PDK、21 器件 × 27 PVT 条件 LUT 与精度自检（表 vs ngspice 约 0.03% DC 等，均为上游声称、本次未实跑），并明示 VDS=VDD/2 等边界；`skills/gmid-design/` 含 SKILL.md、scripts、references 与 data。需 Python 3.8+ 与 numpy。许可证为 Apache-2.0。
- **2026-12-21 · ams-grand-challenges**。核验上游提交 [16da914](https://github.com/ETH-EECIS/ams-grand-challenges/commit/16da914d4209e298fe34bd5574c9bea39b52d982)。[README](https://github.com/ETH-EECIS/ams-grand-challenges/blob/16da914d4209e298fe34bd5574c9bea39b52d982/README.md) 定义 10 个开放 FoM 挑战 × sky130/ihp_sg13g2/gf180 共 30 个 Harbor 任务，`sim/` 含 bench.py、score.py、LPTV 噪声引擎、baseline DUT 与已测参考结果；结论为仿真 FoM 竞赛，无硅后实测。需固定 ngspice 容器与对应 PDK。许可证为 MIT。
- **2026-12-21 · SGAnalog**。核验上游提交 [13fb30a](https://github.com/Li-Yueting/SGAnalog/commit/13fb30a7fdb4855acbadffcae506cb388200086b)。[README](https://github.com/Li-Yueting/SGAnalog/blob/13fb30a7fdb4855acbadffcae506cb388200086b/README.md) 说明数据来自 Tiny Tapeout 流片修订版：125 仓库、933 电路、原理图转网表 66 任务与尺寸 17 任务，55 个已验证 circuit–testbench pair；`docs/benchmark-guide.md` 记录评分与局限。需 Docker（Xschem、ngspice 45.2、sky130A）。许可证为 Apache-2.0；各上游设计另见 ATTRIBUTION.md。

- **2026-12-28 · oa-gnss-lna**。核验上游提交 [7c050db](https://github.com/Arcadia-1/oa-gnss-lna/commit/7c050db1e492812128cbd6a1b0e4c2602305ad84)。已核实 `schematic/`（CDL 与 icproj）、`layout/`（KLayout Python 生成脚本）、`sim/`（含封装与板级寄生网表）及根目录 `Makefile`。需 `iic-osic-tools` 与 IHP SG13G2 PDK；许可证为 Apache-2.0，作者明确标注未流片、结果均为仿真。
- **2026-12-28 · tt-vco-adc**。核验上游提交 [238a0b2](https://github.com/Arcadia-1/tt-vco-adc/commit/238a0b2859ed79e4d715a2f8213fe9b6c357bdf5)。已核实 `design/` 完整目录与根目录 `Makefile`（含无 PDK 的 `make model` 与 SKY130 `sim-tran`/`analog-signoff`/`sta`）。许可证为 Apache-2.0，README 所列 75.0 dB SNDR 为后仿指标，未含硅后实测。
- **2026-12-28 · virtuoso-bridge-lite**。核验上游提交 [4867390](https://github.com/Arcadia-1/virtuoso-bridge-lite/commit/4867390a63fcdb3be2abbddf5ed85e79004a3d47)（Release `v1.1.3`）。已核实 [公共导出接口](https://github.com/Arcadia-1/virtuoso-bridge-lite/blob/4867390a63fcdb3be2abbddf5ed85e79004a3d47/src/virtuoso_bridge/__init__.py)、`mcp_server.py` 与 Spectre 远程示例。在线运行需商业 Cadence Virtuoso/Spectre 与 PDK，许可证为 MIT。
- **2026-12-28 · virtuoso-circuit-skills**。核验上游提交 [fda967f](https://github.com/w1213ph/virtuoso-circuit-skills/commit/fda967f1d13cfd9403c27602663530236978b132)（Release `v1.0`）。已核实 `skills/`、`examples/`、`demo.py` 与 `tests/`；基于 Virtuoso Bridge/SSH 驱动 Spectre 诊断。在线需商业 Virtuoso/Spectre 与 PDK，许可证为 GPL-3.0。
- **2026-12-28 · cicsim**。核验上游提交 [e315253](https://github.com/wulffern/cicsim/commit/e315253fd25c2e466076450ff28bec511b742f2f)（Tag `0.3.0`）。已核实 [mcp_server.py](https://github.com/wulffern/cicsim/blob/e315253fd25c2e466076450ff28bec511b742f2f/cicsim/mcp_server.py) 的 5 个只读 MCP 工具与 SHA-256 过期追踪逻辑。核心流程仅需 Python 与开源 ngspice（可选 Spectre），许可证为 MIT。
