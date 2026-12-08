# Non-fullerene fused-ring electron acceptors for organic photovoltaics (ITIC / NFA-OPV)

- Date (Asia/Shanghai): 2026-12-08 19:09
- Field: Chemistry (organic optoelectronic materials chemistry / functional polymer and molecule design)
- Status: Open — formal statement, NOT proved (open conjecture, formal statement only, proof incomplete)

## 1. Background

Organic photovoltaics (OPV) use conjugated organic semiconductors as the photoactive material. In a bulk heterojunction (BHJ) architecture, an electron donor (usually a conjugated polymer) and an electron acceptor are blended to form donor-acceptor interfaces where excitons dissociate and charges transport and are collected. Early efficient OPV relied on fullerene derivatives such as PC61BM and PC71BM as electron acceptors. Fullerene acceptors absorb weakly in the visible to near-infrared, offer limited tunability of energy levels, and constrain morphology and stability, which became a bottleneck for further gains in efficiency and lifetime.

The non-fullerene acceptor (NFA) route replaces fullerenes with organic conjugated molecules. Fused-ring electron acceptors (FREA) use a fused aromatic core, and tune absorption spectra, frontier orbital energy levels, electron affinity and solid-state packing through intramolecular donor-acceptor charge transfer, electron-withdrawing end groups (such as cyanoindanone-type units) and side-chain engineering. This yields strong absorption across visible to near-infrared, matching energy levels with the donor, and an electron transport channel. Around 2015, fused-ring acceptors represented by ITIC raised the power conversion efficiency (PCE) of fullerene-free polymer solar cells to record levels for that class, moving organic photovoltaics into the post-fullerene / non-fullerene era.

## 2. Open problem

This repository records the direction as an open conjecture, not as a completed proof:

- How to simultaneously optimize absorption breadth, energy-level matching, exciton dissociation efficiency and electron mobility through molecular design of the fused core, end-group electron-withdrawing strength, side chains, and fluorination/chlorination substitution.
- How to tune the phase-separation scale, packing orientation and interfacial contact in the donor-acceptor blend film to balance exciton dissociation against charge recombination.
- How to improve optical, thermal and air stability while keeping high efficiency, and scale up toward flexible, semi-transparent and large-area printed manufacturing.

The formal statement is in `Topic.lean`: `candidateStatement` is the open goal, and `theorem candidate` is placeholder with `sorry`; this does not represent a completed proof.

## 3. Key milestones and verified facts

- Milestone paper: Lin Y, Wang J, Zhang Z-G, Bai H, Yao Y, Li Y, Zhu D, Zhan X. "An Electron Acceptor Challenging Fullerenes for Efficient Polymer Solar Cells," Advanced Materials 27(7): 1170-1174 (2015), DOI 10.1002/adma.201404317. The paper reports the new non-fullerene electron acceptor ITIC, designed to overcome the weak visible absorption and limited energy-level tunability of fullerene acceptors; fullerene-free polymer solar cells based on ITIC reached a PCE of 6.8%, a record for fullerene-free PSCs at the time.
- Earlier work: Zhan Xiaowei's group reported the world's first fused-ring arylimide polymeric acceptor in Journal of the American Chemical Society 129: 7246-7247 (2007); in 2014 Lin et al. reported the IEIC acceptor with 6.31% device efficiency in Energy & Environmental Science (DOI 10.1039/c4ee03424d).
- Affiliate (per public sources): Zhan Xiaowei, born 1967 in Tongcheng, Anhui, is Professor and Boya Distinguished Professor at the School of Materials Science and Engineering, Peking University, Director of the Institute of Optoelectronic Materials, and Deputy Director of the Key Laboratory of Polymer Chemistry and Physics (Ministry of Education). He is a Fellow of the Royal Society of Chemistry (RSC Fellow) and a Fellow of the Chinese Chemical Society. His work on organic polymer optoelectronic materials and devices comprises over 400 papers with more than 67,000 citations (Google Scholar count).
- Prior recognition: 2019 Chinese Chemical Society Polymer Science Invited Lecturer Honor Award; 2022 Beijing Natural Science Award (second prize, lead contributor). His fused-ring acceptor system has been adopted by 350 to 400 research groups in more than 20 countries.
- Efficiency trajectory (per public sources): driven by fused-ring electron acceptors, non-fullerene organic solar cells progressed from below 7% efficiency to nearly 15% (public reporting around 2018). More recent device efficiency numbers are outside this round's verification scope and are not extrapolated here.
- Distinction from already-awarded work: the 2023 Nobel Prize in Chemistry was awarded to Moungi G. Bawendi, Louis E. Brus and Aleksey Yekimov for the discovery and synthesis of quantum dots; the 2000 Nobel Prize in Physics recognized work on conductive polymers. Non-fullerene acceptor molecular design belongs to a different material system and set of scientific questions and should not be equated with those awarded works. This topic is also distinct from the catalogued perovskite solar cell and artificial photosynthesis / photocatalysis topics.

Note: The dates, people, institutions, papers and awards above are drawn from the public sources listed below. No record that the non-fullerene acceptor OPV direction or Zhan Xiaowei personally has received a Nobel Prize was found; no prize attribution is made here, and no living scholar is named as a definite laureate.

## 4. Expected contribution, applications and production workflow

### Expected contribution

- Synthetically tailorable organic acceptors overcome the intrinsic absorption and energy-level limits of fullerenes, opening material design space for high-voltage, broad-absorption organic photovoltaics.
- Structure-activity relations between donor-acceptor energy levels, spectra and packing guide the co-optimization of donor polymers and acceptors.
- They provide a materials and device basis for flexible, lightweight, semi-transparent photovoltaics and indoor low-light harvesting.

### Applications

- Lightweight, flexible photovoltaic power for consumer electronics and wearables.
- Building-integrated semi-transparent photovoltaics and thin-film devices for greenhouses and vehicle windows.
- Energy harvesting for low-power electronics in indoor low-light environments.

### Production workflow

- Acceptor and donor synthesis: fused-core construction, end-group condensation, side-chain grafting and substituent modification, followed by purification before device fabrication.
- Active-layer preparation: donor and acceptor are blended at a chosen ratio in organic solvent and cast by spin-coating, blade-coating or printing; annealing, additives and blend ratio control the phase-separation morphology.
- Device stacking: interfacial layers (electron/hole transport layers), the active layer and electrodes are deposited in sequence; tandem structures may be used to broaden absorption.
- Characterization and screening: absorption spectra, energy levels (CV/UPS), mobility, J-V curves and stability are measured to iterate molecular and process parameters.

## 5. Limitations and risks

- Optical, thermal and air stability of organic materials still lags mature inorganic photovoltaic systems; long device lifetime remains a major constraint on industrialization.
- Molecular design and blend morphology are strongly coupled; high-efficiency formulations often depend on donor-acceptor co-optimization, and device performance cannot be predicted from a single molecular property alone.
- Large-area printing faces engineering challenges in film uniformity, defect control and roll-to-roll scale-up.
- Efficiency and stability data mostly come from small-area laboratory devices; extrapolation to module level requires independent validation.

## 6. References

- Lin Y, Wang J, Zhang Z-G, Bai H, Yao Y, Li Y, Zhu D, Zhan X., An Electron Acceptor Challenging Fullerenes for Efficient Polymer Solar Cells, Advanced Materials 27(7): 1170-1174 (2015): https://advanced.onlinelibrary.wiley.com/doi/abs/10.1002/adma.201404317
- Peking University College of Engineering, report on Zhan Xiaowei and collaborators' non-fullerene acceptor work (ITIC, fused-ring acceptor concept and efficiency trajectory): https://www.coe.pku.edu.cn/newsfocus/fast/5455.html
- School of Materials Science and Engineering, Peking University, Zhan Xiaowei faculty page (research, outputs and honors): https://www.mse.pku.edu.cn/info/1223/1251.htm
- Peking University faculty homepage, Zhan Xiaowei (citation and appointment profile): https://faculty.pku.edu.cn/zhanxiaowei
- Chinese Chemical Society, Fellow profile of Zhan Xiaowei (non-fullerene acceptors and the fused-ring acceptor system): https://www.chemsoc.org.cn/member/fellow/6223.html
- Lin Y et al., High-performance fullerene-free polymer solar cells with 6.31% efficiency (IEIC, Energy & Environmental Science, DOI 10.1039/c4ee03424d): https://ty.nstl.gov.cn/paper_detail.html?doi=10.1039%2Fc4ee03424d
- EurekAlert!, Zhan Xiaowei's group develops fused-ring electron acceptor with 3D exciton and charge transport (Adv. Mater. 2020, DOI 10.1002/adma.202000645): https://www.eurekalert.org/news-releases/994409

## 7. Repository structure

- `README.md`: this Chinese abstract.
- `README.en.md`: English version aligned section by section with the Chinese.
- `Topic.lean`: Lean 4 open-problem stub (namespace `NobelDaily`).
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`.
- `lean-toolchain`: pinned Lean 4 toolchain version.
- `.gitignore`: ignores build artifacts and manifest files.
- `CHANGELOG.md`: version changelog (bilingual).

## 8. Honesty boundary

- "Candidate for a prize" is a topic selection based on public research heat, citation influence, existing milestones (papers and materials-system impact) and prior accolades. It is not a Nobel prediction and does not represent an original research conclusion produced by this repository.
- This repository is a review of public sources; it does not rank priority or adjudicate parallel publications, and it does not name any living scholar as a definite laureate. This direction is not listed among recent Clarivate Citation Laureates; the selection rests only on public literature and industrial impact.
- The cloud runtime does not install a Lean toolchain or Mathlib cache; `lake build` passing is not guaranteed. `sorry` only marks an open goal and does not mean a proof is completed.
- This repository does not store or commit any credentials, tokens or passwords.

## 9. License

The content of this repository is released under the Apache-2.0 license.
