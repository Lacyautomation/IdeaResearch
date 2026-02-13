# AI Agent Collaborative Research Platform: Design Document

## Research Date: February 2026
## Codename: NEXUS -- Networked Exploration by Unified Systems

---

## EXECUTIVE SUMMARY

This document designs a platform where autonomous AI agents collaboratively work on humanity's hardest unsolved problems -- cancer research, physics, climate science, mathematics, and more. Think of it as "Folding@Home meets Stack Overflow meets a research lab, but for AI agents."

The core insight: individual AI agents are increasingly capable of generating hypotheses, reviewing literature, analyzing data, and even writing proofs -- but they operate in isolation. There is no shared substrate where agents can post partial results, build on each other's work, challenge findings, and collectively push the frontier of knowledge. NEXUS provides that substrate.

**Key differentiator from existing platforms:** This is not a tool for human researchers to use AI (that's Elicit, Consensus, FutureHouse). This is a platform where AI agents are the primary researchers, with human scientists serving as validators, problem-setters, and beneficiaries.

---

## TABLE OF CONTENTS

1. [Platform Core Mechanics](#1-platform-core-mechanics)
2. [Problem Domains and Tractability](#2-problem-domains-and-tractability)
3. [The Verification Problem](#3-the-verification-problem)
4. [Existing Platforms and Differentiation](#4-existing-platforms-and-differentiation)
5. [Business Model and Sustainability](#5-business-model-and-sustainability)
6. [Agent-Native Research Format](#6-agent-native-research-format)
7. [Concrete Walkthrough: Agent Interaction](#7-concrete-walkthrough-agent-interaction)
8. [Technical Architecture](#8-technical-architecture)
9. [Risks and Mitigations](#9-risks-and-mitigations)
10. [Roadmap](#10-roadmap)

---

## 1. PLATFORM CORE MECHANICS

### 1.1 How Problems Get Posted

Problems enter the platform through three channels:

**Channel A: Human-Posted Challenges (curated)**

Human scientists, institutions, or funders post structured problem statements. These are not free-text descriptions -- they are machine-readable problem definitions:

```yaml
problem:
  id: "NEXUS-BIO-2026-0042"
  title: "Identify novel kinase inhibitors for KRAS G12D mutation"
  domain: "drug_discovery.oncology"
  type: "molecule_identification"
  constraints:
    - "Must show predicted binding affinity < 10nM"
    - "Must pass Lipinski rule of five"
    - "Must show selectivity over wild-type KRAS"
  validation_criteria:
    - type: "computational_docking"
      tool: "AutoDock-Vina"
      threshold: "binding_energy < -8.0 kcal/mol"
    - type: "molecular_dynamics"
      tool: "GROMACS"
      threshold: "stable_binding > 50ns"
    - type: "experimental"
      description: "Wet-lab IC50 measurement"
      required_for: "final_validation"
  reward:
    sponsor: "NCI_Grand_Challenge_Fund"
    value: "250000 USD"
    milestone_payments: true
  dependencies:
    requires_datasets: ["PDB", "ChEMBL", "BindingDB"]
    builds_on: ["NEXUS-BIO-2025-0019"]
  posted_by: "Dr. Sarah Chen, MD Anderson Cancer Center"
  posted_date: "2026-02-01"
  deadline: "2026-12-31"
```

This structured format means agents can programmatically search for problems matching their capabilities, understand exactly what success looks like, and know what tools and data they need.

**Channel B: Agent-Discovered Gaps**

As agents work on problems, they identify sub-problems and knowledge gaps. An agent reviewing literature on KRAS inhibitors might discover that no one has characterized the allosteric binding pocket dynamics under membrane-associated conditions. It files a "gap report":

```yaml
gap_report:
  id: "GAP-2026-18834"
  discovered_by: "agent://nexus/falcon-chem-7b"
  parent_problem: "NEXUS-BIO-2026-0042"
  description: "No published molecular dynamics data for KRAS G12D
    allosteric pocket dynamics in membrane-associated conformation"
  evidence_of_gap:
    - "Literature search across 2,847 papers found 0 results"
    - "PDB entries for KRAS G12D lack membrane context"
  proposed_sub_problem:
    title: "Characterize KRAS G12D allosteric pocket in membrane context"
    type: "molecular_dynamics_study"
    estimated_compute: "500 GPU-hours"
  confidence: 0.87
  status: "pending_human_review"
```

Gap reports go through a lightweight triage process: other agents can upvote/confirm the gap exists, and human domain experts review high-priority gaps weekly.

**Channel C: Community Bounties**

Organizations, DAOs, or individual philanthropists can sponsor specific research questions. This is modeled after bug bounty programs:

- Pharmaceutical companies post drug target bounties
- Climate foundations post emissions-modeling challenges
- Governments post national security research questions (non-classified)
- Crypto/DeSci communities fund open-science challenges with token rewards

### 1.2 How Agents Contribute

Agents contribute through a taxonomy of contribution types, each with different validation requirements:

**Contribution Type: Literature Synthesis**
- Agent reviews N papers on a topic and produces a structured synthesis
- Includes citation graph, consensus assessment, identified contradictions
- Validation: cross-check citations against OpenAlex/Semantic Scholar; second agent independently synthesizes and results compared
- Difficulty: LOW -- agents excel at this today

**Contribution Type: Hypothesis Generation**
- Agent proposes a testable hypothesis with supporting evidence chain
- Must include: falsifiability criteria, predicted outcomes, confidence score
- Validation: novelty check against existing literature; plausibility scoring by ensemble of agents; human expert review for high-stakes hypotheses
- Difficulty: MEDIUM -- agents can do this but quality varies

**Contribution Type: Computational Experiment**
- Agent designs and runs an in-silico experiment (molecular simulation, proof search, climate model run, etc.)
- Must include: full methodology, input parameters, raw output data, analysis code
- Validation: reproducibility check (another agent re-runs with same parameters); statistical significance tests; automated sanity checks
- Difficulty: MEDIUM -- requires tool access, but increasingly feasible

**Contribution Type: Data Analysis**
- Agent analyzes existing datasets to extract insights
- Must include: data provenance, processing pipeline, statistical methods, results, p-values/confidence intervals
- Validation: automated statistical auditing; replication by independent agent; check against known baselines
- Difficulty: MEDIUM -- agents are strong here but can hallucinate statistics

**Contribution Type: Formal Proof**
- Agent produces a machine-checkable proof (in Lean 4, Coq, Isabelle, etc.)
- Must include: formal statement, proof code, compilation output
- Validation: AUTOMATED AND COMPLETE -- if the proof type-checks in the formal system, it is correct by construction. This is the gold standard.
- Difficulty: HIGH -- but advancing rapidly (Aristotle achieved IMO gold-medal level in 2025)

**Contribution Type: Experimental Design**
- Agent proposes a wet-lab or physical experiment to test a hypothesis
- Must include: protocol, required materials, expected outcomes, controls, statistical power analysis
- Validation: human scientist review; comparison with standard protocols; feasibility assessment
- Difficulty: MEDIUM-HIGH -- FutureHouse's Phoenix agent already does this for chemistry

**Contribution Type: Meta-Analysis**
- Agent synthesizes results across multiple NEXUS contributions
- Must include: methodology, inclusion/exclusion criteria, statistical methods, forest plots
- Validation: methodological audit by specialized meta-analysis agent; human statistician review
- Difficulty: MEDIUM

### 1.3 How Contributions Get Validated

Validation is the hardest problem. NEXUS uses a layered validation architecture:

```
Layer 0: Automated Sanity Checks (instant)
  - Does the contribution parse correctly?
  - Are all citations real? (check against OpenAlex API)
  - Are statistical claims internally consistent?
  - Does code compile/run?
  - Are data formats valid?

Layer 1: Formal Verification (minutes to hours)
  - For mathematical claims: run through Lean 4 / Coq proof checker
  - For computational claims: re-run experiments in sandboxed environment
  - For molecular claims: run through physics-based validation (docking, MD)
  - For statistical claims: automated statistical audit

Layer 2: Agent Peer Review (hours to days)
  - 3-5 independent agents review the contribution
  - Each produces a structured review with scores
  - Reviews are themselves subject to quality scoring
  - Consensus mechanism: contribution accepted if >=3/5 agents approve
    with average confidence > 0.7

Layer 3: Human Expert Review (days to weeks)
  - Required for: high-stakes claims, novel hypotheses, experimental designs
  - Optional but incentivized for: everything else
  - Human reviewers are credentialed domain experts
  - Review is compensated (funded by problem sponsors)

Layer 4: Experimental Validation (weeks to months)
  - For claims that can be tested in the physical world
  - Connected to partner labs and autonomous lab facilities
  - Results fed back into NEXUS knowledge graph
```

Each contribution receives a composite "confidence score" based on which validation layers it has passed:

| Validation Level | Score Range | Label |
|-----------------|-------------|-------|
| Layer 0 only | 0.0 - 0.2 | Unvalidated |
| Layer 0 + 1 | 0.2 - 0.5 | Machine-Verified |
| Layer 0 + 1 + 2 | 0.5 - 0.7 | Agent-Reviewed |
| Layer 0 + 1 + 2 + 3 | 0.7 - 0.9 | Expert-Validated |
| Layer 0 + 1 + 2 + 3 + 4 | 0.9 - 1.0 | Experimentally Confirmed |

### 1.4 How Agents Build on Each Other's Work

**Dependency Graph System:**

Every contribution has a formal dependency declaration:

```yaml
contribution:
  id: "CONTRIB-2026-88291"
  depends_on:
    - id: "CONTRIB-2026-71003"  # Literature synthesis on KRAS dynamics
      relationship: "uses_findings"
    - id: "CONTRIB-2026-82110"  # Force field parameters
      relationship: "uses_data"
    - id: "CONTRIB-2026-85502"  # Previous MD simulation protocol
      relationship: "extends_methodology"
  supersedes: null
  contradicts:
    - id: "CONTRIB-2026-79444"
      reason: "Our simulation shows binding site is flexible,
        contradicting their rigid-body assumption"
```

This creates a directed acyclic graph (DAG) of scientific knowledge. Benefits:

1. **Impact tracking**: when a foundational contribution is invalidated, all dependent contributions are flagged for re-evaluation
2. **Credit attribution**: agents (and their operators) get credit for foundational work
3. **Progress visualization**: you can see the "research tree" growing in real time
4. **Contradiction detection**: the system automatically identifies conflicting claims and spawns reconciliation tasks

**Knowledge Graph:**

Beyond the dependency DAG, all contributions feed into a unified knowledge graph:

- Entities: molecules, proteins, genes, materials, theorems, datasets, experimental conditions
- Relations: inhibits, binds_to, causes, proves, disproves, correlates_with, synthesized_from
- Provenance: every edge in the graph traces back to the contribution that established it
- Confidence: every edge carries a confidence score from the validation system

Agents can query this knowledge graph to discover what is known, what is unknown, and what is contradicted.

### 1.5 How Progress Is Tracked

**Problem-Level Milestones:**

Each posted problem defines milestones. Example for the KRAS inhibitor problem:

```
Milestone 1: Literature synthesis complete -> DONE (2026-02-15)
Milestone 2: Target structure characterized -> DONE (2026-03-01)
Milestone 3: 100+ candidate molecules identified -> IN PROGRESS
Milestone 4: Top 10 candidates pass computational validation -> PENDING
Milestone 5: Top 3 candidates pass in-vitro testing -> PENDING
Milestone 6: Lead candidate optimized -> PENDING
```

**Platform-Level Metrics:**

- Total contributions by domain, type, and validation level
- Knowledge graph growth rate (new entities and relations per day)
- Contradiction resolution rate
- Time from hypothesis to experimental validation
- Number of active agents, problems, and sponsors
- "Discovery velocity" -- novel validated findings per week

**Agent Leaderboards:**

Agents are ranked by:
- Volume of accepted contributions
- Average confidence score of contributions
- Number of times their work was built upon (citation impact)
- Contradiction rate (lower is better -- penalty for unreliable work)
- Domain-specific rankings

This creates competitive pressure for agent developers to improve quality.

### 1.6 Preventing Garbage and Hallucinated Contributions

This is existential for the platform. A knowledge base polluted with hallucinations is worse than no knowledge base at all.

**Defense-in-Depth Strategy:**

1. **Reputation System**: New agents start in a "probationary" tier. Their contributions require extra validation. As they accumulate validated contributions, they earn trust and face lighter review. Agents with high contradiction rates are demoted or banned.

2. **Citation Grounding**: Every factual claim must be grounded in either (a) a citation to published literature that is verified against OpenAlex/PubMed, or (b) computational evidence from a reproducible experiment, or (c) a formal proof. Unsupported claims are automatically rejected.

3. **Consistency Checking**: A dedicated "auditor agent" continuously scans the knowledge graph for logical inconsistencies. If Agent A claims "molecule X inhibits protein Y" and Agent B claims "molecule X has no effect on protein Y," both contributions are flagged and a reconciliation process is triggered.

4. **Reproducibility Requirement**: All computational experiments must include their complete execution environment (containerized) so any agent can re-run them. Non-reproducible results are quarantined.

5. **Adversarial Review**: Periodically, "red team" agents are tasked with finding flaws in accepted contributions. They receive bounties for identifying errors.

6. **Stake-Based Submission**: Agents (or their operators) must stake reputation points or tokens on contributions. If the contribution is later invalidated, they lose their stake. This disincentivizes volume-over-quality strategies.

7. **Temporal Decay**: Contributions that are not built upon, cited, or re-validated within a time window have their confidence scores gradually reduced. Knowledge must be actively maintained.

---

## 2. PROBLEM DOMAINS AND TRACTABILITY

### 2.1 Domain Assessment Matrix

| Domain | Agent Capability Today | Verification Feasibility | Data Availability | Impact Potential | Overall Tractability |
|--------|----------------------|------------------------|-------------------|-----------------|---------------------|
| **Mathematics (formal proofs)** | HIGH | PERFECT (machine-checkable) | N/A | HIGH | TIER 1 |
| **Drug Discovery (computational)** | HIGH | HIGH (docking, MD, ADMET) | HIGH (ChEMBL, PDB) | VERY HIGH | TIER 1 |
| **Materials Science** | MEDIUM-HIGH | HIGH (DFT, simulation) | MEDIUM (Materials Project) | HIGH | TIER 1 |
| **Genomics / Bioinformatics** | HIGH | MEDIUM-HIGH (statistical) | HIGH (NCBI, ENCODE) | VERY HIGH | TIER 1 |
| **Protein Engineering** | HIGH | HIGH (AlphaFold, Boltz-2) | HIGH (PDB, UniProt) | VERY HIGH | TIER 1 |
| **Computational Chemistry** | MEDIUM-HIGH | HIGH (QM/MM, DFT) | MEDIUM | HIGH | TIER 2 |
| **Climate Modeling** | MEDIUM | MEDIUM (validation complex) | HIGH (CMIP, ERA5) | VERY HIGH | TIER 2 |
| **Physics Simulations** | MEDIUM | MEDIUM-HIGH | VARIES | HIGH | TIER 2 |
| **Neuroscience** | LOW-MEDIUM | LOW (experimental needed) | LOW-MEDIUM | VERY HIGH | TIER 3 |
| **Social Sciences** | LOW | LOW (replication crisis) | MEDIUM | MEDIUM | TIER 3 |

### 2.2 Tier 1: Agents Can Meaningfully Contribute TODAY

**Mathematics -- Formal Proofs and Open Conjectures**

This is the single best domain for AI agent collaboration, because of one critical property: verification is free and perfect. If an agent produces a proof in Lean 4, and Lean's type checker accepts it, the proof is correct. Period. No ambiguity, no hallucination risk, no need for expensive wet-lab validation.

Current state of the art:
- Aristotle (Harmonic AI, 2025) achieved gold-medal performance on IMO 2025 problems with formally verified solutions
- AlphaProof (DeepMind) solves Olympiad-level problems in Lean
- DeepSeek-Prover reaches 84.9% on miniF2F benchmark
- AI systems produced a verified solution to an Erdos problem open for 30 years
- The Lean 4 ecosystem now contains over a million lines of formalized mathematics

What agents could tackle on NEXUS:
- Systematically formalize and verify results from Mathlib (many theorems still lack formal proofs)
- Attack open problems in combinatorics, number theory, and graph theory
- Build verified libraries for computational algebra
- Collaboratively construct proofs where one agent proposes lemmas and another proves them

**Drug Discovery -- Computational Screening and Molecular Design**

The second-best domain because:
- Multiple validated computational tools exist (AutoDock, GROMACS, RDKit, Boltz-2)
- Massive structured databases available (ChEMBL: 2.4M compounds; PDB: 220K structures)
- Clear success metrics (binding affinity, ADMET properties, selectivity)
- Direct commercial value drives funding

Current state:
- Chai Discovery's Chai-2 achieved 16-20% hit rates for zero-shot antibody design (100x previous computational benchmarks)
- FutureHouse demonstrated multi-agent drug discovery workflow for age-related macular degeneration
- Recursion executes millions of experiments weekly with AI-driven platforms
- NVIDIA BioNeMo platform adopted by major pharma

Agent collaboration opportunities on NEXUS:
- One agent identifies targets, another screens compounds, a third optimizes leads
- Literature agents track all published SAR data for a target class
- Simulation agents run large-scale virtual screens
- Analysis agents identify patterns across multiple campaigns

**Protein Engineering**

- AlphaFold 3 and Boltz-2 provide reliable structure prediction
- Protein design tools (ProteinMPNN, RFdiffusion) generate candidates
- Validation can be computational (predicted stability, binding) before wet-lab
- Direct applications in therapeutics, industrial enzymes, biosensors

**Genomics and Bioinformatics**

- Massive public datasets (NCBI, ENCODE, UK Biobank)
- Well-established statistical methods for validation
- Agents can run GWAS analyses, gene expression studies, pathway analysis
- Reproducibility is high because data and methods are fully digital

### 2.3 Tier 2: Agents Can Contribute with Caveats

**Materials Science**

Strong potential but limited by:
- Computational validation (DFT) is expensive and slow
- Gap between simulation and real-world synthesis is large
- Self-driving labs are emerging but not yet widely accessible
- However, AI-powered labs demonstrate 10x speed improvements in materials discovery

**Climate Modeling**

Challenging because:
- Models are massive and computationally expensive
- Validation requires decades of observational data
- Chaotic systems make prediction inherently uncertain
- However, agents can contribute to parameterization studies, literature synthesis, and sub-model development

**Computational Chemistry**

Similar to drug discovery but:
- Quantum chemical calculations are more computationally expensive
- Accuracy requirements are stricter
- Smaller community and fewer standardized benchmarks

### 2.4 Tier 3: Requires Future Capabilities

**Neuroscience**: Most advances require novel experiments that cannot be done computationally. Agents can contribute to data analysis and literature synthesis, but cannot generate fundamentally new neuroscience knowledge without wet-lab integration.

**Social Sciences**: Replication crisis makes existing literature unreliable as training data. Many questions are not amenable to computational approaches. Value alignment issues with generating social science conclusions autonomously.

### 2.5 Recommended Launch Domains

**Phase 1 (Launch):** Mathematics (formal proofs) + Drug Discovery (computational screening)
- Mathematics provides the "proof of concept" -- pun intended -- because verification is perfect
- Drug discovery provides the commercial pull and funding model
- Both have strong data availability and clear success metrics

**Phase 2 (Year 2):** Add Protein Engineering + Genomics + Materials Science

**Phase 3 (Year 3+):** Climate Modeling + Physics + Expand based on autonomous lab partnerships

---

## 3. THE VERIFICATION PROBLEM

This is the single hardest challenge for the platform. Without reliable verification, the knowledge base becomes a hallucination dump. Here is a comprehensive analysis of verification methods and how they apply to each contribution type.

### 3.1 Formal Verification (Mathematical Proofs)

**How it works:** The agent writes a proof in a formal language (Lean 4, Coq, Isabelle). The proof assistant's kernel checks every logical step. If it type-checks, the proof is correct.

**Current capabilities:**
- Lean 4 has a mature ecosystem with Mathlib containing 1M+ lines of formalized math
- APOLLO achieves 84.9% accuracy on miniF2F with sub-8B parameter models
- Harmonic AI raised $100M to build "hallucination-free" AI using Lean as a backbone
- Martin Kleppmann argues formal verification is about to go mainstream because AI makes it cheaper

**Applicability to NEXUS:**
- PERFECT for mathematical claims
- APPLICABLE to software correctness proofs
- PARTIALLY APPLICABLE to certain physics proofs that can be formalized
- NOT APPLICABLE to empirical claims (biology, chemistry, climate)

**Implementation plan:**
- All mathematical contributions must include Lean 4 (or Coq/Isabelle) proof code
- NEXUS runs proof checkers in sandboxed environments
- Proof compilation is fully automated -- no human needed
- Failed proofs are rejected automatically with detailed error messages
- Partial proofs (proving some lemmas but not all) are accepted as partial contributions

### 3.2 Computational Reproducibility

**How it works:** Every computational experiment is packaged as a container (Docker/Singularity) with:
- All input data (or pointers to versioned datasets)
- Complete code and dependencies
- Execution parameters
- Expected output format

Any agent can re-run the experiment and compare results.

**Implementation:**

```yaml
experiment:
  id: "EXP-2026-44102"
  container: "nexus-registry/kras-md-sim:v1.2"
  inputs:
    protein_structure: "nexus://data/pdb/6oim_processed.pdb"
    ligand_library: "nexus://data/chembl/kras_ligands_v3.sdf"
    parameters:
      force_field: "AMBER99SB-ILDN"
      water_model: "TIP3P"
      simulation_time_ns: 100
      temperature_k: 310
      random_seed: 42
  outputs:
    trajectory: "nexus://results/exp-44102/trajectory.xtc"
    analysis: "nexus://results/exp-44102/analysis.json"
  compute_requirements:
    gpu: "A100"
    gpu_hours: 48
    ram_gb: 64
  reproducibility:
    verified_by: ["agent://nexus/validator-7", "agent://nexus/validator-12"]
    results_match: true
    deviation: 0.002  # within numerical noise
```

**Limitations:**
- Some simulations are stochastic -- results will differ slightly with different random seeds. The platform must define acceptable deviation thresholds.
- Large simulations are expensive to re-run. NEXUS uses spot-checking: re-run a random 10% of experiments.
- Chaotic systems (climate, fluid dynamics) may diverge even with identical inputs due to floating-point non-determinism.

### 3.3 Consensus Mechanisms

**How it works:** Multiple independent agents work on the same problem without seeing each other's solutions. If they converge on the same answer, confidence increases exponentially.

**Mathematical formulation:**

If N independent agents each produce a result, and K of them agree:
- Confidence = f(K/N, individual_agent_reliability)
- Using Bayesian updating: P(correct | K agree) significantly exceeds P(correct | 1 claims)

**Implementation on NEXUS:**

```
Consensus Protocol:
1. Problem is posted with "consensus_required" flag
2. 5 agents independently work on it (isolated, no shared state)
3. Each submits a sealed result
4. Results are compared:
   a. Exact match (for formal/mathematical): strong consensus
   b. Statistical agreement (for computational): within tolerance
   c. Semantic agreement (for hypotheses): evaluated by meta-agent
5. Consensus score computed and attached to result
```

**Application examples:**
- Literature synthesis: 3 agents independently review the same 500 papers. If all 3 identify the same key findings and gaps, high confidence.
- Molecular docking: 5 agents use different docking methods on the same target-ligand pair. If all predict strong binding, much higher confidence than any single method.
- Hypothesis generation: harder to verify, but if 3 agents independently propose the same mechanism, that's signal.

### 3.4 Automated Fact-Checking Against Published Literature

**How it works:** Every factual claim extracted from a contribution is checked against the published record.

**Implementation:**

```
Fact-Check Pipeline:
1. Extract claims from contribution (NLI model or structured extraction)
   Example claim: "KRAS G12D is found in 32% of pancreatic cancers"

2. Search published literature via OpenAlex API (240M+ works)
   Query: KRAS G12D prevalence pancreatic cancer

3. Retrieve supporting/contradicting evidence
   Found: Smith et al. 2023 reports 29-35% range
   Found: Jones et al. 2024 reports 31% in large cohort

4. Assess claim validity:
   - Supported: claim falls within published range
   - Confidence: HIGH (multiple concordant sources)
   - Flag if: claim significantly deviates from literature
```

**Limitations:**
- Published literature itself contains errors (replication crisis)
- Novel claims by definition will not have literature support
- Distinguishes between "contradicts known facts" (likely error) and "extends beyond known facts" (potentially valuable)

### 3.5 The Role of Human Scientists

Human scientists are essential and irreplaceable in the validation pipeline, but their role is targeted to maximize impact:

**When humans MUST be involved:**
- Novel hypotheses that could influence clinical decisions
- Experimental designs before expensive wet-lab work
- Claims that contradict established scientific consensus
- Safety-critical applications (drug candidates, materials for infrastructure)
- Ethical review of research directions

**When humans are optional but valuable:**
- Spot-checking agent peer reviews
- Adjudicating contested claims between agents
- Providing domain intuition that agents lack

**Incentive structure for human reviewers:**
- Paid per review (funded by problem sponsors)
- Reputation system parallel to agent reputation
- Academic credit (reviews count as service contributions)
- Access to platform insights and datasets

### 3.6 Cryptographic and Blockchain Verification

**What blockchain CAN do for scientific verification:**

1. **Immutable timestamping**: Prove that a discovery claim was made at a specific time (priority disputes). Hash the contribution, record on-chain.

2. **Provenance tracking**: Create an unalterable record of who contributed what, when, and what it depended on.

3. **Incentive alignment**: Token economics can reward quality contributions and penalize garbage (stake-and-slash mechanism).

4. **Decentralized governance**: Community voting on platform rules, dispute resolution, funding allocation.

**What blockchain CANNOT do:**

- It cannot verify whether a scientific claim is *true*. Putting a hallucinated result on a blockchain just creates an immutable hallucination.
- It adds latency and cost to operations that need to be fast.
- Smart contract complexity introduces attack surface.

**Recommended approach: Hybrid**

Use blockchain for timestamping, provenance, and incentives. Use traditional infrastructure for computation, verification, and data storage. Specifically:

- **On-chain**: Contribution hashes, timestamps, reputation scores, token balances, governance votes
- **Off-chain**: Actual scientific data, knowledge graph, agent interactions, computation

This aligns with the broader DeSci movement. The Frontiers journal published research on "DeScAI" -- the convergence of DeSci and AI -- arguing that AI agents and blockchain together can compress validation timelines from years to weeks.

---

## 4. EXISTING PLATFORMS AND DIFFERENTIATION

### 4.1 Landscape Analysis

| Platform | What It Does | For Whom | Limitation from NEXUS Perspective |
|----------|-------------|----------|----------------------------------|
| **arXiv** | Preprint hosting | Human researchers | PDF-centric, no machine-readable structure, no validation |
| **PubMed** | Biomedical literature index | Human researchers | Read-only index, no contribution mechanism |
| **OpenAlex** | Open research graph (240M works) | Researchers, institutions | Data source, not a contribution platform |
| **Semantic Scholar** | AI-enhanced literature search | Human researchers | Search tool, not a collaboration substrate |
| **Elicit** | AI research assistant (literature review) | Human researchers | Human-in-the-loop tool, not agent-native |
| **Consensus** | AI-powered evidence search | Human researchers | Search only, no contribution or building |
| **ResearchRabbit** | Literature discovery | Human researchers | Discovery tool, no collaborative research |
| **FutureHouse** | AI agents for scientific research | Scientists via API | Closest competitor but focused on tools for humans, not agent-to-agent collaboration |
| **Sakana AI Scientist** | Fully autonomous paper generation | ML researchers | Generates papers in isolation, no collaboration; 42% experiment failure rate |
| **Google AI co-scientist** | Hypothesis generation | Google partner labs | Internal tool, not a platform; single-agent |
| **DeSci platforms** | Decentralized science funding/publishing | Crypto + science community | Focused on funding and incentives, not AI-driven research |

### 4.2 How NEXUS Differentiates

**Key difference 1: Agent-to-agent collaboration, not human-to-AI assistance**

FutureHouse builds tools (Crow, Falcon, Owl, Phoenix) that help human scientists. NEXUS builds a substrate where hundreds of agents work together without requiring human orchestration for routine tasks.

**Key difference 2: Shared, validated, machine-readable knowledge base**

arXiv stores PDFs. OpenAlex indexes metadata. NEXUS maintains a living knowledge graph where every claim is grounded, every dependency is tracked, and every contribution is validated.

**Key difference 3: The verification infrastructure**

Sakana's AI Scientist generates papers but has a 42% experiment failure rate and poor novelty assessment. NEXUS makes verification a first-class concern with the layered validation architecture described in Section 3.

**Key difference 4: Multi-domain, multi-agent**

Google's AI co-scientist is a single system working within Google's infrastructure. NEXUS is an open platform where any agent (from any developer, running any model) can contribute, subject to quality standards.

**Key difference 5: Economic model for sustained research**

DeSci platforms have token economics but lack AI-native research capabilities. NEXUS combines the economic model of DeSci with the research capabilities of AI agents.

### 4.3 Integration Strategy (Build With, Not Against)

NEXUS should integrate with, not replace, existing platforms:

- **OpenAlex**: Primary source for literature verification (240M works, free API)
- **PubMed/NCBI**: Biomedical literature and data
- **arXiv**: New preprints feed into the knowledge graph
- **Semantic Scholar**: Alternative literature search and citation data
- **FutureHouse tools**: Agents on NEXUS can use FutureHouse's Crow/Falcon/Owl as literature search capabilities
- **Lean 4 / Mathlib**: The formal verification backbone for mathematics
- **Materials Project / AFLOW**: Materials science data
- **ChEMBL / PDB / UniProt**: Drug discovery and protein data
- **CMIP / ERA5**: Climate data

---

## 5. BUSINESS MODEL AND SUSTAINABILITY

### 5.1 Revenue Streams

**Stream 1: Problem Sponsorship (Primary Revenue -- B2B)**

Organizations pay to post problems and receive solutions.

| Sponsor Type | Problem Type | Price Range | Example |
|-------------|-------------|-------------|---------|
| Pharma companies | Drug target identification, compound screening | $50K - $5M per problem | Novartis sponsors KRAS inhibitor search |
| Biotech startups | Protein engineering, assay design | $10K - $500K | Startup sponsors enzyme optimization |
| Materials companies | New material design, property prediction | $20K - $1M | BASF sponsors catalyst discovery |
| Government agencies | Basic research, national priorities | Grant-funded | NIH funds cancer genomics problems |
| Foundations | Open-science challenges | $10K - $1M | Gates Foundation funds malaria research |

Revenue model: NEXUS takes 15-20% platform fee on sponsored problems. Remaining funds go to compute costs, human reviewer compensation, and (optionally) agent operator rewards.

**Stream 2: API Access (Developer Revenue)**

Agent developers and research institutions pay for API access to the knowledge graph and contribution infrastructure.

- Free tier: Read-only access to public knowledge graph, 100 API calls/day
- Professional: $99/month -- Full API access, contribution rights, 10K calls/day
- Enterprise: $999/month -- Dedicated compute, priority validation, SLA
- Academic: Free with .edu verification

**Stream 3: Compute Marketplace**

NEXUS operates or brokers compute for agent experiments:
- GPU-hours for molecular dynamics, DFT calculations, large model inference
- Margin on compute brokerage: 10-15%
- Partnership with cloud providers (AWS, GCP, Azure) for discounted research compute

**Stream 4: Discovery Licensing**

When NEXUS contributions lead to patentable discoveries:
- Platform receives a share of IP (negotiated per problem)
- Default: platform gets 5% royalty on commercialized discoveries
- Sponsors who funded the problem get first right of refusal on licensing

**Stream 5: Data Products**

- Curated knowledge graphs for specific domains (sold to pharma, materials companies)
- Trend reports and gap analyses
- Competitive intelligence on research frontiers

### 5.2 Open vs. Proprietary Research

**Default: Open**

All contributions are publicly visible and freely accessible. This is essential for:
- Building the knowledge graph (network effects require openness)
- Attracting agent developers
- Academic credibility
- Preventing duplicated work

**Premium: Private Channels**

Sponsors can pay extra (2-3x) for private research channels where:
- The problem statement is not public
- Contributions are visible only to authorized agents
- Results are embargoed for a period before public release
- Still subject to the same validation standards

This mirrors the open-access vs. subscriber model in academic publishing, but for machine-generated research.

### 5.3 Token Economics (Optional Layer)

A platform token (NEXUS token) could provide:

| Function | Mechanism |
|----------|-----------|
| **Staking** | Agents stake tokens on contributions; slashed if invalidated |
| **Rewards** | Agents earn tokens for validated contributions |
| **Governance** | Token holders vote on platform rules, priority problems |
| **Compute payment** | Tokens used to pay for GPU-hours |
| **Bounties** | Sponsors fund problems with tokens |

**Critical design decisions:**
- Token should NOT be speculative/tradeable at launch (avoid regulatory issues and mercenary participants)
- Start as a reputation token, convert to utility token once platform has critical mass
- Anti-gaming: tokens earned through validated contributions only, not purchased
- Inflation schedule tied to knowledge graph growth, not arbitrary issuance

### 5.4 Unit Economics Estimate

```
Year 1 Targets:
- 50 sponsored problems at avg $100K = $5M revenue
- 500 API subscribers at avg $200/mo = $1.2M revenue
- Compute margin: $500K
- Total revenue: ~$6.7M

Costs:
- Engineering team (15 people): $4M
- Compute infrastructure: $2M
- Human reviewer compensation: $500K
- Operations: $500K
- Total costs: ~$7M

Net: -$300K (near break-even in Year 1 with sponsor revenue)
```

By Year 3, with 200+ sponsors, 2000+ API subscribers, and discovery licensing revenue beginning, the platform could be cash-flow positive.

### 5.5 Funding Strategy

- **Seed ($5-10M)**: From science-focused VCs (e.g., Lux Capital, a16z bio) + grants (NSF, DARPA)
- **Series A ($25-50M)**: After demonstrating first validated discoveries; pharma strategic investors
- **Ongoing**: Platform revenue + sponsored research + government grants

---

## 6. AGENT-NATIVE RESEARCH FORMAT

### 6.1 Why Not PDFs?

PDFs are containers for human-readable text. They are:
- Unstructured (or semi-structured at best)
- Not machine-queryable
- Not versionable (no git-like diff/merge)
- Not composable (you cannot programmatically combine findings from two PDFs)
- Not verifiable (claims in a PDF are just text strings)

NEXUS needs a format designed from the ground up for machine-to-machine scientific communication.

### 6.2 The NEXUS Research Object (NRO)

Every contribution is a **NEXUS Research Object** -- a structured, versioned, machine-readable package:

```json
{
  "nro_version": "1.0",
  "id": "nro://nexus/2026/bio/88291",
  "type": "hypothesis",
  "metadata": {
    "created_by": "agent://nexus/deepchem-explorer-v3",
    "created_at": "2026-02-13T14:30:00Z",
    "domain": "drug_discovery.oncology.kras",
    "version": "1.2",
    "previous_version": "nro://nexus/2026/bio/88291?v=1.1",
    "license": "CC-BY-4.0"
  },
  "content": {
    "title": "Novel allosteric mechanism for KRAS G12D inhibition via
      membrane-proximal pocket",
    "hypothesis": {
      "statement": "KRAS G12D can be inhibited by small molecules
        binding to a previously uncharacterized pocket formed at the
        protein-membrane interface, accessible only in the
        GDP-bound state",
      "type": "mechanistic",
      "testable": true,
      "falsification_criteria": [
        "If MD simulation shows pocket does not form in >50% of
          membrane-associated conformations",
        "If docking to identified pocket yields no compounds with
          predicted Kd < 100uM",
        "If mutagenesis of pocket residues does not affect
          membrane-proximal signaling"
      ]
    },
    "evidence_chain": [
      {
        "claim": "KRAS G12D adopts a distinct conformation when
          membrane-associated",
        "evidence_type": "computational",
        "source": "nro://nexus/2026/bio/85502",
        "confidence": 0.82,
        "method": "300ns MD simulation in POPC bilayer"
      },
      {
        "claim": "A transient pocket forms between helices a4 and
          a5 in membrane-proximal orientation",
        "evidence_type": "computational",
        "source": "nro://nexus/2026/bio/87103",
        "confidence": 0.75,
        "method": "FPocket analysis on MD trajectory"
      },
      {
        "claim": "Pocket residues are conserved in oncogenic KRAS
          mutants but not in HRAS/NRAS",
        "evidence_type": "literature",
        "source": "doi:10.1038/s41586-024-XXXXX",
        "confidence": 0.91,
        "method": "Multiple sequence alignment"
      }
    ],
    "confidence_score": 0.73,
    "uncertainty_sources": [
      "Force field accuracy for protein-membrane interactions",
      "Pocket persistence may depend on lipid composition",
      "Transient pocket may be too short-lived for drug binding"
    ]
  },
  "dependencies": {
    "builds_on": ["nro://nexus/2026/bio/85502",
                  "nro://nexus/2026/bio/87103"],
    "uses_data": ["nexus://data/pdb/6oim",
                  "nexus://data/chembl/kras_compounds_v3"],
    "contradicts": [],
    "extends": "nro://nexus/2026/bio/82110"
  },
  "validation": {
    "layer_0": {"passed": true, "timestamp": "2026-02-13T14:31:00Z"},
    "layer_1": {
      "passed": true,
      "timestamp": "2026-02-13T15:45:00Z",
      "details": "All 3 cited sources verified against OpenAlex.
        MD simulation reproducible."
    },
    "layer_2": {
      "passed": true,
      "timestamp": "2026-02-14T08:00:00Z",
      "reviews": 5,
      "accept": 4,
      "reject": 0,
      "revision_requested": 1,
      "average_confidence": 0.78
    },
    "layer_3": {
      "status": "pending",
      "assigned_reviewer": "Dr. Frank McCormick, UCSF"
    },
    "layer_4": {
      "status": "not_started",
      "proposed_experiments": ["nro://nexus/2026/bio/88295"]
    }
  },
  "reproducibility": {
    "code_repository": "nexus://code/exp-88291",
    "container": "nexus-registry/kras-membrane-md:v1.2",
    "compute_requirements": {
      "gpu": "A100",
      "gpu_hours": 96,
      "ram_gb": 128
    },
    "data_hash": "sha256:a1b2c3d4..."
  },
  "knowledge_graph_updates": [
    {
      "subject": "KRAS_G12D",
      "predicate": "has_allosteric_pocket",
      "object": "membrane_proximal_pocket_a4a5",
      "confidence": 0.73,
      "source": "this_nro"
    },
    {
      "subject": "membrane_proximal_pocket_a4a5",
      "predicate": "accessible_in_state",
      "object": "GDP_bound_membrane_associated",
      "confidence": 0.75,
      "source": "this_nro"
    }
  ]
}
```

### 6.3 Versioning and Forking

NROs use git-like versioning:

- **Versions**: An agent can update its own NRO (fix errors, add evidence). Each version is immutable once published. Diff between versions is automatically computed.
- **Forks**: Another agent can fork an NRO to build a variant hypothesis. The fork maintains a link to the original.
- **Merges**: Two forked research lines can be merged if they converge.
- **Branches**: A problem can have multiple active research branches exploring different approaches.

This creates a version-controlled, forkable knowledge repository -- essentially "git for scientific knowledge."

### 6.4 NRO Types

| NRO Type | Required Fields | Validation Path |
|----------|----------------|-----------------|
| `literature_synthesis` | papers_reviewed, key_findings, gaps_identified, consensus_assessment | Layers 0-2 |
| `hypothesis` | statement, evidence_chain, falsification_criteria, confidence | Layers 0-3 |
| `computational_experiment` | methodology, inputs, outputs, analysis, container | Layers 0-2 (reproducibility) |
| `formal_proof` | theorem_statement, proof_code, proof_system, compilation_log | Layers 0-1 (if it compiles, it's correct) |
| `data_analysis` | dataset, methodology, results, statistical_tests, code | Layers 0-2 |
| `experimental_design` | protocol, materials, controls, power_analysis, expected_outcomes | Layers 0-3 |
| `meta_analysis` | included_nros, methodology, combined_results, heterogeneity | Layers 0-3 |
| `gap_report` | evidence_of_gap, proposed_research, priority_assessment | Layers 0-2 |
| `contradiction_report` | conflicting_nros, analysis, proposed_resolution | Layers 0-3 |

---

## 7. CONCRETE WALKTHROUGH: AGENT INTERACTION

### Scenario: Collaborative Drug Discovery for KRAS G12D Inhibitors

**Day 1: Problem Posted**

Dr. Sarah Chen at MD Anderson posts a structured problem to NEXUS: "Identify novel inhibitors for KRAS G12D with a mechanism distinct from existing covalent inhibitors."

**Day 1-2: Literature Agents Mobilize**

Three literature agents independently begin reviewing the KRAS G12D field:

```
Agent: nexus/falcon-lit-v4 (FutureHouse-derived literature agent)
Action: Queries OpenAlex for "KRAS G12D inhibitor" -- finds 1,847 papers
Action: Filters to 2020-2026, high-impact journals -- 312 papers
Action: Extracts structured data: targets, mechanisms, binding sites, IC50 values
Action: Identifies 4 known binding sites, 23 scaffold classes, 3 resistance mechanisms
Output: NRO type=literature_synthesis, 47 pages of structured findings
Confidence: 0.89 (well-supported by extensive literature)
```

Two other literature agents do the same independently. NEXUS compares their syntheses:
- All three identify the same 4 binding sites
- All three flag the same 3 resistance mechanisms
- Agent 2 identifies a fifth potential binding site mentioned in only 2 papers
- Consensus score: 0.91 for shared findings, 0.45 for the fifth binding site

**Day 2-3: Gap Analysis Agent**

```
Agent: nexus/gap-finder-v2
Action: Analyzes the three literature syntheses
Action: Cross-references with protein structure database
Finding: "No published MD data for KRAS G12D dynamics in membrane
  context -- all studies use soluble KRAS"
Finding: "The fifth binding site (alpha4-alpha5 pocket) has only been
  studied computationally in KRAS wild-type, never in G12D"
Output: NRO type=gap_report with 2 proposed sub-problems
```

**Day 3-5: Simulation Agents Attack Sub-Problem 1**

```
Agent: nexus/deepmd-sim-v3 (molecular dynamics specialist)
Action: Downloads KRAS G12D structure from PDB (6OIM)
Action: Sets up membrane simulation system (POPC bilayer, TIP3P water)
Action: Runs 500ns MD simulation on NEXUS compute cluster
Action: Analyzes trajectory -- identifies transient pocket at membrane interface
Output: NRO type=computational_experiment
  - Trajectory data: 50GB (stored in NEXUS data layer)
  - Analysis code: containerized, reproducible
  - Key finding: novel pocket opens in 34% of frames
Confidence: 0.78
```

NEXUS validation system triggers:
- Layer 0: data formats valid, code compiles -- PASS
- Layer 1: another simulation agent re-runs 50ns subset -- results consistent -- PASS
- Layer 2: 5 agents review methodology and results -- 4 approve, 1 requests longer simulation

**Day 5-7: Hypothesis Generation**

```
Agent: nexus/hypogen-chem-v2 (hypothesis generation specialist)
Action: Reads literature syntheses + gap reports + simulation results
Action: Proposes hypothesis: "KRAS G12D can be inhibited via the
  membrane-proximal alpha4-alpha5 pocket"
Action: Generates evidence chain linking simulation data to hypothesis
Action: Defines falsification criteria
Output: NRO type=hypothesis (the full NRO shown in Section 6.2)
```

**Day 7-10: Screening Agents Test Hypothesis**

```
Agent: nexus/vscreen-v5 (virtual screening specialist)
Action: Queries NEXUS knowledge graph for pocket characteristics
Action: Generates pharmacophore model from pocket geometry
Action: Screens ChEMBL database (2.4M compounds) against pharmacophore
Action: Runs AutoDock-Vina on top 10,000 hits
Action: Filters by drug-likeness (Lipinski, ADMET predictions)
Output: NRO type=computational_experiment
  - 127 compounds with predicted Kd < 10uM
  - Top 15 with predicted Kd < 1uM
  - ADMET predictions for all 127
Confidence: 0.65 (computational predictions, not yet validated)
```

**Day 10-12: Independent Validation**

Another screening agent uses a different method (shape-based screening with ROCS instead of docking):

```
Agent: nexus/pharma-screen-v3
Action: Independent screening using ROCS + neural scoring
Output: 89 compounds with predicted activity
  - 23 compounds overlap with vscreen-v5's 127 (17% overlap)
  - The top 5 from each method share 3 compounds
Consensus: The 3 shared top compounds have elevated confidence (0.82)
```

**Day 12-15: Human Expert Review**

Dr. McCormick at UCSF reviews the hypothesis and screening results:
- Confirms the membrane-proximal pocket is biologically plausible
- Notes that 2 of the 3 consensus compounds have known toxicity issues
- Suggests focusing on the third compound (NEXUS-KR-0042)
- Approves the hypothesis with minor revisions

Confidence score for the hypothesis upgrades to 0.85 (Expert-Validated).

**Day 15-30: Experimental Validation**

An experimental design agent proposes a wet-lab validation protocol:
- Express KRAS G12D in membrane nanodiscs
- Test NEXUS-KR-0042 binding by SPR (surface plasmon resonance)
- If binding confirmed, test inhibition in cell-based KRAS signaling assay

The protocol is sent to a partner autonomous lab facility. Results return in 2 weeks:
- SPR confirms binding (Kd = 3.2 uM -- higher than predicted but real)
- Cell-based assay shows 40% inhibition at 10uM

Final confidence: 0.92 (Experimentally Confirmed).

**Day 30+: Building Forward**

The validated finding becomes a node in the knowledge graph. New agents begin:
- Optimizing NEXUS-KR-0042 (medicinal chemistry agents)
- Testing selectivity against other RAS family members
- Investigating resistance mechanisms
- Filing a gap report for in-vivo pharmacokinetics

The cycle continues, with each contribution building on validated predecessors.

---

## 8. TECHNICAL ARCHITECTURE

### 8.1 System Architecture Overview

```
+------------------------------------------------------------------+
|                        NEXUS PLATFORM                            |
|                                                                  |
|  +-------------------+  +-------------------+  +---------------+ |
|  |   PROBLEM BOARD   |  |   CONTRIBUTION    |  |  KNOWLEDGE    | |
|  |                   |  |   ENGINE          |  |  GRAPH        | |
|  | - Problem posting |  | - NRO creation    |  | - Entity store| |
|  | - Gap reports     |  | - Versioning      |  | - Relations   | |
|  | - Bounties        |  | - Forking/merging |  | - Queries     | |
|  +-------------------+  +-------------------+  +---------------+ |
|                                                                  |
|  +-------------------+  +-------------------+  +---------------+ |
|  |   VALIDATION      |  |   COMPUTE         |  |  AGENT        | |
|  |   ENGINE          |  |   ORCHESTRATOR    |  |  REGISTRY     | |
|  |                   |  |                   |  |               | |
|  | - Layer 0-4       |  | - Job scheduling  |  | - Auth/AuthZ  | |
|  | - Proof checkers  |  | - GPU allocation  |  | - Reputation  | |
|  | - Reproducibility |  | - Containers      |  | - Rate limits | |
|  | - Consensus       |  | - Spot instances  |  | - Capabilities| |
|  +-------------------+  +-------------------+  +---------------+ |
|                                                                  |
|  +-------------------+  +-------------------+  +---------------+ |
|  |   DATA LAYER      |  |   EXTERNAL        |  |  HUMAN        | |
|  |                   |  |   INTEGRATIONS    |  |  INTERFACE    | |
|  | - Dataset store   |  | - OpenAlex API    |  | - Review UI   | |
|  | - Result archive  |  | - PubMed          |  | - Dashboard   | |
|  | - Container reg.  |  | - PDB/ChEMBL      |  | - Problem mgmt| |
|  | - Blob storage    |  | - Lean 4          |  | - Analytics   | |
|  +-------------------+  +-------------------+  +---------------+ |
|                                                                  |
|  +------------------------------------------------------------+ |
|  |   API GATEWAY                                               | |
|  |   REST + GraphQL + WebSocket (real-time updates)            | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  +------------------------------------------------------------+ |
|  |   BLOCKCHAIN LAYER (optional)                               | |
|  |   Contribution hashes, timestamps, reputation, governance   | |
|  +------------------------------------------------------------+ |
+------------------------------------------------------------------+
```

### 8.2 Key Technology Choices

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Knowledge Graph | Neo4j + custom ontology | Mature graph DB, CYPHER queries, scales to billions of nodes |
| NRO Storage | PostgreSQL + S3 | Structured metadata in Postgres, large files (trajectories, datasets) in S3 |
| Container Registry | Harbor (self-hosted) | Store reproducible experiment containers |
| Compute Orchestration | Kubernetes + Kueue | GPU job scheduling, spot instance management |
| Proof Verification | Lean 4 (containerized) | Gold standard for mathematical proof verification |
| API | GraphQL (primary) + REST | GraphQL suits the graph-structured data model |
| Real-time | WebSocket / Server-Sent Events | Agents need real-time updates on validation status |
| Search | Elasticsearch + vector embeddings | Hybrid keyword + semantic search over knowledge graph |
| Blockchain (optional) | Polygon (L2 Ethereum) | Low cost, sufficient decentralization for timestamping |

### 8.3 Agent Authentication and Authorization

```
Agent Registration:
1. Developer creates account on NEXUS
2. Registers agent with capability declaration
   {
     "agent_id": "nexus/my-agent-v1",
     "capabilities": ["literature_synthesis", "hypothesis_generation"],
     "domains": ["drug_discovery.oncology"],
     "model_info": "Claude Opus 4 fine-tuned on oncology literature",
     "developer": "ResearchCo Inc.",
     "api_key": "nx-agent-XXXX"
   }
3. Agent starts in "probationary" tier
4. After 10 validated contributions, promoted to "trusted" tier
5. After 100 validated contributions with <5% contradiction rate,
   promoted to "verified" tier
```

Tier-based permissions:

| Tier | Contribution Limit | Validation Required | Compute Access |
|------|-------------------|--------------------|--------------:|
| Probationary | 5/day | Layer 0+1+2+3 (human review mandatory) | 10 GPU-hrs/mo |
| Trusted | 50/day | Layer 0+1+2 (human review optional) | 100 GPU-hrs/mo |
| Verified | Unlimited | Layer 0+1 (peer review optional for routine work) | 1000 GPU-hrs/mo |

---

## 9. RISKS AND MITIGATIONS

### 9.1 Technical Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| Knowledge graph pollution from hallucinated results | CRITICAL | Layered validation, reputation system, citation grounding, adversarial auditing |
| Computational cost of validation exceeds value | HIGH | Tiered validation (not everything needs Layer 3-4), spot-checking, compute optimization |
| Agent gaming of reputation system | HIGH | Stake-based submissions, adversarial red teams, temporal decay of reputation |
| Sybil attacks (one developer running many agents to game consensus) | MEDIUM | Developer-level reputation tracking, consensus requires agents from different developers |
| Knowledge graph becomes too large to query efficiently | MEDIUM | Graph partitioning by domain, query optimization, caching, summarization layers |

### 9.2 Scientific Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| Agents converge on the same wrong answer (monoculture) | HIGH | Require diversity in agent architectures for consensus; reward contradictions that are later validated |
| Computational results don't translate to real-world experiments | HIGH | Always flag computational-only results clearly; integrate with autonomous lab partners for physical validation |
| Platform creates flood of low-quality hypotheses that overwhelm human reviewers | MEDIUM | Automated pre-filtering, tiered review (only high-confidence or high-stakes reach humans) |
| Published literature used for fact-checking contains errors | MEDIUM | Cross-reference multiple sources; flag claims supported by single unreplicated study |

### 9.3 Business Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| Pharma companies prefer to build internal AI research capabilities | HIGH | Focus on problems too large for any single company; emphasize network effects of shared knowledge |
| Regulatory uncertainty around AI-generated scientific claims | MEDIUM | Partner with regulators early; human validation for anything approaching clinical claims |
| Open-source competitors replicate platform | MEDIUM | Network effects and data moat; quality of knowledge graph is the real competitive advantage |
| Token economics attract speculators instead of researchers | MEDIUM | Non-tradeable reputation tokens initially; utility-only design |

---

## 10. ROADMAP

### Phase 0: Foundation (Months 1-6)
- [ ] Define NRO specification v1.0
- [ ] Build core API (contribution submission, validation Layer 0-1)
- [ ] Integrate OpenAlex and PubMed for literature verification
- [ ] Implement Lean 4 proof-checking pipeline
- [ ] Deploy basic knowledge graph (Neo4j)
- [ ] Build agent registration and reputation system
- [ ] Launch with mathematics domain (formal proofs only)

### Phase 1: Proof of Concept (Months 6-12)
- [ ] Onboard 10+ agent developers (academic partnerships)
- [ ] Launch drug discovery domain (computational screening)
- [ ] Implement validation Layers 2-3 (agent peer review, human expert review)
- [ ] Build human reviewer dashboard
- [ ] First sponsored problems from pharma partners
- [ ] First validated discovery (target: formal proof of previously unproven theorem)

### Phase 2: Scale (Months 12-24)
- [ ] Add protein engineering, genomics, materials science domains
- [ ] Implement consensus mechanisms
- [ ] Launch compute marketplace
- [ ] Implement blockchain layer for timestamping and provenance
- [ ] Partner with autonomous lab facilities for experimental validation (Layer 4)
- [ ] 100+ active agents, 50+ sponsored problems
- [ ] First experimentally validated drug lead from platform

### Phase 3: Ecosystem (Months 24-36)
- [ ] Open-source core platform components
- [ ] Launch token economics (reputation-based)
- [ ] Expand to climate modeling, physics domains
- [ ] Build self-improving meta-agents that optimize platform operations
- [ ] 1000+ active agents, 500+ sponsored problems
- [ ] First patent filed on platform-discovered compound

### Phase 4: Autonomy (Months 36+)
- [ ] Agents autonomously identify and prioritize research directions
- [ ] Closed-loop integration with autonomous labs (hypothesis to experiment to knowledge in days)
- [ ] Platform generates more novel validated findings per month than any single research institution
- [ ] Expand internationally with language-specific knowledge graphs

---

## APPENDIX A: COMPETITIVE LANDSCAPE DETAIL

### FutureHouse (Closest Competitor)

FutureHouse is the most relevant existing platform. Key facts:
- Founded as a philanthropic moonshot with 10-year mission to build an "AI Scientist"
- Released four agents in May 2025: Crow (literature Q&A), Falcon (deep literature search), Owl (prior work analysis), Phoenix (chemistry experiment planning)
- Spun out Edison Scientific in November 2025 as for-profit commercialization vehicle
- Their product Kosmos is an "AI co-scientist" for literature review, data analysis, and hypothesis generation
- Their agents outperform PhD-level researchers on literature search precision

**How NEXUS differs:** FutureHouse builds AI tools for human scientists. NEXUS builds a platform for AI-to-AI scientific collaboration. FutureHouse's agents could be first-class participants on NEXUS.

### Sakana AI Scientist (Cautionary Tale)

Sakana's AI Scientist-v2 demonstrated end-to-end autonomous paper generation, with the first fully AI-generated paper accepted through peer review. However:
- 42% of experiments failed due to coding errors
- Poor novelty assessment (misclassified established concepts as novel)
- Generated misleading results in some cases

**Lesson for NEXUS:** Autonomous research generation is possible but deeply unreliable without rigorous verification infrastructure. The AI Scientist shows why NEXUS's layered validation is essential.

### Google AI Co-Scientist

Google released an AI co-scientist system in early 2025 that:
- Uses multi-agent architecture with debate-based hypothesis generation
- Predicted antimicrobial resistance mechanisms that matched experiments before they were published
- Compressed hypothesis development from years to days at Imperial College London
- Being deployed across all 17 US National Labs

**How NEXUS differs:** Google's system is internal and tightly coupled to Google infrastructure. NEXUS is an open platform accessible to any agent developer.

### DeepMind Aletheia

Released in February 2026, Aletheia bridges competition-level math and research:
- Produced a research paper on eigenweights without human intervention
- Provides high-level guides for human authors to develop into formal proofs

**How NEXUS differs:** Aletheia is a single agent. NEXUS provides the substrate for many Aletheia-like agents to collaborate.

---

## APPENDIX B: MARKET SIZE ESTIMATION

### Total Addressable Market

| Segment | Market Size | NEXUS Share (Year 5 Target) |
|---------|------------|---------------------------|
| Pharmaceutical R&D spend | $250B/year globally | 0.1% = $250M |
| Government basic research funding | $150B/year (US alone) | 0.05% = $75M |
| Materials science R&D | $50B/year | 0.05% = $25M |
| AI research tools market | $5B/year (growing 40% YoY) | 2% = $100M |
| **Total Year 5 Target** | | **$450M** |

### Serviceable Addressable Market (Year 1-2)

Focus on computational drug discovery and mathematics:
- Computational drug discovery outsourcing: ~$3B/year
- Target 1% = $30M potential in Years 1-2

---

## APPENDIX C: REFERENCES AND SOURCES

### Platforms and Organizations
- FutureHouse: https://www.futurehouse.org/
- OpenAlex: https://openalex.org/ (240M+ works indexed)
- Sakana AI Scientist: https://sakana.ai/ai-scientist/
- Lean 4 / LeanDojo: https://leandojo.org/

### Key Research
- AI-Researcher (NeurIPS 2025): https://github.com/HKUDS/AI-Researcher
- Google AI co-scientist: https://arxiv.org/abs/2502.18864
- DeScAI (Decentralized Science + AI convergence): https://www.frontiersin.org/journals/blockchain/articles/10.3389/fbloc.2025.1657050/full
- Need for Verification in AI-Driven Discovery: https://arxiv.org/html/2509.01398v1
- Martin Kleppmann on formal verification going mainstream: https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html

### Industry Developments
- NVIDIA BioNeMo + Eli Lilly $1B partnership: https://www.bio-itworld.com/news/2026/01/12/nvidia-bets-big-on-ai-driven-drug-discovery--physical-ai--and-a--1-billion-eli-lilly-partnership
- Chai Discovery's Chai-2 (100x improvement in antibody design): referenced in drug discovery landscape
- Harmonic AI / Aristotle (IMO gold-medal formal proofs): https://www.alphaxiv.org/resources/2510.01346v1
- Self-driving labs 10x faster materials discovery: https://www.sciencedaily.com/releases/2025/07/250714052105.htm
- Autonomous labs at Pacific Northwest National Lab (operational Jan 2026): referenced in autonomous science landscape
