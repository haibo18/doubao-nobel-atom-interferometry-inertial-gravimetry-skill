# 光脉冲受激拉曼原子干涉仪与惯性/重力精密测量（Kasevich–Chu 路线，诺贝尔物理学奖候选调研）

- **日期 / Date**：2026-12-14 15:07（Asia/Shanghai）
- **学科 / Field**：物理学（Physics，原子分子光学 / 量子精密测量）
- **状态 / Status**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可证 / License**：Apache-2.0

> 诚实边界：本仓为「本年度有望获得诺贝尔奖」候选课题的调研与 Lean 占位档案。「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 一、研究背景

原子干涉仪（atom interferometer）把原子当作德布罗意物质波，用激光脉冲或纳米光栅把同一原子的波包分束、让两条空间分离的路径自由演化后再合束，通过测量两路径积累的相位差反推加速度、旋转、重力梯度等惯性量。与光子干涉仪不同，原子有静止质量，轨迹在引力场中偏转，且原子本身是极好的惯性证明质量与频率参考，因此物质波干涉对重力、转动与基本常数异常高度敏感。

**早期脉络**：物质波衍射最早由 Estermann 与 Stern 于 1930 年用钠原子束在氯化钠（NaCl）表面衍射观测到（紧随 1927 年 Davisson–Germer 电子衍射）。用中性原子干涉仪做惯性测量与重力梯度探测的设想由 Altshuler 与 Frantz 于 1973 年提出专利，Clauser 1988 年提出多种可行构型；Keith、Schattenburg、Smith 与 Pritchard 1988 年在 MIT 以纳米加工透射光栅首次观测到原子波衍射（Phys. Rev. Lett. 61, 1580）。

**1991 年四台分立空间轨迹的原子干涉仪**：1991 年美国与德国四个独立团队以四种很不相同的方案首次实现了空间分离路径的原子干涉——(1) Carnal 与 Mlynek 在康斯坦茨（Konstanz）用亚稳态氦做 Young 双缝（PRL 66, 2689）；(2) Keith、Ekstrom、Turchette 与 Pritchard 在 MIT 用三片纳米机械光栅构成 Mach–Zehnder 构型（PRL 66, 2693）；(3) 德国联邦物理技术研究院（PTB，Braunschweig）用四行波光激发的 Ramsey–Bordé 构型测 Sagnac 效应；(4) **Kasevich 与 Chu 在斯坦福用双光子受激拉曼（stimulated Raman）跃迁、三脉冲 π/2–π–π/2 构型完成重力测量（Phys. Rev. Lett. 67, 181–184, 1991）**。其中 Kasevich–Chu 的光脉冲拉曼方案因可扩展性与精度优势，成为后来重力仪、重力梯度仪与陀螺仪的主流路线。

**核心人物**：
- **Mark A. Kasevich**：斯坦福大学 William R. Kenan Jr. 物理学与应用物理学讲席教授，2003 年获美国物理学会 I. Rabi 原子分子光学奖，2022 年当选美国国家科学院（NAS）院士；领导光脉冲原子干涉仪、重力梯度仪、物质波陀螺仪与引力 Aharonov–Bohm 效应等工作。
- **Steven Chu（朱棣文）**：斯坦福合作者，1997 年诺贝尔物理学奖因**激光冷却与俘获原子**获奖（诚实划界：激光冷却已获奖，本仓主体是其后的原子干涉仪惯性测量，不重复计入）。
- **David E. Pritchard**：MIT，纳米光栅原子干涉仪与原子光学先驱。
- **Carnal、Mlynek（Konstanz）与 PTB 团队**：1991 年另外三条独立路线的实现者。

## 二、里程碑

1. **1930 Estermann–Stern 钠原子衍射**：首次观测物质波（原子）衍射，为原子光学奠基。
2. **1988 Keith–Schattenburg–Smith–Pritchard（MIT）**：纳米透射光栅原子衍射，PRL 61, 1580，为机械光栅干涉仪铺路。
3. **1991 四台分立空间轨迹干涉仪**：Carnal–Mlynek 氦双缝（PRL 66, 2689）；Keith–Ekstrom–Turchette–Pritchard 三光栅 Mach–Zehnder（PRL 66, 2693）；PTB Ramsey–Bordé Sagnac；Kasevich–Chu 受激拉曼三脉冲重力测量（PRL 67, 181–184）。
4. **重力测量与 g 精度**：Kasevich–Chu 1991 年首次以原子干涉测重力加速度 g；Chu 组后续把 g 的测量不确定度推进到约 3×10⁻⁹。
5. **重力梯度仪与牛顿常数 G**：Kasevich 组以两台激光冷却铯（Cs）原子样品的差分加速度构成重力梯度仪，通过位移已知铅（Pb）质量测量沿一维的重力场变化，用于初步测定牛顿引力常数 G；仪器加速度分辨率约 10⁻¹¹ g 量级。
6. **基本常数与 h/m、精细结构常数 α**：原子干涉仪精密测量铯的 h/m（普朗克常数/原子质量），进而约束精细结构常数 α。
7. **等效原理检验**：双组分（如 ⁸⁵Rb 与 ⁸⁷Rb）原子差分加速度计检验共落物体的等效原理。
8. **物质波干涉陀螺仪**：Kasevich 组演示首个同时满足高精度导航所需短期噪声与长期稳定性要求的物质波干涉陀螺仪，以精密反转输入轴技术实现。
9. **引力 Aharonov–Bohm 效应（2022）**：Overstreet、Asenbaum、Curti、Kim 与 Kasevich 在《Science》375(6577):226–229 报告引力曲率对量子系统相位影响的首次观测。
10. **长基线原子干涉引力波探测**：Dimopoulos、Graham、Hogan、Kasevich、Rajendran（2008）提出以两台长基线原子阵列、仅靠光传播时间免疫激光频率噪声的单基线引力波探测方案；近年团队还用量子压缩提升传感器精度。

## 三、待解命题（开放调研问题，非可证定理）

> 本仓为物理精密测量档案，`candidateStatement` 为占位 `True`，`sorry` 未完成证明，不代表已给出可证定理。

核心调研问题：光脉冲（受激拉曼）原子干涉仪能否在真实（运动、振动、噪声）工作条件下，通过系统误差抑制与长期稳定性设计，把惯性导航、大地测量、等效原理检验与引力波探测的灵敏度推进到超越机械与光学重力仪、陀螺仪的水平？具体包括：如何在移动平台上抑制振动与初始运动学噪声、如何延长相干时间与基线、如何把差分阵列的共模误差压到极限，以及长基线原子干涉引力波探测能否达到可探测天体/宇宙源的灵敏度。

## 四、预期贡献

- **绝对重力仪与大地测量**：无宏观运动部件、无机械磨损，适合长期连续观测与高采样率，可用于资源（油气、矿产）重力异常勘探、地壳形变与火山/地震监测；2011 年前后出现商用绝对原子重力仪，2017 年六台原子重力仪参加第 10 届国际绝对重力仪比对。
- **无 GPS 惯性导航**：物质波陀螺仪与加速度计为导航提供不依赖卫星的长期稳定惯性基准。
- **基础物理**：等效原理检验、牛顿常数 G 测量、h/m 与精细结构常数 α 约束、引力曲率量子相位（引力 AB 效应）与长基线引力波新频段探测。

## 五、局限与风险

- 「有望获奖」为公开热度与影响力选题判断，不预测获奖、非原创成果；本仓未检索到可公开核实的正式诺奖提名记录，提名保密 50 年。
- **划界**：Steven Chu 已于 1997 年因激光冷却获诺贝尔物理学奖，本仓主体是其后发展的原子干涉仪惯性/重力测量，不重复计入激光冷却；本方向与已覆盖的光晶格钟（频率标准）、激光冷却、腔光力学、压缩光精密测量相邻但对象不同。
- 零结果/精度依赖：重力仪与陀螺仪对振动、激光相位噪声、磁场与碰撞敏感，移动平台与长期稳定性仍是工程瓶颈；G 的不同测量组间长期分歧，原子法结果未终结该争议。
- 1991 年四组独立并行，归属分散，诺奖归属与是否拆分存在不确定性；Kasevich 迄今未获诺贝尔物理学奖。
- `candidateStatement` 占位 True、`sorry` 未证，云端无 Lean/Mathlib，不保证 `lake build`。

## 六、关键资料 References

- Kasevich M., Chu S., *Atomic interferometry using stimulated Raman transitions*, Phys. Rev. Lett. 67, 181–184 (1991): https://people.ee.duke.edu/~jungsang/ECE590_01/KasevichPRL1991.pdf
- Keith D. W., Ekstrom C. R., Turchette Q. A., Pritchard D. E., *An interferometer for atoms*, Phys. Rev. Lett. 66, 2693 (1991)（著录见 Nature Communications 引用页）: https://www.nature.com/articles/ncomms8336
- Cronin A. D., Schmiedmayer J., Pritchard D. E., *Atom interferometry* 综述（arXiv:0712.3703）: http://arxiv.org/pdf/0712.3703v1.pdf
- *Quantum gravimetry going toward real applications*（PMC 综述，含 1991 起源与灵敏度数据）: https://pmc.ncbi.nlm.nih.gov/articles/PMC8983424/
- Stanford Profiles, Mark Kasevich 主页（荣誉、G 测量、引力 AB、陀螺仪、长基线引力波）: https://profiles.stanford.edu/mark-kasevich
- Stanford Physics Department, Faculty Awards（2003 I. Rabi Prize；2022 NAS）: https://physics.stanford.edu/about/faculty-awards
- *Gravity Measurements Ride the Atom Wave*, Science 281(5378):762 (1998): https://www.science.org/doi/full/10.1126/science.281.5378.762b
- *Atom interferometry* 综述（arXiv:quant-ph/0605055，g 与 G 测量沿革）: https://arxiv.org/html/quant-ph/0605055v1

## 七、仓库结构

```
.
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean         # Lean 4 开放命题占位 stub（namespace NobelDaily）
├── lakefile.toml     # Lake 构建配置，lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 八、许可

本仓库以 Apache-2.0 许可证发布。所有事实性记录均来自上述公开来源，仅作诺奖轨道调研存档，不构成获奖预测或原创科研成果。
