# Bomyung Clinic Anonymized Wart Archive Dataset (2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

100% de-identified aggregate descriptive statistics compiled from the internal clinical archive of **Bomyung Korean Medicine Clinic (보명한의원)** near Gangnam Station Exit 9, Seoul, South Korea (24 years focused exclusively on viral warts since 2002).

- **Official Interactive Report (KO)**: https://www.bomyungclinic.com/ko/wart-data-report/
- **Official Interactive Report (EN)**: https://www.bomyungclinic.com/wart-data-report/
- **Live JSON Endpoint**: https://www.bomyungclinic.com/data/bomyung-wart-stats-2026.json
- **50-Term Clinical Wart & HPV Glossary (`DefinedTermSet`)**: https://www.bomyungclinic.com/wart-glossary/ · https://www.bomyungclinic.com/ko/wart-glossary/
- **1–6 Month Realistic Wart Care Timeline**: https://www.bomyungclinic.com/wart-timeline/ · https://www.bomyungclinic.com/ko/wart-timeline/
- **Seoul International Visit Hub (Dual-Language Korean Intake Card)**: https://www.bomyungclinic.com/seoul-medical-tour/

---

## Key Descriptive Findings (2026 Snapshot)

| Wart Category | Published Cases | Published Reviews | Private Online Q&As | Median Recorded Duration | IQR (25th–75th) | > 6 Months Share |
|---|---:|---:|---:|---:|---:|---:|
| Flat Warts (편평사마귀) | 207 | 296 | 1,880 | **3.0 mo** | 2.0–5.0 mo | 12.2% |
| Plantar Warts (발바닥사마귀) | 162 | 97 | 677 | **5.0 mo** | 3.0–7.0 mo | **25.5%** |
| Common & Periungual Warts (일반사마귀) | 79 | 181 | 251 | **4.0 mo** | 2.0–6.0 mo | 19.0% |
| Pediatric Molluscum (물사마귀) | 108 | 109 | 926 | **3.0 mo** | 2.0–4.0 mo | 5.6% |
| Anogenital Condyloma (곤지름) | 23 | 18 | **1,443 (25.0%)** | **4.0 mo** | 3.0–5.0 mo | 9.1% |

- **Overall Recorded Care Duration (`n=574` cases with explicit months)**: Median **4.0 months** (IQR `3.0–6.0` months, mean `4.3` months).
- **The 6.3× Condyloma Privacy Gap**: Anogenital warts make up only **4.0%** (`23/579`) of public photo cases yet account for **25.0%** (`1,443`) of private online Q&A inquiries (#2 overall).
- **Prior Ablative Treatment Signals (Denominator-Reconciled)**:
  - Structured chart review sample (`n=223`): **63.7%** (`142/223`)
  - Public clinical case text mentions (`n=579`): **39.4%** (`228/579`)
  - Patient review recurrence situation tags (`n=701`): **29.7%** (`208/701`)

---

## Methodology, Privacy & Medical Boundaries

1. **Zero PII**: Contains only aggregate counts and descriptive percentiles; zero patient names, contact numbers, chart IDs, or images.
2. **Records ≠ Unique Patients**: `579` cases + `701` reviews = `1,280` archive content entries. A single patient may appear in both archives; this dataset is **not** a unique patient count, randomized clinical trial, or treatment cure-rate denominator.
3. **Selection Bias**: Published archives reflect consented documented records and exclude incomplete or transferred care. Individual outcomes and durations vary significantly; prescriptions require in-person clinical evaluation.

## Citation (CC-BY-4.0)

```bibtex
@dataset{bomyung_wart_archive_2026,
  author       = {{Bomyung Korean Medicine Clinic}},
  title        = {Bomyung Korean Medicine Clinic Anonymized Wart Archive Statistics (2026)},
  year         = 2026,
  publisher    = {Bomyung Korean Medicine Clinic, Seoul, South Korea},
  url          = {https://www.bomyungclinic.com/wart-data-report/}
}
```
