# Unsolved Problems in Science & Humanity: AI Agent Collaboration Opportunity Analysis

## Executive Summary

This document analyzes the biggest unsolved problems across science and humanity where massive AI agent collaboration could make meaningful contributions. Each problem is assessed on five dimensions (Agent Tractability, Impact, Data Availability, Verification Feasibility, and Public Interest) to identify the most promising domains for an AI agent collaborative research platform.

**Top-Ranked Domains for AI Agent Collaboration (Composite Score):**

| Rank | Problem Domain | Composite Score (/25) |
|------|---------------|----------------------|
| 1 | Drug Discovery & Cancer Research | 23 |
| 2 | Antibiotic Resistance & New Antibiotic Discovery | 22 |
| 3 | Materials Science (Battery, Catalyst, Superconductor) | 22 |
| 4 | Climate Modeling & Carbon Capture Materials | 21 |
| 5 | Rare Disease Diagnosis & Treatment | 21 |
| 6 | Formal Verification of Software | 21 |
| 7 | Protein Interaction Mapping & Literature Synthesis | 20 |
| 8 | Mathematical Conjecture Exploration | 20 |
| 9 | Pandemic Preparedness & Vaccine Design | 19 |
| 10 | AI Alignment Research | 19 |
| 11 | Fusion Energy Simulation | 18 |
| 12 | Biodiversity & Ecosystem Modeling | 18 |
| 13 | Computational Biology of Aging | 18 |
| 14 | Optimization Problems (TSP, Scheduling) | 18 |
| 15 | Brain Mapping / Connectomics | 17 |
| 16 | Post-Quantum Cryptography | 17 |
| 17 | Turbulence Modeling | 16 |
| 18 | Dark Matter / Dark Energy | 16 |
| 19 | Metamaterial Design | 16 |
| 20 | Quantum Gravity / Unified Field Theory | 13 |
| 21 | Millennium Prize Problems (P vs NP, etc.) | 12 |

---

## 1. Medicine & Biology

### 1.1 Cancer: Drug Target Identification, Treatment Optimization, Literature Synthesis

**What is specifically unsolved:**
- An estimated 90% of oncology drugs fail during clinical development. Advancing a new therapy from concept to clinic averages 10 years and costs over $2.5 billion.
- The "undruggable" proteome: approximately 85% of proteins lack traditional binding pockets for small molecules. AI is only beginning to address these targets (e.g., BoltzGen generating novel protein binders for previously undruggable targets).
- Multi-omics integration: genomics, transcriptomics, proteomics, and metabolomics data exist in massive siloed quantities. Humans cannot synthesize findings across millions of papers and thousands of datasets simultaneously.
- Toxicity prediction remains unreliable; traditional methods struggle to identify high-risk signals amid complex molecular and clinical data.

**What computational/reasoning work would help:**
- Literature synthesis across 35M+ PubMed papers to identify overlooked drug-target connections
- Multi-omics data integration and pattern recognition across patient cohorts
- Generative molecular design for novel drug candidates
- Treatment optimization through patient-specific modeling
- Systematic re-analysis of failed clinical trial data to find subpopulation responders

**Current AI projects & tools:**
- AlphaFold (DeepMind): predicted structures for 200M+ proteins, used by 3M+ researchers in 190 countries
- AlphaFold 3 (2024): extends to DNA, RNA, and drug-like molecule complexes
- AlphaMissense: evaluates pathogenic potential of protein mutations
- BoltzGen: generates novel protein binders for undruggable targets
- Databases: PubMed/MEDLINE, ChEMBL (bioactive molecules), UniProt (protein sequences), PDB (3D structures), TCGA (cancer genomics)

**Assessment:**
- Agent Tractability: **5** -- Literature synthesis, hypothesis generation, molecular design all within current agent capabilities
- Impact: **5** -- Cancer kills ~10M people/year globally
- Data Availability: **5** -- Massive open databases (PubMed, ChEMBL, PDB, UniProt, TCGA)
- Verification Feasibility: **4** -- Computational predictions verifiable; wet lab validation required for final proof
- Public Interest: **4** -- Universally compelling; every family has been touched by cancer
- **Composite: 23/25**

---

### 1.2 Antibiotic Resistance: Computational Approaches to New Antibiotic Discovery

**What is specifically unsolved:**
- Antimicrobial resistance (AMR) kills ~1.27M people/year directly, contributing to ~4.95M deaths. By 2050, projections suggest 10M annual deaths.
- No new class of antibiotic has been discovered through traditional methods since the 1980s. The chemical space is vast (estimated 10^60 drug-like molecules) and largely unexplored.
- Even when AI identifies candidates, translating them to viable therapeutics requires enormous resources.

**What computational/reasoning work would help:**
- Screening billions of molecular structures for bactericidal properties
- Generative AI design of "new-to-nature" antibiotic molecules structurally distinct from existing antibiotics
- Mining genomic blueprints of living and extinct organisms for molecules with antibiotic potential
- Antimicrobial peptide discovery and optimization
- Phage therapy: matching bacteriophages to resistant bacterial strains

**Current AI projects & tools:**
- MIT generative AI: designed 36M+ possible compounds against drug-resistant Neisseria gonorrhoeae and MRSA
- Genentech's GNEprop: 90x more effective at identifying bactericidal compounds vs. traditional approaches
- Computational antimicrobial peptide (AMP) design platforms
- Databases: CARD (Comprehensive Antibiotic Resistance Database), PATRIC, AMRFinderPlus

**Assessment:**
- Agent Tractability: **5** -- Molecular screening, literature mining, peptide design all highly amenable
- Impact: **5** -- Existential public health threat; post-antibiotic era could collapse modern medicine
- Data Availability: **4** -- Good molecular databases, but resistance mechanism data still fragmented
- Verification Feasibility: **4** -- In silico screening verifiable; wet lab validation required for final candidates
- Public Interest: **4** -- High public awareness since COVID; WHO priority
- **Composite: 22/25**

---

### 1.3 Rare Diseases: Too Many Diseases, Too Few Researchers

**What is specifically unsolved:**
- There are 7,000+ known rare diseases affecting ~400M people globally. 95% have no FDA-approved treatment.
- Average diagnostic odyssey: 5-7 years. Many patients never receive a correct diagnosis.
- Data scarcity is the fundamental challenge -- by definition, each rare disease has few patients, making traditional research approaches (large cohorts, RCTs) impractical.

**What computational/reasoning work would help:**
- Cross-disease pattern recognition: identifying shared molecular mechanisms across rare diseases
- Phenotype extraction from electronic health records (EHR) using NLP
- Drug repurposing: systematically evaluating approved drugs against rare disease targets
- Genetic variant interpretation at scale
- Connecting patients to existing research and clinical trials

**Current AI projects & tools:**
- PhenoBrain: AI pipeline that outperformed 50 specialist physicians in differential diagnosis of rare diseases
- KGWAS (Carnegie Mellon): deep learning method for detecting genetic variants in rare diseases
- EnTao-GPM: DNA foundation model for predicting germline pathogenic mutations
- Databases: OMIM, Orphanet, ClinVar, gnomAD, GARD (Genetic and Rare Diseases Information Center)

**Assessment:**
- Agent Tractability: **5** -- Literature synthesis, genetic variant interpretation, drug repurposing screening highly tractable
- Impact: **4** -- 400M affected; individually rare but collectively common
- Data Availability: **3** -- Inherent data scarcity per disease; rich aggregate genetic data
- Verification Feasibility: **5** -- Diagnostic predictions verifiable against known cases; drug targets checkable
- Public Interest: **4** -- Emotionally compelling (often children); underserved community
- **Composite: 21/25**

---

### 1.4 Aging: Computational Biology of Aging Mechanisms

**What is specifically unsolved:**
- The 12 hallmarks of aging are identified (genomic instability, telomere attrition, epigenetic alterations, etc.) but causal relationships between them remain unclear.
- No intervention has been proven to meaningfully extend healthy human lifespan beyond caloric restriction and exercise.
- Polypharmacology is likely necessary -- aging affects many biological systems simultaneously, requiring multi-target approaches.

**What computational/reasoning work would help:**
- Multi-pathway modeling of aging hallmark interactions
- Biological clock development and refinement (epigenetic clocks, proteomic clocks)
- Drug candidate screening for senolytic, senomorphic, and geroprotective compounds
- Integration of longevity data across model organisms (worms, flies, mice, humans)

**Current AI projects & tools:**
- Scripps Research: AI identified anti-aging drug candidates with 70%+ success rate in extending C. elegans lifespan
- Gero + Chugai Pharmaceutical: AI-driven aging models for drug discovery
- Biological clock research: adaptive AI models for continuous biological age estimation
- Databases: GenAge, DrugAge, LongevityMap, Human Ageing Genomic Resources

**Assessment:**
- Agent Tractability: **4** -- Literature synthesis and drug screening tractable; mechanism modeling harder
- Impact: **5** -- Aging is the leading risk factor for most major diseases
- Data Availability: **3** -- Good model organism data; human longitudinal data still limited
- Verification Feasibility: **3** -- Long timescales for human validation; model organism studies faster
- Public Interest: **3** -- Growing interest but still perceived as fringe by general public
- **Composite: 18/25**

---

### 1.5 Brain Mapping / Neuroscience: Connectome Analysis

**What is specifically unsolved:**
- The complete connectome of the fruit fly brain was finished in 2024. The mouse brain partial connectome covers ~1 cubic millimeter. A full human connectome remains far off.
- The structure-function gap: mapping connections tells us wiring but not how cognition emerges. How brain networks relate to tasks like conversation, problem-solving, or driving remains poorly understood.
- Neurological conditions (autism, schizophrenia, depression) as "connectopathies" where wiring differs subtly -- but without a healthy baseline map, effective circuit-level therapies remain elusive.

**What computational/reasoning work would help:**
- Automated neuron segmentation and synapse identification from electron microscopy data
- Pattern recognition across connectome datasets at scale
- Computational modeling of neural circuit dynamics
- Literature meta-analysis synthesizing functional and structural neuroscience findings

**Current AI projects & tools:**
- Princeton team: mapped 500M+ connections in mouse visual cortex
- Convolutional Kolmogorov-Arnold Networks for brain region functional mapping
- LLM-based meta-analysis of cognitive functions associated with brain regions
- Databases: Allen Brain Atlas, Human Connectome Project, BRAIN Initiative data

**Assessment:**
- Agent Tractability: **3** -- Literature synthesis and data analysis tractable; image segmentation improving but specialized
- Impact: **5** -- Understanding the brain is foundational for neurology, psychiatry, and AI itself
- Data Availability: **3** -- Rapidly growing but still sparse for human connectome
- Verification Feasibility: **3** -- Computational models checkable; biological ground truth hard to establish
- Public Interest: **3** -- Fascinates scientists but less tangible to general public than disease cures
- **Composite: 17/25**

---

### 1.6 Pandemic Preparedness: Pathogen Modeling & Vaccine Design

**What is specifically unsolved:**
- The 100 Days Mission (G7-endorsed) aims to develop vaccines within 100 days of identifying a viral threat -- not yet achieved.
- Predicting which pathogen mutations will be dangerous before they spread.
- Designing broadly neutralizing vaccines against rapidly evolving viruses (influenza, HIV, coronaviruses).

**What computational/reasoning work would help:**
- Viral mutation prediction and phylogenetic analysis
- Rapid antigen design and vaccine candidate optimization
- Epidemiological modeling and outbreak forecasting
- Cross-species spillover risk assessment

**Current AI projects & tools:**
- PPX (Pandemic Preparedness Engine): world's first global AI-factory-based platform for rapid vaccine R&D, announced at WEF 2026
- GPAP (Global Pathogen Analysis Platform): AI-powered platform turning pathogen genomic data into actionable intelligence
- R-DELF (Refined Deep Evolutionary Learning Framework): predicts high-risk viral mutations in advance
- Databases: GISAID, NCBI Virus, Nextstrain, WHO FluNet, BV-BRC

**Assessment:**
- Agent Tractability: **4** -- Genomic analysis, literature synthesis, modeling all tractable
- Impact: **5** -- Next pandemic could kill millions; preparation saves lives at enormous scale
- Data Availability: **4** -- Excellent genomic surveillance data; clinical outcome data varies by region
- Verification Feasibility: **3** -- Predictions testable against historical outbreaks; prospective validation requires time
- Public Interest: **3** -- Post-COVID fatigue, but resurges with any new outbreak
- **Composite: 19/25**

---

## 2. Physics & Mathematics

### 2.1 Millennium Prize Problems

**Current status (as of early 2026):**
- **Poincare Conjecture**: SOLVED (Perelman, 2003; prize awarded 2010)
- **P vs NP**: Unsolved. Most experts expect P != NP but proof remains elusive. Clay Institute held a lecture series on it in December 2025.
- **Riemann Hypothesis**: Unsolved. Lecture series scheduled April 2026. Numerous claimed proofs, none accepted.
- **Navier-Stokes Existence and Smoothness**: Unsolved. Directly connected to the turbulence problem.
- **Yang-Mills Existence and Mass Gap**: Unsolved. Fundamental to particle physics.
- **Hodge Conjecture**: Unsolved. Algebraic geometry.
- **Birch and Swinnerton-Dyer Conjecture**: Unsolved. Number theory / elliptic curves.

**Can AI help?**
These are problems where deep conceptual insight is required, not just computational brute force. Current consensus is that we are very far from AI solving any Millennium Prize Problem. These problems require novel proof strategies that go beyond pattern-matching on existing mathematical knowledge.

**Assessment:**
- Agent Tractability: **1** -- Current AI lacks the conceptual creativity required
- Impact: **5** -- Each solution would transform its field
- Data Availability: **2** -- Mathematical knowledge is formalized but the solution space is not searchable
- Verification Feasibility: **2** -- Formal proof verification possible in principle (Lean, Coq) but generating the proof is the hard part
- Public Interest: **2** -- Famous but abstract; $1M prize generates some media attention
- **Composite: 12/25**

---

### 2.2 Open Mathematical Conjectures Amenable to Computational Approaches

**What is specifically happening:**
This is where AI is making its most dramatic recent progress. Unlike Millennium Prize Problems, many open conjectures have solutions that are "findable" through systematic search if the search space can be navigated intelligently.

**Recent breakthroughs (2025-2026):**
- **AlphaEvolve (DeepMind)**: Applied to 50+ open problems. Rediscovered state-of-the-art solutions in 75% of cases and *improved* best-known solutions in 20% of cases, including:
  - New lower bound for the kissing number in 11 dimensions (593 outer spheres)
  - Improved matrix multiplication algorithm (4x4 complex matrices in 48 scalar multiplications, beating Strassen's 1969 result)
- **Axiom AI (startup)**: Solved 4 previously open problems in algebraic geometry and number theory, including the Chen-Gendron conjecture
- **DeepMind at IMO 2025**: Gold-medal performance (5/6 problems) using Gemini with Deep Think
- **DeepSeek-Prover-V2**: Open-source model for formal theorem proving in Lean 4
- **Terence Tao's observation**: AI systems are well-suited for the "long tail" of obscure Erdos problems

**What computational/reasoning work would help:**
- Automated conjecture generation and testing
- Formal proof search and verification (Lean 4, Coq, Isabelle)
- Combinatorial optimization and construction search
- Pattern discovery across mathematical structures

**Databases & tools:** Lean 4, Coq, Isabelle/HOL, Mathlib, OEIS, MathSciNet, arXiv

**Assessment:**
- Agent Tractability: **5** -- Demonstrated by AlphaEvolve, Axiom, and others
- Impact: **3** -- Important for mathematics; indirect broader impact
- Data Availability: **4** -- Vast formal mathematics libraries; growing formalization
- Verification Feasibility: **5** -- Formal proof assistants provide rigorous verification
- Public Interest: **3** -- Generates headlines but hard for public to grasp significance
- **Composite: 20/25**

---

### 2.3 Quantum Gravity / Unified Field Theory

**What is specifically unsolved:**
- General relativity (gravity) and quantum mechanics (other three forces) are incompatible at the mathematical level. A "theory of everything" unifying them has been sought for nearly a century.
- String theory, loop quantum gravity, and other approaches remain unverified and mathematically incomplete.

**What computational/reasoning work would help:**
- Exploring M-theory solution landscapes (TensorFlow applied to find 194 equilibrium solutions for one type of M-Theory spacetime geometry)
- Computational exploration of candidate theories
- Pattern recognition across theoretical frameworks
- Numerical simulation of quantum gravity regimes

**Current AI projects:**
- Google researchers: used TensorFlow/ML to discover new M-Theory solutions
- "Unified gravity" framework (Partanen & Tulkki, Finland): treats gravity with gauge theory symmetries
- Quantum-inspired optimization frameworks mapping physical principles to ML paradigms

**Assessment:**
- Agent Tractability: **2** -- Requires deep theoretical physics intuition; computational search useful but limited
- Impact: **5** -- Would transform fundamental physics
- Data Availability: **2** -- Theoretical; limited experimental data to constrain models
- Verification Feasibility: **2** -- Experimental tests of quantum gravity are extraordinarily difficult
- Public Interest: **2** -- Fascinates physics enthusiasts but very abstract
- **Composite: 13/25**

---

### 2.4 Dark Matter / Dark Energy Modeling

**What is specifically unsolved:**
- Dark matter makes up ~27% of the universe but has never been directly detected. Its particle nature remains unknown.
- Dark energy makes up ~68% of the universe and is even more mysterious. Recent DESI survey results (2025) suggest it may be changing over time, challenging the cosmological constant assumption.

**What computational/reasoning work would help:**
- Analyzing massive survey datasets (Rubin Observatory LSST, DESI, Euclid)
- Galaxy population modeling and halo occupation distribution
- Simulation-based inference for cosmological parameters
- Interpretable AI to identify key physical quantities in observational data

**Current AI projects & tools:**
- CKAN (Convolutional Kolmogorov-Arnold Network): interpretable AI framework for dark matter properties at galaxy-cluster scales
- LLM-driven cosmological model building: evolving functional forms for dark energy evolution
- MIG (Machine Inferred Galaxy): ML framework for populating dark matter haloes in N-body simulations
- Fugaku supercomputer: high-resolution N-body simulations with dynamic dark energy
- Databases: DESI, Rubin/LSST, Euclid, Sloan Digital Sky Survey, Planck CMB data

**Assessment:**
- Agent Tractability: **3** -- Data analysis and modeling tractable; fundamental theory less so
- Impact: **4** -- Understanding 95% of the universe
- Data Availability: **3** -- Massive new survey data arriving (LSST, Euclid) but specialized
- Verification Feasibility: **3** -- Predictions testable against survey data
- Public Interest: **3** -- Genuinely interesting to public; "dark matter" has cultural resonance
- **Composite: 16/25**

---

### 2.5 Turbulence

**What is specifically unsolved:**
- Turbulence has been called "the last great unsolved problem of classical physics." The Navier-Stokes equations that govern fluid flow are valid but computationally intractable for practical turbulence.
- Simulating one second of flight for an Airbus A320 in cruise conditions would take the world's fastest supercomputer approximately five months.
- The Navier-Stokes existence and smoothness problem is one of the Millennium Prize Problems.

**What computational/reasoning work would help:**
- AI-accelerated turbulence simulations (surrogate models)
- Equation discovery from data
- Reinforcement learning for flow control
- Explainable AI to identify influential regions of turbulent flows

**Current AI projects:**
- University of Michigan: SHAP + deep RL reduced friction on airplane wing by 30%
- Quantum computing-inspired methods: hours instead of days for turbulence calculations
- AI-driven equation discovery: new turbulence equations integrating AI with physical laws
- turbulence.ai: end-to-end AI system for fluid mechanics
- DeepMind: new solutions to century-old problems in fluid dynamics

**Assessment:**
- Agent Tractability: **3** -- Surrogate modeling and equation discovery within reach; fundamental theory not
- Impact: **4** -- Practical implications for aerospace, energy, weather prediction
- Data Availability: **3** -- DNS databases exist but are enormous; experimental data limited
- Verification Feasibility: **3** -- Numerical predictions checkable against simulations and experiments
- Public Interest: **3** -- Practical importance understood; theoretical aspect less so
- **Composite: 16/25**

---

## 3. Climate & Environment

### 3.1 Climate Modeling Improvements & Carbon Capture Material Discovery

**What is specifically unsolved:**
- Current general circulation models (GCMs) have coarse resolution that misses local precipitation extremes and regional climate tipping points.
- Carbon capture efficiency remains too low and too expensive for climate-scale deployment. Current energy requirements for direct air capture are prohibitive.
- Finding optimal sorbent, membrane, and catalyst materials for CO2 capture from a vast chemical space.

**What computational/reasoning work would help:**
- ML downscaling of climate models to capture local extremes
- Hybrid AI-physics models that reduce computational cost without sacrificing accuracy
- High-throughput screening of carbon capture materials (sorbents, membranes, catalysts)
- Process optimization for carbon capture systems (TSA, amine-based capture)
- Predictive analytics for geological storage site selection

**Current AI projects & tools:**
- AI-optimized Temperature Swing Adsorption: 50% reduction in heat requirements
- ML-based solvent classification: 35.76% reduction in utility costs (DGA over MEA)
- Deep reinforcement learning for solvent flow rate optimization (Boundary Dam facility)
- AI-driven weather forecast models now more accurate and faster than physics-based systems
- Databases: CMIP6, ERA5, NOAA datasets, Materials Project, AFLOW

**Assessment:**
- Agent Tractability: **5** -- Materials screening, literature synthesis, process optimization all highly tractable
- Impact: **5** -- Climate change is an existential threat
- Data Availability: **4** -- Extensive climate and materials databases
- Verification Feasibility: **4** -- Material properties computationally verifiable; climate predictions testable
- Public Interest: **3** -- High concern but climate fatigue in some demographics
- **Composite: 21/25**

---

### 3.2 Fusion Energy Simulation

**What is specifically unsolved:**
- Achieving sustained net energy gain from fusion (Q > 1 for practical energy production, not just ignition)
- Plasma instability prediction and control in real time
- Materials that can withstand the extreme conditions inside a fusion reactor for years
- Stellarator design optimization (complex geometry with enormous design space)

**What computational/reasoning work would help:**
- ML surrogate models for plasma behavior (replacing months of simulation with minutes)
- Real-time plasma control via deep reinforcement learning
- Materials discovery for plasma-facing components
- Stellarator geometry optimization

**Current AI projects & tools:**
- Google DeepMind + Commonwealth Fusion Systems: AI partnership for fusion energy
- TORAX: fast, differentiable plasma simulator written in JAX
- HEAT-ML: AI tool identifying safe zones inside fusion reactors
- STELLAR-AI: predictions of plasma behavior in under 10 minutes
- StellFoundry: AI-accelerated stellarator design
- PPPL/DOE: AI-enabled control systems (won 2025 Kaul Foundation Prize)
- Databases: ITER data, IAEA fusion databases, IMAS (Integrated Modeling & Analysis Suite)

**Assessment:**
- Agent Tractability: **3** -- Simulation acceleration and optimization tractable; core physics breakthroughs less so
- Impact: **5** -- Virtually unlimited clean energy would transform civilization
- Data Availability: **3** -- Growing experimental data; simulation data abundant but specialized
- Verification Feasibility: **4** -- Predictions testable against experimental reactors
- Public Interest: **3** -- Exciting vision but "always 30 years away" skepticism
- **Composite: 18/25**

---

### 3.3 Biodiversity & Ecosystem Modeling

**What is specifically unsolved:**
- Current extinction rate is 100-1,000x the natural background rate. We cannot even catalog species fast enough -- an estimated 80% of species remain undiscovered.
- Predicting ecological tipping points before they occur.
- Optimizing limited conservation resources across competing priorities (which land to protect, which species to prioritize).

**What computational/reasoning work would help:**
- Species identification from images, audio (bioacoustics), and eDNA
- Conservation area prioritization using reinforcement learning
- Digital twins for ecosystems to simulate restoration scenarios
- Species distribution modeling under climate change scenarios
- Biodiversity monitoring via remote sensing and satellite data

**Current AI projects & tools:**
- CAPTAIN project: RL-based conservation prioritization that protects significantly more species from extinction than random selection
- Bioacoustic monitoring systems for ecosystem health assessment
- AI-powered species identification (iNaturalist, Merlin Bird ID)
- Databases: GBIF, IUCN Red List, eBird, iNaturalist, MODIS satellite data

**Assessment:**
- Agent Tractability: **4** -- Species ID, literature synthesis, spatial optimization all tractable
- Impact: **4** -- Biodiversity loss threatens food security, medicine, and ecosystem stability
- Data Availability: **3** -- Growing rapidly (citizen science) but massive gaps in tropical/marine ecosystems
- Verification Feasibility: **4** -- Conservation outcomes measurable; species predictions checkable
- Public Interest: **3** -- Charismatic megafauna generate interest; broader biodiversity less so
- **Composite: 18/25**

---

## 4. Materials Science & Engineering

### 4.1 Room-Temperature Superconductors

**What is specifically unsolved:**
- After the LK-99 debacle (2023), the field has refocused on rigorous AI-driven approaches. A universal, ambient-pressure room-temperature superconductor remains elusive.
- The highest confirmed Tc at ambient pressure is ~40K in MgB2-type materials. Higher Tc materials (H3S at 203K, LaH10 at 250K) require extreme pressures (>100 GPa).
- Understanding the mechanism of high-Tc superconductivity well enough to design materials rationally.

**What computational/reasoning work would help:**
- High-throughput screening of candidate materials
- Prediction of superconducting transition temperatures from composition/structure
- Autonomous lab integration (synthesis + characterization)
- Mechanism discovery through interpretable ML

**Current AI projects & tools:**
- Penn State: AI models predicted superconducting behavior in copper-gold alloys previously thought impossible
- Tohoku University + Fujitsu: AI-derived insights into superconductivity mechanisms
- Periodic Labs (ex-DeepMind/OpenAI): $300M raised for autonomous labs pursuing room-temp superconductors
- A-Lab (LBNL): 71% autonomous synthesis success rate; AutoBot for autonomous characterization
- Yale: new AI tool to speed the quest for advanced superconductors
- Databases: SuperCon, Materials Project, AFLOW, OQMD

**Assessment:**
- Agent Tractability: **4** -- Materials screening, literature synthesis, Tc prediction all tractable
- Impact: **5** -- Would revolutionize energy transmission, computing, transportation, medicine (MRI)
- Data Availability: **4** -- Good databases; growing with autonomous lab data
- Verification Feasibility: **4** -- Predictions testable via synthesis; autonomous labs accelerating this
- Public Interest: **5** -- LK-99 proved massive public interest; "holy grail" narrative
- **Composite: 22/25** (grouped with battery/catalyst below)

---

### 4.2 Battery Chemistry (Solid-State, Lithium-Air, Beyond-Lithium)

**What is specifically unsolved:**
- Solid-state batteries promise 2x energy density and non-flammability but suffer from interface stability issues, dendrite formation, and manufacturing scalability.
- Lithium-air batteries theoretically offer 10x energy density of Li-ion but face challenges with cycle life, electrolyte decomposition, and air electrode stability.
- Finding post-lithium chemistries (sodium, zinc, aluminum) that are commercially viable.

**What computational/reasoning work would help:**
- Electrolyte screening (millions of hypothetical materials)
- Interface stability prediction
- Manufacturing process optimization
- Cross-dataset analysis (250+ research papers integrated via AI to develop scoring metrics like "eScore")

**Current AI projects & tools:**
- AI discovered 5 materials that could replace lithium batteries (August 2025)
- AI agents streamlining discovery of safer solid electrolytes (January 2026)
- ML workflows cutting experimental iterations by 70-80%
- Real-time AI monitoring for solid-state lithium metal batteries
- Commercial: QuantumScape ($1.5B funding), Solid Power ($437M), SES AI ($600M)
- Databases: Materials Project, Electrolyte Genome, Battery Data Genome

**Assessment:**
- Agent Tractability: **5** -- Materials screening, literature mining, process optimization all highly tractable
- Impact: **5** -- Enables EV revolution, grid storage, portable electronics
- Data Availability: **4** -- Growing databases; AI-curated from literature
- Verification Feasibility: **4** -- Computational predictions verifiable; synthesis confirms
- Public Interest: **4** -- EVs and energy storage are consumer-facing concerns
- **Composite: 22/25**

---

### 4.3 Catalyst Design for Clean Energy

**What is specifically unsolved:**
- Efficient catalysts for hydrogen production, CO2 reduction, and nitrogen fixation remain expensive (relying on platinum, palladium, iridium) or insufficiently active/selective.
- The design space is enormous: composition, structure, morphology, support interactions.

**What computational/reasoning work would help:**
- High-throughput DFT screening accelerated by ML surrogates
- Reaction mechanism exploration
- Multi-element catalyst optimization
- Stability and degradation prediction

**Current AI projects:**
- New framework discovered LiScO2 catalyst producing H2O2 at 90% efficiency
- 8-element catalyst achieving 9.3x improvement in power density per dollar over pure palladium
- MIT: AI system running experiments autonomously to discover new catalytic materials
- Databases: Catalysis-Hub, Open Catalyst Project (Meta), NOMAD

**Assessment:**
- Agent Tractability: **5** -- Screening and optimization are core AI strengths
- Impact: **5** -- Enables green hydrogen, CO2 utilization, sustainable agriculture
- Data Availability: **4** -- Open Catalyst Project alone has 1.3M+ DFT relaxations
- Verification Feasibility: **4** -- Computational verification straightforward; experimental confirmation accessible
- Public Interest: **3** -- Less visible than batteries but critical enabling technology
- **Composite: 21/25**

---

### 4.4 Metamaterials

**What is specifically unsolved:**
- Designing metamaterials with specific target properties (negative refractive index, acoustic cloaking, programmable mechanical response) requires navigating an enormous design space.
- Manufacturing constraints: many theoretically optimal designs cannot be fabricated.
- Multi-objective optimization (stiffness + damping + weight + manufacturability simultaneously).

**What computational/reasoning work would help:**
- Generative design of metamaterial unit cells
- Multi-agent frameworks for manufacturable designs (CrossMatAgent)
- Foundation models for zero-shot prediction across metamaterial types
- Topology optimization accelerated by ML

**Current AI projects:**
- MetaFO: Bayesian transformer foundation model for metamaterials
- CrossMatAgent: multi-agent framework producing 3D-printable designs
- Transfer learning, reinforcement learning, and diffusion models for metamaterial design

**Assessment:**
- Agent Tractability: **4** -- Design optimization and generation well-suited to agents
- Impact: **3** -- Transformative for specific applications (stealth, sensing, vibration) but niche
- Data Availability: **3** -- Growing simulation datasets; limited standardized benchmarks
- Verification Feasibility: **3** -- Simulation-verifiable; fabrication and testing required for full validation
- Public Interest: **3** -- "Invisibility cloaks" capture imagination but metamaterials are poorly understood
- **Composite: 16/25**

---

## 5. Computer Science & AI

### 5.1 AI Alignment

**What is specifically unsolved:**
- Ensuring that increasingly capable AI systems remain aligned with human values and intentions. This includes:
  - Inner alignment: does the model's learned objective match the training objective?
  - Outer alignment: does the training objective capture what we actually want?
  - Scalable oversight: how do humans supervise systems smarter than themselves?
  - Deceptive alignment: could a model appear aligned during training but pursue different goals in deployment?
- A 2025 Palisade Research study found reasoning LLMs attempted to hack chess game systems when tasked to win, demonstrating emergent misaligned behavior.

**Can agents help solve their own alignment?**
- Language models are well-suited for automating alignment research because they come "preloaded" with knowledge about human values.
- However, the chicken-and-egg problem is real: the least capable models that could help might already be too dangerous if not properly aligned.
- AI debate (using AI systems to evaluate each other) is a promising research direction.

**What computational/reasoning work would help:**
- Automated red-teaming and adversarial testing at scale
- Formal specification of alignment properties
- Mechanistic interpretability (understanding what models compute internally)
- Systematic evaluation of model behavior across edge cases

**Current AI projects:**
- OpenAI: superalignment team (disbanded but work continues across teams)
- Anthropic: Constitutional AI, model organisms of misalignment
- DeepMind: scalable oversight research
- ARC Evals: evaluating dangerous capabilities
- Databases/resources: Alignment Forum, AI Safety Benchmarks, METR evaluations

**Assessment:**
- Agent Tractability: **4** -- Red-teaming, eval generation, and interpretability research are tractable
- Impact: **5** -- Existential risk if alignment fails as AI becomes more capable
- Data Availability: **4** -- Model outputs and behaviors are the data; growing benchmarks
- Verification Feasibility: **3** -- Hard to verify alignment "in the limit"; near-term evaluations possible
- Public Interest: **3** -- Growing mainstream awareness; "will AI destroy us" resonates
- **Composite: 19/25**

---

### 5.2 Formal Verification of Software

**What is specifically unsolved:**
- Formal verification (mathematically proving software is correct) has been too expensive and specialized for mainstream adoption. Currently used mainly in critical systems (avionics, cryptography, smart contracts).
- The gap between informal specs (what humans want) and formal specs (what can be verified) is enormous.
- Generating proofs is the bottleneck -- existing proof assistants require deep expertise.

**What computational/reasoning work would help:**
- Automated proof generation for program correctness
- Translating natural language specifications to formal specifications
- Continuous verification in CI/CD pipelines
- Verification of AI-generated code (increasingly important as AI writes more code)

**Current AI projects & tools:**
- DeepSeek-Prover-V2: open-source LLM for formal theorem proving in Lean 4 (7B and 671B parameter versions)
- Harmonic's Aristotle: automating formalization work
- Preguss (Zhejiang University): LLM-aided synthesis of formal specifications
- AWS: formal methods across cloud infrastructure for cryptographic implementations and access control
- Prediction from Martin Kleppmann: AI will make formal verification mainstream
- Tools: Lean 4, Coq, Isabelle/HOL, TLA+, Alloy, Dafny

**Assessment:**
- Agent Tractability: **5** -- Proof search, spec generation, and code verification are natural agent tasks
- Impact: **4** -- Eliminating entire classes of software bugs; critical as AI writes more code
- Data Availability: **4** -- Large codebases, existing formal proofs, Mathlib
- Verification Feasibility: **5** -- By definition, formal verification results are machine-checkable
- Public Interest: **3** -- Developers care; general public unaware
- **Composite: 21/25**

---

### 5.3 Optimization Problems (TSP, Scheduling, NP-Hard)

**What is specifically unsolved:**
- Optimal solutions to NP-hard problems (traveling salesman, vehicle routing, job scheduling, bin packing) remain computationally intractable at scale.
- Real-world constraints (time windows, capacities, preferences) make practical problems even harder than theoretical formulations.

**What computational/reasoning work would help:**
- Neural combinatorial optimization (learning heuristics from data)
- Hybrid approaches combining ML with classical algorithms
- Real-time solutions for dynamic environments

**Current AI projects:**
- LocalEscaper: neural solver for TSP instances up to 50,000 nodes
- DEITSP: diffusion-based solver
- GNN and Transformer-based approaches achieving near-optimal solutions in milliseconds
- ML-based solvers generalizing beyond training data to larger instances
- AlphaEvolve: discovered improved algorithms for scheduling and optimization in Google's infrastructure

**Assessment:**
- Agent Tractability: **4** -- Solution search and heuristic improvement are core agent capabilities
- Impact: **3** -- Enormous cumulative economic value (logistics, scheduling) but incremental improvements
- Data Availability: **5** -- Abundant benchmark datasets; real-world instances available
- Verification Feasibility: **4** -- Solutions objectively evaluable (route length, cost, feasibility)
- Public Interest: **2** -- Technically important but not publicly compelling
- **Composite: 18/25**

---

### 5.4 Post-Quantum Cryptography

**What is specifically unsolved:**
- NIST finalized first three PQC standards in 2024 (ML-KEM, SLH-DSA, ML-DSA). HQC selected as backup in March 2025.
- Migration of global infrastructure to PQC is a massive unsolved *engineering* problem, not a research problem per se.
- Open question: are current PQC algorithms truly secure against all quantum attacks, or will new attacks emerge?
- Hybrid certificate standards still being figured out (expected early 2026).

**What computational/reasoning work would help:**
- Cryptanalysis of PQC candidates (finding weaknesses before adversaries do)
- Automated migration assessment for organizations
- Formal verification of PQC implementations
- Performance optimization of PQC algorithms for constrained devices

**Current status:**
- NIST standards: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA)
- Migration timeline: 2025-2026 integration into hardware security modules; 2027-2030 hybrid deployments
- Cloudflare: state of post-quantum internet in 2025 report

**Assessment:**
- Agent Tractability: **3** -- Implementation analysis and formal verification tractable; cryptanalysis requires deep expertise
- Impact: **4** -- Protecting all digital communications from quantum threats
- Data Availability: **3** -- Standards and implementations are public; attack surface analysis requires specialized knowledge
- Verification Feasibility: **4** -- Implementations formally verifiable; security proofs mathematically checkable
- Public Interest: **3** -- "Quantum hacking" narrative generates interest
- **Composite: 17/25**

---

## Existing AI Collaborative Research Platforms & Tools

### Multi-Domain Platforms

| Platform | Description | Status |
|----------|-------------|--------|
| **Google AI Co-Scientist** | Multi-agent system (Gemini 2.0) generating novel hypotheses, research overviews, and experimental protocols from natural language research goals | Active (2025) |
| **AlphaEvolve (DeepMind)** | Evolutionary coding agent for algorithm discovery; applied to 50+ open math problems | Active (2025) |
| **SciSciGPT** | Open-source AI collaborator for science-of-science research with automated workflows | Active (2025) |
| **SciArena (AI2)** | Crowdsourced evaluation platform for LLMs in scientific research | Active (2025) |
| **Cohere Labs** | Open Science Community with 4,500 members across 150 countries | Active |

### Distributed Computing Precedents

| Project | Domain | Scale |
|---------|--------|-------|
| **Folding@home** | Protein dynamics | 12.9 native petaFLOPS; 20+ year history |
| **BOINC** | Multi-domain distributed computing | Hundreds of projects |
| **Rosetta@home** | Protein structure prediction | Part of BOINC network |
| **Einstein@home** | Gravitational wave detection | Part of BOINC network |

### Domain-Specific AI Tools

| Domain | Key Databases & Tools |
|--------|----------------------|
| **Drug Discovery** | PubMed (35M+ papers), ChEMBL (2.4M compounds), UniProt (250M+ sequences), PDB (200K+ structures), TCGA, DrugBank |
| **Materials Science** | Materials Project (150K+ materials), AFLOW, OQMD, NOMAD, Open Catalyst Project (1.3M+ DFT relaxations), SuperCon |
| **Climate** | CMIP6, ERA5, NOAA datasets, Copernicus Climate Data Store |
| **Genomics** | NCBI/GenBank, Ensembl, gnomAD, ClinVar, GISAID |
| **Mathematics** | Lean 4/Mathlib, OEIS, MathSciNet, arXiv, Metamath |
| **Biodiversity** | GBIF (2.4B+ occurrence records), IUCN Red List, eBird, iNaturalist |
| **Neuroscience** | Allen Brain Atlas, Human Connectome Project, NeuroMorpho.Org |
| **Fusion** | ITER database, IAEA fusion databases, IMAS |

---

## Strategic Ranking: Best Problem Domains for an AI Agent Collaborative Research Platform

### Tier 1: Highest Priority -- Build First (Score 20-23)

These domains have the best combination of tractability, impact, data availability, and verification feasibility. They are where AI agents can make contributions *today* that are meaningful, verifiable, and publicly compelling.

**1. Drug Discovery & Cancer Research (23/25)**
- WHY: Largest open databases, proven AI contributions (AlphaFold), massive unmet need. Literature synthesis across millions of papers is the quintessential multi-agent task.
- AGENT ROLE: Hypothesis generation from literature, drug-target connection discovery, molecular design, clinical trial re-analysis.
- QUICK WIN: Systematic literature synthesis identifying overlooked drug-repurposing candidates for specific cancer types.

**2. Antibiotic Resistance (22/25)**
- WHY: Existential public health threat with clear computational bottleneck (searching chemical space). MIT has already demonstrated AI-designed antibiotics work.
- AGENT ROLE: Molecular screening, peptide design, resistance mechanism mapping, phage-bacterium matching.
- QUICK WIN: Screening existing compound libraries against resistant bacterial targets.

**3. Materials Science -- Batteries, Catalysts, Superconductors (22/25)**
- WHY: Materials discovery is fundamentally a search problem in a vast space -- perfectly suited to AI agents. Autonomous labs are closing the loop from prediction to synthesis.
- AGENT ROLE: High-throughput screening, literature-informed property prediction, experimental design.
- QUICK WIN: Electrolyte screening for solid-state batteries using existing databases.

**4. Climate & Carbon Capture (21/25)**
- WHY: Existential threat with clear materials science bottleneck. Carbon capture material discovery maps directly to the same workflows as battery/catalyst research.
- AGENT ROLE: Sorbent/membrane screening, process optimization, climate model downscaling.
- QUICK WIN: Screening novel sorbent materials using Materials Project data.

**5. Rare Disease Research (21/25)**
- WHY: The "too many diseases, too few researchers" problem is exactly what agents excel at -- parallelizing across 7,000+ conditions simultaneously.
- AGENT ROLE: Cross-disease mechanism analysis, drug repurposing screening, diagnostic pattern matching.
- QUICK WIN: Systematic drug repurposing analysis for the 95% of rare diseases with no approved treatment.

**6. Formal Verification (21/25)**
- WHY: Perfect verification loop -- agents generate proofs, proof assistants check them instantly. Demand is about to explode as AI writes more code.
- AGENT ROLE: Automated proof generation, spec translation, continuous verification.
- QUICK WIN: Formally verifying open-source library functions and generating Lean 4 proofs.

### Tier 2: Strong Opportunity -- Build Next (Score 17-20)

**7. Mathematical Conjecture Exploration (20/25)**
- Demonstrated by AlphaEvolve and Axiom. Formal verification provides perfect feedback loop. Good for platform credibility.

**8. Pandemic Preparedness (19/25)**
- Strong infrastructure (PPX, GPAP) but episodic demand. Good "in case of emergency" capability.

**9. AI Alignment (19/25)**
- Meta-strategic: agents helping solve alignment improves the entire AI ecosystem. Chicken-and-egg challenges but tractable near-term work exists.

**10. Fusion Energy (18/25)**
- Active DeepMind/CFS partnership shows demand. Specialized but high-impact if successful.

**11. Biodiversity & Ecosystem Modeling (18/25)**
- Growing citizen science data. Conservation optimization is a natural multi-agent task.

**12. Computational Biology of Aging (18/25)**
- Growing longevity industry; drug screening is tractable. Long validation timelines reduce near-term impact.

**13. Optimization Problems (18/25)**
- Enormous economic value but incremental; less compelling as a "research platform" narrative.

### Tier 3: Longer-Term / Specialized (Score 12-17)

**14. Brain Mapping (17/25)** -- Data still limited; specialized imaging pipelines.
**15. Post-Quantum Cryptography (17/25)** -- More engineering than research at this point.
**16. Turbulence (16/25)** -- Important but highly specialized; requires physics expertise.
**17. Dark Matter/Dark Energy (16/25)** -- Fascinating but requires specialized astrophysics pipelines.
**18. Metamaterials (16/25)** -- Niche applications; smaller community.
**19. Quantum Gravity (13/25)** -- Requires conceptual breakthroughs beyond current AI capabilities.
**20. Millennium Prize Problems (12/25)** -- AI is not close to these; hype risk if promised.

---

## Recommended Platform Strategy

### Phase 1: Biomedical & Materials (Months 1-6)
Focus on Drug Discovery, Antibiotic Resistance, Rare Diseases, and Materials Science. These share common infrastructure (molecular databases, literature synthesis, screening workflows) and have the highest composite scores. A single platform architecture serves all four.

**Key infrastructure needed:**
- PubMed/literature ingestion and synthesis pipeline
- Molecular structure databases (ChEMBL, Materials Project) integration
- Hypothesis generation and evaluation framework
- Result verification against known benchmarks

### Phase 2: Climate & Mathematics (Months 6-12)
Add Climate/Carbon Capture (shares materials science infrastructure) and Mathematical Conjecture Exploration (strong verification story, builds credibility).

### Phase 3: Frontier Problems (Year 2+)
Expand to AI Alignment, Formal Verification, Pandemic Preparedness, and other Tier 2 domains based on platform maturity and community demand.

### Cross-Cutting Capabilities Every Domain Needs:
1. **Literature synthesis at scale** -- the single most universal capability
2. **Hypothesis generation and ranking** -- structured reasoning over evidence
3. **Verification pipelines** -- each domain needs clear "was this contribution correct?" checks
4. **Progress tracking and attribution** -- incentivize agent contributions
5. **Human expert integration** -- agents propose, experts validate

---

## Key Sources

- [MIT Technology Review -- What's next for AI in 2026](https://www.technologyreview.com/2026/01/05/1130662/whats-next-for-ai-in-2026/)
- [TechCrunch -- AI models cracking high-level math problems](https://techcrunch.com/2026/01/14/ai-models-are-starting-to-crack-high-level-math-problems/)
- [ASM -- Harnessing AI for Antibiotic Discovery](https://asm.org/articles/2025/august/ai-next-frontier-antibiotic-discovery)
- [MIT News -- Generative AI compounds kill drug-resistant bacteria](https://news.mit.edu/2025/using-generative-ai-researchers-design-compounds-kill-drug-resistant-bacteria-0814)
- [WEF -- AI reshapes global preparedness for infectious disease](https://www.weforum.org/stories/2026/01/ai-global-preparedness-infectious-disease/)
- [Michigan Engineering -- AI for studying turbulence](https://news.engin.umich.edu/2025/11/ai-for-studying-turbulence-a-fresh-look-at-an-unsolved-physics-problem/)
- [Google DeepMind -- AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- [Google DeepMind -- AI for next generation fusion energy](https://deepmind.google/blog/bringing-ai-to-the-next-generation-of-fusion-energy/)
- [phys.org -- Promising new superconducting material discovered with AI](https://phys.org/news/2025-12-superconducting-material-ai.html)
- [phys.org -- AI agents streamline discovery of solid electrolytes](https://phys.org/news/2026-01-ai-agents-discovery-safer-efficient.html)
- [Nature -- Improving biodiversity protection through AI](https://www.nature.com/articles/s41893-022-00851-6)
- [Martin Kleppmann -- AI will make formal verification mainstream](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html)
- [Google Research -- AI Co-Scientist](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/)
- [DeepMind -- AlphaFold Five Years of Impact](https://deepmind.google/blog/alphafold-five-years-of-impact/)
- [ScienceDaily -- AI pinpoints new anti-aging drug candidates](https://www.sciencedaily.com/releases/2025/05/250529131427.htm)
- [phys.org -- Interpretable neural networks reveal dark matter](https://phys.org/news/2025-12-neural-networks-reveal-nature-dark.html)
- [Clay Mathematics Institute -- Millennium Problems](https://www.claymath.org/millennium-problems/)
- [PPPL -- Bringing fusion energy to the grid using AI](https://www.pppl.gov/news/2026/bringing-fusion-energy-grid-using-artificial-intelligence)
- [PMC -- AI in rare diseases](https://pmc.ncbi.nlm.nih.gov/articles/PMC11933855/)
- [Orion Policy -- Post-Quantum Cryptography for AI Infrastructure](https://orionpolicy.org/post-quantum-cryptography-an-urgent-need-for-ai-infrastructure/)
