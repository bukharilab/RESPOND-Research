<div align="center">

<img src="banner.svg" alt="RESPOND research identity" width="900">

# RESPOND
### Repurposing Drugs for Respiratory Disorders Using a Hybrid Neuro-Symbolic AI Approach

**From biomedical evidence to testable therapeutic hypotheses**

[Bukhari Lab](https://bukharilab.org/) · [Research portfolio](https://github.com/bukharilab) · [Hugging Face](https://huggingface.co/BukhariLab)

</div>

---
## The scientific challenge

A high-scoring drug–disease association is not sufficient evidence for a pharmacologist to invest in an experiment. RESPOND connects learned candidate rankings to biological context, traceable relationships and experimental validation. The research program focuses on pulmonary arterial hypertension (PAH) and idiopathic pulmonary fibrosis (IPF).

**NIH / NHLBI R15 research program · 2026–2029**

## Research architecture

```mermaid
flowchart LR
 A[Biomedical sources] --> B[PulmoKG: knowledge representation]
 B --> C[Neural candidate prioritization]
 B --> D[Symbolic evidence paths]
 C --> E[Ranked hypotheses]
 D --> E
 E --> F[Expert review and experimental validation]
 F -. feedback .-> B
 classDef teal fill:#d9f1ee,stroke:#087d80,color:#113a48;
 class B,D,E teal;
```

The diagram represents the program's research strategy, not a completed clinical workflow. Pathway sharing, gene regulation and drug–target relationships can generate mechanistic hypotheses, but cannot establish efficacy on their own.

## Subprojects and research resources

| Project | Contribution | Access |
|---|---|---|
| **PulmoBench** | Benchmark for evaluating biomedical KG readiness for explainable pulmonary drug repurposing | [Repository](https://github.com/bukharilab/pulmobench) · [Benchmark card](https://huggingface.co/datasets/BukhariLab/PulmoBench) |
| **PulmoKG** | Pulmonary disease knowledge representation; graph resource documented alongside PulmoBench | [PulmoBench artifacts](https://github.com/bukharilab/pulmobench) |
| **Mechanistic hypothesis generation** | Neuro-symbolic candidate prioritization, interpretable evidence paths and experimental follow-up | Ongoing research |

## Publication record

| Work | Status / resource |
|---|---|
| Translational AI for Drug Repurposing: Progress, Gaps, and Opportunities — Wajahat & Bukhari (2026) | Accepted, IEEE FMLDS 2026 (CV); [find work](https://scholar.google.com/scholar?q=Translational+AI+for+Drug+Repurposing+Progress+Gaps+and+Opportunities) |
| A Machine Learning Framework for Pathway-Driven Therapeutic Target Discovery in Metabolic Disorders — Wajahat et al. (2026) | IEEE FMLDS; [find work](https://scholar.google.com/scholar?q=Machine+Learning+Framework+for+Pathway-Driven+Therapeutic+Target+Discovery+in+Metabolic+Disorders) — related methodology |
| Integrating Machine Learning and Pathway Analysis for Precision Medicine in Type 2 Diabetes — Wajahat et al. (2025) | FLAIRS; [find work](https://scholar.google.com/scholar?q=Integrating+Machine+Learning+and+Pathway+Analysis+for+Precision+Medicine+in+Type+2+Diabetes) — foundational related research |
| Accelerating Medical Knowledge Discovery through Automated Knowledge Graph Generation and Enrichment (2024) | [Preprint](https://arxiv.org/abs/2405.02321) · [MediLoom](https://github.com/bukharilab/MediLoom) — related knowledge infrastructure |

Related papers are not presented as award-funded solely by association. PulmoBench's manuscript and artifact status are tracked in its own repository.

## Responsible research and collaboration

This is a public research program hub, not a clinical product or a claim of clinical validation. Cite the original publications and consult the individual artifact repositories for access, versioning and licensing. Restricted data and credentials are not redistributed.

**Principal investigator:** Syed Ahmad Chan Bukhari, Ph.D. · St. John's University, New York.

[Lab](https://bukharilab.org/) · [Publications](https://scholar.google.com/citations?hl=en&user=JhWJ5PEAAAAJ) · [GitHub](https://github.com/bukharilab)

## Research project page

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Project_page-efc04b?style=for-the-badge&logo=huggingface)](https://huggingface.co/spaces/BukhariLab/RESPOND) [Bukhari Lab Research Atlas](https://huggingface.co/spaces/BukhariLab/ResearchAtlas) · [Lab portfolio](https://github.com/bukharilab)

**Trustworthy AI by Design — from data to deployment and beyond.**
