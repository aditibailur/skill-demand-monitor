# Skill-Demand Monitor report — 2026-08-14

*Role filter: none (all postings) · Taxonomy: ai-engineering-skills@0.1.0 (36 human-curated skills).*

## In short

**28 of 28 postings matched — clears the sample-size floor (≥ 20).** Top skill: **Python (82% of postings)**.


## Full ranked list (24 skills found across 28 candidate postings)

| Skill | Category | Postings | % of candidates | Sample evidence |
|---|---|---|---|---|
| Python | language | 23 | 82% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-002](https://example.invalid/cascade/jobs/sd-002), [sd-003](https://example.invalid/bluepeak/jobs/sd-003) |
| AWS | cloud | 14 | 50% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-003](https://example.invalid/bluepeak/jobs/sd-003), [sd-004](https://example.invalid/rivergate/jobs/sd-004) |
| Docker | infra | 14 | 50% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-003](https://example.invalid/bluepeak/jobs/sd-003), [sd-005](https://example.invalid/amberline/jobs/sd-005) |
| OpenAI API | llm_provider | 11 | 39% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-003](https://example.invalid/bluepeak/jobs/sd-003), [sd-005](https://example.invalid/amberline/jobs/sd-005) |
| Prompt engineering | llm_tooling | 10 | 36% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-004](https://example.invalid/rivergate/jobs/sd-004), [sd-006](https://example.invalid/palisade/jobs/sd-006) |
| Vector database | data_infra | 10 | 36% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-003](https://example.invalid/bluepeak/jobs/sd-003), [sd-005](https://example.invalid/amberline/jobs/sd-005) |
| LangChain | llm_tooling | 9 | 32% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-003](https://example.invalid/bluepeak/jobs/sd-003), [sd-007](https://example.invalid/fernbrook/jobs/sd-007) |
| Retrieval-Augmented Generation (RAG) | llm_tooling | 9 | 32% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-003](https://example.invalid/bluepeak/jobs/sd-003), [sd-006](https://example.invalid/palisade/jobs/sd-006) |
| Embeddings | llm_tooling | 8 | 29% | [sd-002](https://example.invalid/cascade/jobs/sd-002), [sd-005](https://example.invalid/amberline/jobs/sd-005), [sd-009](https://example.invalid/thistlewood/jobs/sd-009) |
| Kubernetes | infra | 8 | 29% | [sd-002](https://example.invalid/cascade/jobs/sd-002), [sd-005](https://example.invalid/amberline/jobs/sd-005), [sd-007](https://example.invalid/fernbrook/jobs/sd-007) |
| PyTorch | ml_framework | 8 | 29% | [sd-002](https://example.invalid/cascade/jobs/sd-002), [sd-004](https://example.invalid/rivergate/jobs/sd-004), [sd-007](https://example.invalid/fernbrook/jobs/sd-007) |
| Fine-tuning | llm_tooling | 7 | 25% | [sd-002](https://example.invalid/cascade/jobs/sd-002), [sd-004](https://example.invalid/rivergate/jobs/sd-004), [sd-009](https://example.invalid/thistlewood/jobs/sd-009) |
| Agentic / AI agents | llm_tooling | 6 | 21% | [sd-002](https://example.invalid/cascade/jobs/sd-002), [sd-004](https://example.invalid/rivergate/jobs/sd-004), [sd-008](https://example.invalid/marrow/jobs/sd-008) |
| LLM evaluation / eval harnesses | llm_tooling | 6 | 21% | [sd-002](https://example.invalid/cascade/jobs/sd-002), [sd-003](https://example.invalid/bluepeak/jobs/sd-003), [sd-006](https://example.invalid/palisade/jobs/sd-006) |
| Anthropic / Claude API | llm_provider | 5 | 18% | [sd-001](https://example.invalid/northwind/jobs/sd-001), [sd-005](https://example.invalid/amberline/jobs/sd-005), [sd-008](https://example.invalid/marrow/jobs/sd-008) |
| Transformers | ml_framework | 5 | 18% | [sd-002](https://example.invalid/cascade/jobs/sd-002), [sd-006](https://example.invalid/palisade/jobs/sd-006), [sd-010](https://example.invalid/halcyon/jobs/sd-010) |
| Distributed systems | practice | 2 | 7% | [sd-007](https://example.invalid/fernbrook/jobs/sd-007), [sd-014](https://example.invalid/ashgrove/jobs/sd-014) |
| scikit-learn | ml_framework | 2 | 7% | [sd-016](https://example.invalid/thornfield/jobs/sd-016), [sd-023](https://example.invalid/northwind/jobs/sd-023) |
| SQL | language | 2 | 7% | [sd-023](https://example.invalid/northwind/jobs/sd-023), [sd-024](https://example.invalid/cascade/jobs/sd-024) |
| Terraform | infra | 2 | 7% | [sd-004](https://example.invalid/rivergate/jobs/sd-004), [sd-008](https://example.invalid/marrow/jobs/sd-008) |
| Apache Spark | data_infra | 1 | 4% | [sd-023](https://example.invalid/northwind/jobs/sd-023) |
| Kafka | data_infra | 1 | 4% | [sd-011](https://example.invalid/copperfield/jobs/sd-011) |
| MLOps | practice | 1 | 4% | [sd-005](https://example.invalid/amberline/jobs/sd-005) |
| TypeScript | language | 1 | 4% | [sd-027](https://example.invalid/amberline/jobs/sd-027) |

## Verified vs. inferred
- Posting fields (title, company, URL) — **record** (from the input file).
- Skill mention / posting counts and their evidence links — **script-output** (deterministic regex match against a dated taxonomy; see coverage note above for confidence).
- Which gap matters most to learn next — **not computed here**. Frequency and profile-evidence are reported as facts about the input; prioritizing among them is a human judgment call (`recipes/skill-demand-monitor.card.md`, failure mode 5).

## Technical detail: gates

| Gate | Result | Detail |
|---|---|---|
| 1. Schema | clean | 28 ingested, 28 valid, 0 rejected |
| 2. Role filter | not applied | — |
| 3. Sample size | pass (28 ≥ 20) | min_sample=20 [DEFINE] |
| 4. Taxonomy coverage | ok | coverage_floor=40% [DEFINE] |

*Every count above traces to specific job_ids. If you cannot find a skill's evidence postings, distrust the count before your confusion.*
