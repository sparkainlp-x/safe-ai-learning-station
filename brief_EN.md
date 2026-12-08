# Cultural Continuity, Guardrailed Community AI, and Holographic Mediation: A Scientific Framework for a Local Canadian Pilot

**Safe AI Learning Station - Pre-Pilot Research & Evaluation Brief - English Version 1.1 (draft, revised)**

**Author:** Jean-Francois Brisson (Spark AI NLP / Fredericton Holograms, Fredericton, NB, Canada)
**Status:** Conceptual protocol and pre-pilot synthesis. No field deployment has taken place.
**Scope:** 90-day local host pilot (Fredericton / Atlantic Canada)
**Date:** December 2026

## 1. Purpose and epistemic scope

As generative AI reshapes educational, cultural and civic spaces, Canadian communities - particularly in Atlantic Canada, rural municipalities and disability-led networks - face widening accessibility gaps and the potential dilution of local cultural narratives. This brief describes the empirical grounding and safety architecture of the Safe AI Learning Station program.

Canadian public health frameworks recognize cultural continuity, language and community belonging as protective factors for positive mental health (Public Health Agency of Canada, 2024). The station pairs accessible holographic projection with human-led facilitation and software guardrails tested so far on synthetic data only. It is designed as a shared focal object that requires a human mediator; it is not intended for unattended use.

This brief separates (a) published peer-reviewed evidence, (b) software tests on synthetic data, and (c) field targets not yet run.

## 2. Scientific foundations

### 2.1 Cultural continuity and psychosocial recovery
Higher perceived cultural continuity is associated with more coherent self-schemas, higher self-esteem and lower psychological distress (Zhang & Li, 2026). [TO CONFIRM: study design and population as stated in the article, e.g. cross-sectional, ethnic minorities with endangered scripts.] These are associations, not causal effects, and they come from a different population and context than the proposed pilot.

Systematic reviews on cultural heritage as a health asset suggest that participatory heritage and storytelling practices can support the CHIME domains of personal recovery: Connectedness, Hope, Identity, Meaning and Empowerment (Lopez Mera et al., 2026; Li et al., 2025). The protective effect depends on the safety and inclusion of the social environment, so the human hosting frame remains decisive.

### 2.2 Visual mediation and holography
Externalizing a story in visual or spatialized form may support shared attention and intergenerational dialogue. Any benefit is expected to come from participatory co-creation, explicit cultural consent and a human mediator, not from the optical device alone. This is a hypothesis to be tested in the pilot, not an established result.

### 2.3 Community AI and complexity
A complex-systems view holds that AI supports cohesion when it enables transparent feedback loops. This is a conceptual framing, not an empirical result of the program.

## 3. System architecture and evidence status

| Component | Operational role | Safety gate | Current evidence status |
|---|---|---|---|
| Safe AI Learning Station | Compact holographic exhibit and workshop unit with co-designed fictional guides | Human-led facilitation; explicit visitor consent; no clinical advice; no impersonation of real individuals | Operational blueprint; not deployed |
| spark-rag-guardrail | Source-grounded RAG over curated local heritage records (ChromaDB / Ollama) | Fail-closed refusal below a relevance threshold [TO CONFIRM: threshold value and tuning method] | CI integration tests on synthetic fixtures; no live visitor data |
| oes32-residual & membrane-shield | Deterministic residual anomaly latch; capability-gated state machine (Ed25519) | Dual-approval calibration; no autonomous external send or spend permissions | Unit and contract tests in CI on synthetic inputs |
| HoloWorldBridge (HWB-Mesh) | Proposed holographic telepresence between community hubs | Gated diffusion: one local hub and independent review before pairing | Interface prototype and design targets; no hubs connected |

Component repositories and versions: [TO CONFIRM: repository links, release tags or commit hashes].

## 4. Proposed 90-day host pilot protocol

One host institution in Fredericton or Atlantic Canada (museum, public library, community centre or school) provides space, staff facilitation time and local historical context. The research team provides station hardware, bilingual FR/EN accessibility modules, staff training, maintenance and monthly evaluation reports.

| Axis | Testable hypothesis | Indicators (no sensitive clinical data) |
|---|---|---|
| 1. Accessibility and inclusion | The multimodal interface (live captions, calm mode, plain bilingual language) enables active participation by people with disabilities with minimal mediator support | Activity completion rate, accessibility audit grid, qualitative visitor and staff feedback |
| 2. AI literacy and trust | Displaying sources and AI limits improves participants' critical thinking about generated answers | Short pre/post questionnaire (source checking, AI limits, refusal boundaries) |
| 3. Cultural relevance and belonging | Co-creating local story modules strengthens belonging and intergenerational exchange | Co-facilitated workshops, visitor-mediator interaction frequency, brief belonging scale (to be finalized with host) |
| 4. Operational reliability | Guardrails limit unverified claims while keeping staff workload manageable | Anonymized refusal logs (rate reviewed monthly; no fixed target), weekly maintenance time, privacy compliance review |

### 4.1 Design limits and open parameters
- The pre/post design has no control group; results will be descriptive and cannot support causal claims.
- Sample size, analysis plan and stopping criteria: to be defined with the host and an independent review committee before launch.
- Research ethics: review by a research ethics board under TCPS 2 and applicable privacy law is required before any data collection involving visitors. [TO CONFIRM: board and host policy]
- Content governance: local and Indigenous stories and knowledge require consent from the relevant communities and a community review step before any module is published. Indigenous data should follow the principles of OCAP(R) where applicable. The station will not impersonate real people.
- Privacy: no recording of identifiable visitor data beyond what the ethics protocol approves; refusal logs are anonymized.

### 4.2 Invitation to partners
The protocol is designed to be auditable, modular and reproducible. Cultural organizations, municipalities, universities and ministries may host a first 90-day phase with an independent review committee before any provincial or national scaling.

## 5. References

1. Public Health Agency of Canada. (2024). *Inequalities in mental health, well-being and wellness in Canada.* Government of Canada Health Infobase. https://health-infobase.canada.ca/mental-health/inequalities/report.html
2. Zhang, X., & Li, Z. (2026). Perceived cultural continuity, self-schemas, self-esteem, and psychological distress among members of ethnic groups with endangered scripts. *Frontiers in Psychology*, 17, 1768184. https://doi.org/10.3389/fpsyg.2026.1768184 [TO CONFIRM: author names and full title on the publisher page]
3. Lopez Mera, A., De Castro Martin, P., & Fontal Merillas, O. (2026). Cultural Heritage as a Health Asset: A Systematic Review of Narrative Identity Reconstruction in Individuals with Mental Distress. *Heritage*, 9(5), 189. https://www.mdpi.com/2571-9408/9/5/189
4. Li, H., Xue, T., Zhang, A., Shen, J., Luo, X., Kong, L., & Huang, G. (2025). Impact of urban and cultural landscape heritage on mental health: a systematic review and meta-synthesis. *BMC Public Health*, 25, 3095. https://doi.org/10.1186/s12889-025-24211-z. Correction: https://doi.org/10.1186/s12889-025-25542-7 [TO CONFIRM: correction citation details]

## Contact and licence
Contact: [TO CONFIRM: contact address]. Licence: CC BY 4.0. Author retains copyright; attribution required.
