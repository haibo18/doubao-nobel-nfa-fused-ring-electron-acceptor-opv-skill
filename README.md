# 非富勒烯稠环电子受体有机光伏分子化学（ITIC / NFA-OPV）

- 日期（Asia/Shanghai）：2026-12-08 19:09
- 学科：化学（有机光电材料化学 / 高分子与功能分子设计）
- 状态：Open — formal statement, NOT proved（开放命题，仅有形式化表述，未完成证明）

## 1. 研究背景

有机太阳能电池（organic photovoltaic, OPV）以共轭有机半导体为光活性材料，在本体异质结（bulk heterojunction, BHJ）结构中由电子给体（多为共轭聚合物）与电子受体共混形成给–受体界面，完成激子解离、电荷传输与收集。早期高效 OPV 长期以富勒烯衍生物（如 PC₆₁BM、PC₇₁BM）作为电子受体；富勒烯受体在可见—近红外区吸收弱、能级可调范围有限、形貌与稳定性受限，成为效率与寿命进一步提升的瓶颈。

非富勒烯受体（non-fullerene acceptor, NFA）路线用有机共轭分子替代富勒烯。稠环电子受体（fused-ring electron acceptor, FREA）以稠环芳香骨架为中心，通过给体–受体（D–A）分子内电荷转移、吸电子端基（如氰基茚酮类）与侧链工程，调控吸收光谱、前线轨道能级、电子亲和能与固态堆积，从而在可见光至近红外区强吸收、匹配给体能级并提供电子传输通道。2015 年前后，以 ITIC 为代表的稠环电子受体把非富勒烯聚合物太阳能电池的功率转换效率（PCE）提升到当时富勒烯-free 体系的纪录水平，推动有机光伏进入“后富勒烯 / 非富勒烯时代”。

## 2. 待解命题（开放目标）

本仓库以开放命题形式记录该方向，而非给出已完成的证明：

- 如何通过稠环骨架、端基吸电子能力、侧链与氟化/氯化取代的分子设计，系统性地同时优化吸收带宽、能级匹配、激子解离效率与电子迁移率；
- 如何在给–受体共混膜中调控相分离尺度、堆积取向与界面接触，平衡激子解离与电荷复合；
- 如何在保持高效率的同时提升器件光、热与空气稳定性，并面向柔性、半透明与大面积印刷工艺放大。

形式化表述见 `Topic.lean`：`candidateStatement` 为开放目标，`theorem candidate` 以 `sorry` 占位，不代表已完成证明。

## 3. 关键里程碑与已核实事实

- 里程碑论文：Lin Y, Wang J, Zhang Z-G, Bai H, Yao Y, Li Y, Zhu D, Zhan X. “An Electron Acceptor Challenging Fullerenes for Efficient Polymer Solar Cells,” Advanced Materials 27(7): 1170–1174 (2015)，DOI 10.1002/adma.201404317。论文报道新型非富勒烯电子受体 ITIC，针对富勒烯受体可见区吸收弱、能级可调性有限的不足进行分子设计；基于 ITIC 的富勒烯-free 聚合物太阳能电池功率转换效率达 6.8%，为当时富勒烯-free PSC 的纪录水平。
- 早期工作：占肖卫团队 2007 年在 Journal of the American Chemical Society 129: 7246–7247 报道世界上第一个稠环芳酰亚胺高分子受体；2014 年 Lin 等在 Energy & Environmental Science 报道 IEIC 受体器件效率 6.31%（DOI 10.1039/c4ee03424d）。
- 人物机构（截至公开资料）：占肖卫（Zhan Xiaowei），1967 年生于安徽桐城，北京大学材料科学与工程学院教授、博雅特聘教授、光电子材料研究所所长、高分子化学与物理教育部重点实验室副主任；英国皇家化学学会会士（RSC Fellow）、中国化学会会士；长期从事有机高分子光电功能材料与器件研究，发表论文 400 余篇、被引 6.7 万余次（Google Scholar 口径）。
- 前哨认可：2019 年中国化学会高分子科学邀请报告荣誉奖；2022 年北京市自然科学二等奖（第一完成人）。其稠环电子受体体系被 20 余个国家 350–400 余个研究组采用。
- 效率轨迹（公开资料口径）：在稠环电子受体推动下，非富勒烯有机太阳能电池效率由不足 7% 发展到接近 15%（2018 年前后公开报道口径）；更晚近的器件效率数字不在本轮核实范围，本仓库不据此外推。
- 与已获奖方向的区分：2023 年诺贝尔化学奖授予 Moungi G. Bawendi、Louis E. Brus 与 Aleksey Yekimov，表彰量子点的发现与合成；2000 年诺贝尔物理学奖表彰导电聚合物相关工作。非富勒烯受体分子设计与上述获奖工作分属不同材料体系与科学问题，不应等同。本仓库另区分于已收录的钙钛矿太阳能电池与人工光合作用/光催化课题。

说明：以上时间、人物、机构、论文与奖项均来自下列公开文献；本仓库未检索到非富勒烯受体有机光伏方向或占肖卫本人已获诺贝尔奖的记录，故不作获奖归属表述，也不把任何在世学者列为确定获奖者。

## 4. 预期贡献、应用场景与生产工艺

### 预期贡献

- 通过可合成、可裁剪的有机受体分子，突破富勒烯受体在吸收与能级上的固有局限，为高电压、宽吸收有机光伏提供材料设计空间。
- 建立给体–受体分子能级、光谱与堆积性质之间的构效关系，指导给体聚合物与受体的协同匹配。
- 为柔性、轻薄、半透明光伏与室内弱光收集等场景提供材料与器件基础。

### 应用场景

- 消费电子与可穿戴设备的轻量、柔性光伏供电。
- 建筑一体化半透明光伏与温室/车窗等薄膜器件。
- 室内弱光环境下的低功率电子设备能量收集。

### 生产工艺要点

- 受体与给体分子合成：稠环骨架构建、端基缩合、侧链接枝与取代基修饰，经纯化后用于器件制备。
- 活性层制备：给体–受体按比例共溶于有机溶剂，经旋涂、刮涂或印刷成膜；通过退火、添加剂与共混比例调控相分离形貌。
- 器件叠层：依次制备界面层（电子/空穴传输层）、活性层与电极，必要时采用叠层结构拓宽吸收。
- 表征与筛选：测量吸收光谱、能级（CV/UPS）、迁移率、J–V 曲线与稳定性，迭代分子与工艺参数。

## 5. 局限与风险

- 有机材料的光、热与空气稳定性仍不及成熟无机光伏体系，长期器件寿命是产业化主要约束之一。
- 分子设计与共混形貌之间耦合复杂，高效率配方往往依赖给体–受体协同优化，难以从单一分子性质直接预测器件性能。
- 大面积印刷工艺在成膜均匀性、缺陷控制与卷对卷放大方面仍有工程挑战。
- 效率与稳定性数据多来自实验室小面积器件，外推到模组水平需独立验证。

## 6. 关键资料 References

- Lin Y, Wang J, Zhang Z-G, Bai H, Yao Y, Li Y, Zhu D, Zhan X., An Electron Acceptor Challenging Fullerenes for Efficient Polymer Solar Cells, Advanced Materials 27(7): 1170–1174 (2015)：https://advanced.onlinelibrary.wiley.com/doi/abs/10.1002/adma.201404317
- 北京大学工学院，占肖卫与合作者非富勒烯受体研究综述报道（ITIC、稠环电子受体概念与效率轨迹）：https://www.coe.pku.edu.cn/newsfocus/fast/5455.html
- 北京大学材料科学与工程学院，占肖卫个人主页（研究领域、成果与荣誉）：https://www.mse.pku.edu.cn/info/1223/1251.htm
- 北京大学教师主页，占肖卫（论文与引用口径、职务）：https://faculty.pku.edu.cn/zhanxiaowei
- 中国化学会，占肖卫会士简介（非富勒烯受体与稠环电子受体体系）：https://www.chemsoc.org.cn/member/fellow/6223.html
- Lin Y 等，High-performance fullerene-free polymer solar cells with 6.31% efficiency（IEIC, Energy & Environmental Science, DOI 10.1039/c4ee03424d）：https://ty.nstl.gov.cn/paper_detail.html?doi=10.1039%2Fc4ee03424d
- EurekAlert!, Zhan Xiaowei’s group develops fused-ring electron acceptor with 3D exciton and charge transport（Adv. Mater. 2020, DOI 10.1002/adma.202000645）：https://www.eurekalert.org/news-releases/994409

## 7. 仓库结构

- `README.md`：本中文摘要。
- `README.en.md`：与中文章节逐条对齐的英文版。
- `Topic.lean`：Lean 4 开放命题 stub（namespace `NobelDaily`）。
- `lakefile.toml`：Lake 工程配置，库名 `NobelDaily`。
- `lean-toolchain`：指定 Lean 4 工具链版本。
- `.gitignore`：忽略构建产物与清单文件。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 8. 诚实边界

- “有望获奖”是基于公开研究热度、引文影响力、既有里程碑（论文与材料体系影响）以及前哨荣誉作出的选题判断，不构成诺贝尔奖获奖预测，也不代表本仓库形成了原创科研结论。
- 本仓库为公开资料的领域梳理；优先权与并行发表不作排名或裁决，也不把任何在世学者列为确定获奖者。该方向未列入近年科睿唯安引文桂冠名单，选题判断仅依据公开文献与产业影响。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 仅标记开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 9. 许可

本仓库内容按 Apache-2.0 许可证发布。
