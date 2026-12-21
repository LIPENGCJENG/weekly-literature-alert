# Weekly Literature Alert

Report date: 2026-12-21

This run found 131 candidate papers and recommends 8 high-priority papers after filtering.

## 1. Homogeneous Low-Content Gallium Filler-Modified Composite Polymer Electrolytes via Spray Drying for High-Performance Solid-State Batteries

**Authors**: Liu J.
**Journal/Platform**: ACS Applied Materials and Interfaces
**SCI Impact Factor / JCR Quartile**: 8 / Q1(EasyScholar)
**Publication Date**: 2026-12-16
**DOI**: [https://doi.org/10.1021/acsami.6c21121](https://doi.org/10.1021/acsami.6c21121)
**Relevance Score**: 5.07/10

### 1. What problem is it really trying to solve?

Solid-state electrolytes (SSEs) for high-energy lithium metal solid-state batteries are fundamentally hindered by poor electrode-electrolyte interfacial compatibility and lithium (Li) dendrite penetration. Although composite polymer electrolytes (CPEs) combine flexible polymers with inorganic fillers to address these issues, they suffer from poor organic-inorganic interfacial synergy, performance trade-offs that typically require excessive filler loadings, and severe filler agglomeration/inhomogeneous dispersion. In particular, while liquid metal fillers such as gallium (Ga) offer flexibility, improved interfacial contact, and dendrite suppression, their high density and high surface tension cause severe spontaneous local agglomeration and potential internal short-circuiting during conventional fabrication methods like tape casting.

### 2. What contribution does it claim?

The paper introduces a scalable spray-drying (coupled with hot-pressing densification) strategy to fabricate homogeneous, low-filler-content CPEs using a PVDF/LiTFSI polymer matrix and 5-15 wt % liquid metal Ga nanodroplets (optimally 10 wt %, denoted PG10). This process creates a unique self-confining microstructure within the polymer matrix that inhibits the spontaneous agglomeration and electromigration of Ga nanodroplets without requiring high filler loadings or surfactants, thereby eliminating local heterogeneity and maximizing organic-inorganic synergistic effects. Additionally, by systematically comparing spray-dried PG membranes against tape-cast PVDF-Ga and spray-dried solid Ga2O3-filled (PGO) control membranes, the work clarifies the advantages of spray-drying homogeneity and isolates the active role of liquid Ga cores versus their surface Ga2O3 shells in ion transport and dendrite suppression.

### 3. What are its main conclusions?

Spray drying effectively suppresses Ga nanodroplet agglomeration up to 10 wt % loading (whereas slight agglomeration and degraded thermal/mechanical stability emerge at 15 wt %), producing much better dispersion and ionic transport than conventional tape casting. Incorporating Ga fillers reduces PVDF crystallinity, promotes the polar beta-PVDF phase, and delivers balanced mechanical reinforcement at 10 wt % (176.7 MPa elastic modulus and 19.6 MPa yield strength for PG10). Compared to rigid Ga2O3 fillers that only provide mechanical blocking and still fail by dendrite-induced short-circuiting, liquid Ga nanodroplets provide superior interfacial compatibility with PVDF (aiding TFSI- anion immobilization) and chemically neutralize advancing Li dendrites by spontaneously forming harmless spherical Li-Ga alloy structures. As a result, at 25 °C the optimized PG10 electrolyte achieves an ionic conductivity of 0.58 mS cm-1 (activation energy of 0.201 eV), a Li+ transference number of 0.53, an electrochemical stability window of 5.02 V, and a critical current density of 4.1 mA cm-2. In cell evaluations, Li|PG10|Li symmetric cells cycle stably without short-circuiting for over 4000 h at 0.1 mA cm-2/0.1 mAh cm-2, 700 h at 0.5 mA cm-2/0.5 mAh cm-2, and over 350 h at 1 mA cm-2/1 mAh cm-2, while Li|PG10|LFP full cells demonstrate strong rate reversibility (recovering 95% capacity when returning from 5 C to 1 C) and retain 80.0% capacity after 894 cycles at 2 C with a Coulombic efficiency of 99.95 ± 0.70%, confirming the promise of homogeneous, low-filler-content Ga-modified CPEs for high-performance solid-state batteries.

## 2. Developing an interaction model for solid polymer electrolyte/Li metal interfaces: LiTFSI-PEO as a case study

**Authors**: Torres V.
**Journal/Platform**: Electrochimica Acta
**SCI Impact Factor / JCR Quartile**: 5.8 / Q2(EasyScholar)
**Publication Date**: 2026-12-20
**DOI**: [https://doi.org/10.1016/j.electacta.2026.150036](https://doi.org/10.1016/j.electacta.2026.150036)
**Relevance Score**: 4.96/10

### 1. What problem is it really trying to solve?

Classical molecular dynamics (MD) simulations of soft–hard matter interfaces between solid polymer electrolytes (SPEs, such as PEO/LiTFSI) and lithium metal anodes rely heavily on the accuracy of atomistic force fields, yet standard soft-matter force fields (e.g., OPLS-AA) typically estimate electrolyte–Li metal cross-term interactions using generic Lennard-Jones (LJ) geometric combination rules. As observed in the authors' prior work, these generic combination rules fail to capture the specific chemical interactions at the metallic Li surface, leading to an overestimation of short-range interfacial structural ordering, artificial confinement of [Li]+ ions, excessively long coordination residence times, and artificially slowed ionic dynamics.

### 2. What contribution does it claim?

The paper develops a system-specific parameterization methodology for non-bonded cross-term interactions between SPE components ([Li]+, [TFSI]-, and PEO represented by diethyl ether) and a metallic Li(100) surface. By performing counterpoise-corrected DFT (M06-2X/TZVP) rigid potential energy scans as a physically motivated starting point—subsequently refined empirically to prevent unphysical ion penetration into the Li slab—the authors fit the electrolyte–metal interactions to a Morse potential (which outperformed LJ and Buckingham forms) and incorporate it into a scaled-charge (0.8e) OPLS-AA MD framework. Through a detailed comparative MD study against the conventional LJ combination-rule model, the study provides a more reliable atomistic framework for probing interfacial structure–dynamics relationships and a transferable methodological basis for future simulations of polymer-based solid-state battery interfaces.

### 3. What are its main conclusions?

The authors conclude that the parameterization of electrolyte–metal interactions critically governs the predicted interfacial organization, local coordination environment, and ion dynamics of PEO/LiTFSI–Li metal systems, with improvements driven primarily by system-specific DFT-guided parameterization rather than the potential functional form alone. Compared with the generic LJ combination-rule model (which yields a PEO- and [TFSI]--enriched double-layer-like structure), the parametrized Morse model predicts a more compact, ion-rich interfacial region dominated by [Li]+ and [TFSI]-, qualitatively aligning with experimental evidence of strong ionic participation in interfacial degradation and SEI formation. Near the Li surface, the Morse model causes substantial restructuring of the [Li]+ solvation shell—reducing PEO ether-oxygen coordination (from ~6 in the bulk-like region to ~2.5 at the interface, with exclusive PEO coordination dropping to 35% vs. 55.6% in the LJ model) while increasing [TFSI]- involvement (reaching 51% mixed PEO–[TFSI]- coordination). Dynamically, the Morse parameterization removes the artificial [Li]+ confinement seen in the LJ model, producing nanosecond-scale coordination lifetimes consistent with the literature dynamic-cage picture and markedly higher self-diffusion coefficients for all species while preserving the experimental qualitative ordering (D_Li+ < D_TFSI-) and reduced interfacial mobility relative to the bulk-like region. Finally, the authors note that explicit image-charge polarization, extended periodic surface effects, charge transfer, and SEI chemistry remain outside the current non-polarizable model and warrant further investigation to establish transferability beyond Li/PEO-LiTFSI.

## 3. Synergistic CNC/Oxygen-Vacancy TiO2 Fillers Enable Fast Li+ Transport in Solid-State Composite Polymer Electrolytes

**Authors**: Cong Y.
**Journal/Platform**: Industrial and Engineering Chemistry Research
**SCI Impact Factor / JCR Quartile**: 4.1 / Q2(EasyScholar)
**Publication Date**: 2026-12-16
**DOI**: [https://doi.org/10.1021/acs.iecr.6c04201](https://doi.org/10.1021/acs.iecr.6c04201)
**Relevance Score**: 4.87/10

### 1. What problem is it really trying to solve?

Practical deployment of poly(ethylene oxide) (PEO)-based solid-state composite polymer electrolytes (CPEs) for lithium-metal batteries is hindered by an insufficient and unevenly distributed supply of mobile Li+ ions. High polymer crystallinity, limited lithium-salt (LiTFSI) dissociation with mobile TFSI- anions, and nanoparticle filler agglomeration impede continuous ion-conduction pathways, resulting in low ionic conductivity, low Li+ transference numbers, uneven Li+ deposition, dendrite-induced short circuits, and poor long-term cycling durability.

### 2. What contribution does it claim?

The authors design a PEO-based composite polymer electrolyte (PEO/COT) incorporating a synergistic dual-filler system of rod-shaped cellulose nanocrystals (CNCs) and oxygen-vacancy-rich titanium dioxide (ov-TiO2). They demonstrate a complementary three-part mechanism: (1) rod-shaped CNCs and ov-TiO2 disrupt ordered PEO chain stacking to reduce crystallinity and lower the Li+ transport barrier; (2) abundant oxygen vacancies on ov-TiO2 coordinate with and immobilize TFSI- anions, promoting LiTFSI dissociation to increase free Li+ concentration; and (3) surface -OSO3- and -OH groups on CNCs strongly coordinate with and anchor ov-TiO2, suppressing filler agglomeration to form uniform, continuous ion percolation channels. This establishes a defect-engineering and inter-filler coordination strategy for developing high-performance solid-state polymer electrolytes.

### 3. What are its main conclusions?

The synergistic incorporation of CNCs and ov-TiO2 into PEO substantially improves Li+ transport kinetics and interfacial stability. The optimized PEO/COT electrolyte achieves an ionic conductivity of 1.46 x 10^-4 S cm^-1 with a low activation energy of approximately 0.31 eV at 30 °C, and a Li+ transference number of 0.54 at 60 °C—outperforming PEO/ov-TiO2 (0.43) and PEO/TiO2 (0.18). By enabling uniform Li+ deposition and forming a mechanically robust, ion-conductive SEI enriched with Li2S, LiF, and Li3N that suppresses lithium dendrites, PEO/COT supports over 2000 h of stable Li||Li symmetric cycling at 0.1 mA cm^-2. In Li||LiFePO4 solid-state full cells at 60 °C, it delivers a first-cycle discharge capacity of 162.1 mAh g^-1 and endures nearly 1200 cycles at 1 C with 62% capacity retention, markedly exceeding PEO/TiO2 and PEO/ov-TiO2 cells (which decay sharply after 250 and 650 cycles, respectively). Overall, combining defect-engineered inorganic fillers with functional dispersing scaffolds provides a simple and effective pathway toward durable all-solid-state lithium-metal batteries.

## 4. Quaternized Tröger’s Base Polymer Enables Synergistic Cation–Anion Regulation in Solid Polymer Electrolytes for Stable Lithium Metal Batteries

**Authors**: Wei Y.
**Journal/Platform**: Industrial and Engineering Chemistry Research
**SCI Impact Factor / JCR Quartile**: 4.1 / Q2(EasyScholar)
**Publication Date**: 2026-12-16
**DOI**: [https://doi.org/10.1021/acs.iecr.6c04331](https://doi.org/10.1021/acs.iecr.6c04331)
**Relevance Score**: 4.87/10

### 1. What problem is it really trying to solve?

Practical application of poly(ethylene oxide) (PEO)-based solid polymer electrolytes (SPEs) in solid-state lithium metal batteries is constrained by sluggish Li+ transport, low ionic conductivity, low Li+ transference numbers, narrow electrochemical stability windows, and unstable lithium/electrolyte interfaces. Specifically, strong coordination between Li+ and the ether oxygen atoms of PEO restricts polymer segmental mobility and favors crystallinity, while strong Coulombic attraction between Li+ and TFSI- counteranions promotes ion-pair and aggregate formation that reduces the concentration of mobile Li+ and induces concentration polarization. Furthermore, nonuniform Li+ flux at the electrode/electrolyte interface drives uncontrolled lithium dendrite growth, electrolyte decomposition, rising interfacial resistance, premature internal short circuits, and rapid capacity fading, making it difficult to simultaneously achieve efficient anion immobilization, high Li+ conductivity, a high Li+ transference number, and interfacial stability in SPEs.

### 2. What contribution does it claim?

The study synthesizes a multifunctional quaternized Tröger's base polymer (QTBP) via acid-catalyzed condensation and subsequent quaternization (reaching a 49.3% degree of quaternization) and introduces it as an ion-regulating filler into a PEO/LiTFSI matrix to fabricate an advanced solid polymer electrolyte (QTBP-SPE). It claims a molecular synergistic cation–anion regulation strategy in which QTBP's nitrogen-containing coordination sites competitively coordinate with Li+ and directly participate in the primary Li+ solvation shell to weaken Li+–PEO and Li+–TFSI- interactions, while its positively charged quaternary ammonium groups serve as anion-receptor sites to electrostatically immobilize TFSI- anions, thereby promoting LiTFSI dissociation and homogenizing Li+ flux. Simultaneously, QTBP's rigid, oxidation-resistant aromatic framework disrupts ordered PEO chain packing to enlarge the amorphous phase and expand high-voltage oxidative stability. By pairing experimental electrochemical and structural characterization with DFT calculations and molecular dynamics simulations, the authors elucidate this dual ion-regulation mechanism and validate its effectiveness in Li-symmetric cells, LiFePO4 coin cells, and abuse-tested pouch cells.

### 3. What are its main conclusions?

Incorporating QTBP inhibits PEO crystallization, lowers the Li+ migration activation energy from 0.28 to 0.26 eV, and reconstructs the Li+ coordination environment—as verified by molecular dynamics simulations showing direct Li–N(QTBP) coordination (coordination number of 0.53), decreased Li–O(PEO), Li–O(TFSI), and Li–N(TFSI) coordination numbers, and accelerated Li+ diffusion—while DFT confirms strong TFSI- binding (up to -5.60 eV at quaternary ammonium sites) and high intrinsic oxidation resistance (HOMO energy of -9.36 eV). As a result, QTBP-SPE achieves an ionic conductivity of 7.83 × 10^-5 S cm^-1 at 60 °C (nearly three times the 2.82 × 10^-5 S cm^-1 of the reference PEO/LiTFSI SPE), an elevated Li+ transference number of 0.57 (versus 0.43 for the reference), and an electrochemical stability window extended to 6.0 V vs. Li/Li+. Because it homogenizes Li+ flux, QTBP-SPE enables dense, dendrite-free lithium deposition and stable Li plating/stripping for over 1400 h in Li|QTBP-SPE|Li symmetric cells at 0.1 mA cm^-2 and 0.1 mAh cm^-2 (60 °C), compared with short-circuiting after about 115 h for the reference electrolyte. In full-cell evaluations at 60 °C, Li|QTBP-SPE|LiFePO4 cells exhibit strong rate capability (169.6 to 130.2 mAh g^-1 from 0.1 to 1.0 C) and retain 71.9% and 85.4% of their initial capacity after 600 cycles at 0.2 C and 0.5 C, respectively, while Li|QTBP-SPE|LiFePO4 pouch cells cycle stably over 100 cycles and keep powering an LED after folding, recovery, and cutting without short-circuiting or thermal runaway. The authors conclude that QTBP-enabled synergistic cation–anion regulation provides an effective molecular design strategy for high-performance, mechanically robust, and intrinsically safe all-solid-state lithium metal batteries, while noting that optimizing QTBP loading, clarifying iodide counterion effects, and directly characterizing SEI and CEI compositions warrant further investigation.

## 5. Accelerating interphase ionic mobility through establishing hierarchical active sites in multilayered LLTO/PVDF composite electrolytes

**Authors**: Chenxuan Li, Rui Tian, Junzhe Zhang, Feng Chen, Xiping Lei, Linyuan Pei et al.
**Journal/Platform**: Journal of Power Sources
**SCI Impact Factor / JCR Quartile**: 8.6 / Q1(EasyScholar)
**Publication Date**: 2026-12-20
**DOI**: [https://doi.org/10.1016/j.jpowsour.2026.242274](https://doi.org/10.1016/j.jpowsour.2026.242274)
**Relevance Score**: 2.76/10

### 1. What problem is it really trying to solve?

The abstract and full text of this paper (DOI: 10.1016/j.jpowsour.2026.242274) could not be accessed or retrieved via web search or direct browsing, so the authors' exact problem statement cannot be verified. Based solely on the provided title, it appears to address limited interphase ionic mobility in LLTO/PVDF composite electrolytes.

### 2. What contribution does it claim?

The specific contributions claimed by the authors cannot be verified because the paper's abstract and full text are inaccessible. Based solely on the title, the work appears to propose constructing hierarchical active sites within a multilayered LLTO/PVDF composite electrolyte to accelerate interphase ionic mobility.

### 3. What are its main conclusions?

The paper's main conclusions, experimental results, and quantitative findings cannot be determined because the abstract and full text are not publicly accessible or indexed.

## 6. Synergistic regulation of solvation structure and interfacial chemistry by LiDFP/Li3OCl for high-performance peo-based composite solid electrolytes

**Authors**: Wang Q.
**Journal/Platform**: Electrochimica Acta
**SCI Impact Factor / JCR Quartile**: 5.8 / Q2(EasyScholar)
**Publication Date**: 2026-12-20
**DOI**: [https://doi.org/10.1016/j.electacta.2026.150022](https://doi.org/10.1016/j.electacta.2026.150022)
**Relevance Score**: 2.62/10

### 1. What problem is it really trying to solve?

Neither the abstract nor the full text of this paywalled Electrochimica Acta article (Vol. 580, Dec 2026, by Qiujun Wang et al.) is publicly accessible through web search or direct browsing. Based solely on the title, the paper aims to address performance limitations in poly(ethylene oxide) (PEO)-based composite solid electrolytes related to unfavorable Li+ solvation structure and interfacial chemistry, though the exact problem formulation and specific failure modes emphasized by the authors cannot be confirmed without access to the paper.

### 2. What contribution does it claim?

Because the article's abstract and full text are behind a paywall and not indexed in publicly accessible repositories, the specific methodological details and claimed contributions cannot be verified [5.1]. Judging strictly from the title, the claimed contribution centers on introducing a LiDFP/Li3OCl combination into PEO-based composite solid electrolytes to synergistically regulate both the solvation structure and interfacial chemistry to achieve high electrochemical performance.

### 3. What are its main conclusions?

The main conclusions and quantitative experimental results (such as ionic conductivity, Li+ transference number, interfacial stability, symmetric-cell lifespan, or full-cell cycling metrics) cannot be verified because the abstract and full text of DOI 10.1016/j.electacta.2026.150022 are not publicly available. Access to the full text or abstract on ScienceDirect is required to state the authors' conclusions accurately.

## 7. In-situ triggered LiF-rich interphase for stable PVDF-HFP composite solid electrolyte in all-solid-state Li metal batteries

**Authors**: Tuo W.
**Journal/Platform**: Electrochimica Acta
**SCI Impact Factor / JCR Quartile**: 5.8 / Q2(EasyScholar)
**Publication Date**: 2026-12-20
**DOI**: [https://doi.org/10.1016/j.electacta.2026.150024](https://doi.org/10.1016/j.electacta.2026.150024)
**Relevance Score**: 2.62/10

### 1. What problem is it really trying to solve?

Based solely on the title and publicly available bibliographic metadata for Wenyu Tuo, Xiaoqin Yan, et al. (Electrochimica Acta, Vol. 580, 150024, 2026), the paper targets interfacial and electrolyte instability issues in PVDF-HFP-based composite solid electrolytes used in all-solid-state lithium metal batteries. However, the specific problem statement and exact degradation mechanisms analyzed by the authors cannot be verified because the full text and abstract are behind a paywall and not publicly indexed.

### 2. What contribution does it claim?

From the title alone, the paper centers on an in-situ triggered LiF-rich interphase strategy to stabilize a PVDF-HFP composite solid electrolyte for all-solid-state Li metal batteries. Because neither the abstract nor the full text of DOI 10.1016/j.electacta.2026.150024 is publicly accessible, the specific chemical design, triggering agent or filler, synthesis method, and exact claimed contributions cannot be verified.

### 3. What are its main conclusions?

The paper's main conclusions, mechanistic findings, and quantitative electrochemical performance metrics cannot be verified or reported because the article (DOI: 10.1016/j.electacta.2026.150024) is behind a paywall and only its bibliographic metadata is publicly available online.

## 8. PVDF-Mediated Interfacial Coupling Enables Ultrahigh-Ceramic Polymer-in-Ceramic Electrolytes for Solid-State Lithium Batteries

**Authors**: Chen J.
**Journal/Platform**: Industrial and Engineering Chemistry Research
**SCI Impact Factor / JCR Quartile**: 4.1 / Q2(EasyScholar)
**Publication Date**: 2026-12-16
**DOI**: [https://doi.org/10.1021/acs.iecr.6c04957](https://doi.org/10.1021/acs.iecr.6c04957)
**Relevance Score**: 2.54/10

### 1. What problem is it really trying to solve?

While incorporating ultrahigh ceramic filler loadings into polymer-in-ceramic (PIC) composite solid electrolytes (such as PEO-LLZTO) is desirable to boost mechanical strength, dendrite suppression, and ionic conductivity, high ceramic contents trigger two coupled failure bottlenecks. First, severe surface energy mismatch between inorganic LLZTO particles and the PEO polymer matrix causes particle agglomeration, interfacial voids, discontinuous Li+ transport pathways, and film-forming defects or severe cracking during drying at high loadings (especially 80 wt %), whereas conventional filler-coating methods are mostly restricted to low-to-moderate loadings (<40 wt %). Second, high ceramic loadings reduce the PEO fraction and introduce interfacial porosity that traps more residual N,N-dimethylformamide (DMF) solvent; because DMF coordinates strongly with Li+, it co-migrates to the lithium metal anode during cycling, causing continuous parasitic side reactions (such as insulating Li2CO3 formation), rising polarization, and prematurely shortened cell lifetimes.

### 2. What contribution does it claim?

The paper introduces an in situ PVDF surface-coating strategy on LLZTO particles (PVDF@LLZTO) to mediate interfacial coupling in PEO-based PIC electrolytes. Exploiting LLZTO's naturally alkaline surface microenvironment (from surface LiOH/Li2CO3 species and Lewis-basic La-DMF interactions), PVDF undergoes localized in situ dehydrofluorination and an alpha-to-beta phase transition, forming a uniform (~3 nm), strongly adhesive, LiF-containing amorphous PVDF interphase on LLZTO. This polar interlayer bridges the LLZTO-PEO surface energy mismatch via dipole-dipole interactions and hydrogen bonding with PEO (strengthening interfacial binding energy by 0.71 eV), breaking the traditional trade-off between ultrahigh ceramic loading and film processability/ionic conductivity to enable defect-free flexible membranes up to 80 wt % ceramic. Furthermore, unlike prior coating strategies focused mainly on dispersion, the PVDF interlayer actively regulates Li+ solvation by preferentially anchoring residual DMF, dismantling/weakening Li+-DMF coordination, and promoting Li+-PEO coordination, thereby suppressing solvent-induced parasitic reactions at the lithium metal anode.

### 3. What are its main conclusions?

In situ PVDF-mediated interfacial coupling simultaneously resolves structural incompatibility and residual-solvent-driven interfacial degradation in ultrahigh-ceramic PIC electrolytes. Defect-free, flexible, and shape-recovering PEO-PVDF@LLZTO membranes can be fabricated with up to 80 wt % LLZTO. At the optimized 70 wt % ceramic loading, PVDF modification nearly doubles Young's modulus, increases hardness from 3.31 to 5.86 MPa, delivers an ionic conductivity of 4.38 x 10^-4 S cm^-1 at 30 °C (nearly three times that of unmodified PEO-LLZTO), lowers Li+ migration activation energy from 0.36 to 0.26 eV, raises the Li+ transference number from 0.19 to 0.29, and shifts the oxidation onset potential from 3.9 to 4.7 V. Because DMF-driven parasitic reactions and dendrite growth are suppressed, Li||Li symmetric cells cycle stably for over 400 h at 0.05 mA cm^-2 (and 200 h at 0.1 mA cm^-2) at 30 °C, while LiFePO4||Li cells achieve 95.5% capacity retention over 200 cycles at 0.2 C (with >99% average Coulombic efficiency) and improved rate capability (143.7 mAh g^-1 at 0.5 C and 129.4 mAh g^-1 at 1 C, though capacity drops markedly at 2 C). Even at 80 wt % ceramic loading, LiFePO4||Li cells deliver 152.2 mAh g^-1 initially and retain 91% capacity after 100 cycles at 0.1 C and 30 °C, demonstrating a viable interfacial-engineering route for mechanically robust and electrochemically reliable solid-state lithium metal batteries.

## Run Report

**Search window**: 2026-11-21 to 2026-12-21
**Raw search results**: 131
**After deduplication**: 131
**Not previously pushed**: 115
**Recommended in this run**: 8

| Database | API status | Results | Notes |
| --- | --- | ---: | --- |
| OpenAlex | Success | 54 | API called successfully，26 successful request(s) |
| Crossref | Success | 45 | API called successfully，26 successful request(s) |
| Semantic Scholar | Partial success | 0 | API called，20 successful request(s)，6 failed request(s) |
| Elsevier Scopus | Success | 32 | API called successfully，26 successful request(s) |


**Journal metrics lookup**: Success; queried 89 journals, matched 85 papers. API called，89 successful request(s)，0 failed request(s)；85 paper(s) matched impact factors

**DOI webpage reading**: requested for 8 papers; API-confirmed retrieval for 4; 4 unconfirmed. Retrieval does not guarantee full-text access.

**Gemini API usage**: Success; attempted 8 papers, 8 succeeded, 0 failed, 0 used rule-based fallback; 8 HTTP requests, 0 rate-limit responses. Gemini enabled; successfully analyzed 8 final recommended papers; 8 HTTP requests, 0 rate-limit responses
