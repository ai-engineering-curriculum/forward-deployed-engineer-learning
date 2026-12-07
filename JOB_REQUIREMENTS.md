# Job Requirements — Forward Deployed AI Engineer

**Role level:** 35 (hands-on specialist IC — AI Engineering family)
**Track:** `forward-deployed-engineer-learning`
**Research window:** 2026-09-08 → 2026-12-07 (last 90 days)
**Today:** 2026-12-07
**Live postings sampled this cycle:** 41 — see [Status](#status--steady-state-41-postings-sampled) below

This file documents the requirements catalog used to seed the Forward Deployed AI Engineer curriculum. Raw normalised data lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json); the planned curriculum lives in [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json); the per-cycle delta lives in [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json).

## Status — steady-state, 41 postings sampled

Rolled the 90-day window forward six days from the 2026-12-01 cycle (new window **2026-09-08 → 2026-12-07**). The 41-posting sample is retained in full — all records are still live requisitions at their employers on 2026-12-07 (FDE roles are long-lived reqs that stay open 2-6 months; the two edge entries OpenAI FDE Legal-NYC (posting_date 2026-08-26) and Moveworks Senior Staff AI Agent Engineer (posting_date 2026-09-01) fall just before the strict window start but remain open and are kept as 'still-current' edge entries). **Verbatim-title FDE / Forward Deployed Engineer / Forward Deployed Software Engineer / Forward Deployed Engineering Manager postings:** 27. **Equivalent-title postings** (Applied AI Engineer customer-embedded, Forward Deployed Solution Engineer, Forward Deployed AI Solutions Architect, Partner Applied AI Engineer, Member of Technical Staff / Deployed Staff, AI Engineer FDE, Senior/Staff AI Agent Engineer Customer Deployment, Senior SE AI CoCounsel FDE, FDE ML Engineer Critical & Sovereign): 14. 30 of 41 postings publish a verbatim salary range (29 USD, 1 GBP).

**Observed-but-not-sampled this cycle** (four net-new entrants surfaced in the 6-day gap; catalogued in [`.aicg/job-requirements.json → observed_but_not_sampled[]`](.aicg/job-requirements.json)): [Kong — Forward Deployed Engineer](https://jobs.sapphireventures.com/companies/kong/jobs/102091300-forward-deployed-engineer) (2026-12-05; API gateway + Kong AI Gateway + AI Control Tower + agents + MCP servers — confirms MCP watch signal), [Modal — Forward Deployed Engineer](https://newroles.ai/roles/forward-deployed-engineer) (serverless-GPU), [Figma — Forward Deployed Engineer](https://newroles.ai/roles/forward-deployed-engineer) (design-platform AI features), and [AMD — Sr. Forward Deployed AI Engineer, Santa Clara](https://careers.amd.com/careers-home/jobs/87745) (first semiconductor-OEM FDE in sample surface). None cross the ≥3 postings + ≥0.30 frequency + genuinely-missing-from-existing-module bar within the 6-day shift; none are added to the counted sample this cycle. External market signal for scale: ~506 open FDE requisitions across 151 companies on 2026-12-07 (newroles.ai aggregation), confirming the mature steady-state expansion observed last cycle.

**Sample composition by employer archetype.**

| Archetype | Count | Employers |
|---|---|---|
| Frontier labs | 17 | OpenAI (x7: Legal-NYC, Legal-SF, Financial Services-NYC, AI-Infra-SF, Gov, Partner Applied, Engineering Manager Financial Services), Anthropic (x6: Enterprise Tech, Public Sector, Startups London, Life Sciences, Physical AI, FDE Applied AI EMEA), xAI, Cohere (Agentic Workflows / Staff Inference / Agentic Platform), Mistral AI (Critical & Sovereign EMEA), Perplexity (MTS Applied AI + Perplexity Computer) |
| Palantir / Palantir-alumni | 2 | Palantir new-grad Commercial (Dec 2026 / Spring 2027), Anduril Senior FDE Strategic Defense |
| Applied-AI product | 9 | Sierra Deployed Infra, Decagon Agent Builder, Hebbia, Glean Founding, Harvey Founding + Harvey Finance (Buyout / Private Credit / Real Estate), Factory Member of Deployed Staff, Cresta, Cursor (Anysphere), Inception Labs MTS Diffusion |
| Hyperscaler / data-platform | 2 | Databricks AI FDE, Google Cloud FDE IV GenAI (part of leveled FDE I → III → IV → Senior → Staff ladder) |
| Vertical AI | 3 | Qventus (Architect + Staff Tech Lead + FDE AI SWE), Thomson Reuters CoCounsel FDE, Microsoft MTS FDE AI Engineer Health / Mayo Clinic |
| Enterprise SaaS | 8 | Salesforce FDE, ServiceNow Principal AI Platform FDE, ServiceNow FDE Solution Engineer (London), Moveworks Senior Staff AI Agent Engineer, Moveworks Staff AI Agent Engineer, Vercel Forward-Deployed, Replit Head of FDE |

The curriculum catalog grounds requirements in **authoritative public references** alongside live posting evidence:

- **Role origin & adoption** — [Palantir — Life as a Forward Deployed Software Engineer](https://blog.palantir.com/a-day-in-the-life-of-a-forward-deployed-software-engineer-b2142f1e36c8), [Palantir Forward Deployed Engineering practice collection](https://blog.palantir.com/tagged/forward-deployed-engineer), [OpenAI customer stories](https://openai.com/customer-stories) and OpenAI Solutions Engineering / Applied AI postings, [Anthropic careers — Applied AI and Solutions Engineering](https://www.anthropic.com/careers).
- **Foundational texts** — [Chip Huyen — AI Engineering (O'Reilly 2024)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/), [Chip Huyen — Designing Machine Learning Systems (O'Reilly 2022)](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/), [Eugene Yan — Patterns for Building LLM-based Systems & Products](https://eugeneyan.com/writing/llm-patterns/), [Hamel Husain — Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/), [Shreya Shankar et al. — Operationalizing ML & LLM Products](https://arxiv.org/abs/2209.09125), [Charity Majors et al. — Observability Engineering (O'Reilly 2022)](https://www.oreilly.com/library/view/observability-engineering/9781492076438/), [Google SRE Book](https://sre.google/sre-book/table-of-contents/), [Geoffrey Moore — Crossing the Chasm](https://www.harpercollins.com/products/crossing-the-chasm-3rd-edition-geoffrey-a-moore), [Teresa Torres — Continuous Discovery Habits](https://www.producttalk.org/continuous-discovery-habits/).
- **Agentic / LLM-engineering patterns** — [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents), [OpenAI Cookbook](https://cookbook.openai.com/), [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook), [Model Context Protocol](https://modelcontextprotocol.io/), [OpenAI Agents SDK](https://github.com/openai/openai-agents-python), [Anthropic Claude Agent SDK](https://docs.anthropic.com/en/api/claude-agent-sdk), [DSPy](https://dspy.ai/), [LangChain / LangGraph / LangSmith](https://python.langchain.com/), [LlamaIndex](https://docs.llamaindex.ai/).
- **Security threat taxonomies** — [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/), [OWASP Agentic Security Initiative](https://genai.owasp.org/initiative/agentic-security-initiative/), [MITRE ATLAS](https://atlas.mitre.org/).
- **Governance & regulation** — [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) + GenAI Profile, [ISO/IEC 42001](https://www.iso.org/standard/81230.html), [EU AI Act Regulation 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), [GDPR](https://gdpr-info.eu/).
- **Enterprise compliance** — [AICPA SOC 2](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services), [HHS HIPAA](https://www.hhs.gov/hipaa/for-professionals/security/index.html), [FedRAMP](https://www.fedramp.gov/), [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks), [NIST SP 800-53 / 800-171](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final).
- **Enterprise identity & integration standards** — [SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf), [OpenID Connect 1.0](https://openid.net/specs/openid-connect-core-1_0.html), [SCIM 2.0](https://datatracker.ietf.org/doc/html/rfc7643), [OAuth 2.0 (RFC 6749)](https://datatracker.ietf.org/doc/html/rfc6749), [Token Exchange (RFC 8693)](https://datatracker.ietf.org/doc/html/rfc8693), [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0.html), [AsyncAPI 3.0](https://www.asyncapi.com/), [CloudEvents 1.0](https://cloudevents.io/).
- **Platforms & tooling** — [LiteLLM](https://docs.litellm.ai/), [Portkey](https://portkey.ai/docs), [OpenRouter](https://openrouter.ai/docs), [vLLM](https://docs.vllm.ai/), [Hugging Face TGI](https://huggingface.co/docs/text-generation-inference), [SGLang](https://docs.sglang.ai/), [AWS Bedrock](https://docs.aws.amazon.com/bedrock/), [Google Vertex AI](https://cloud.google.com/vertex-ai/docs), [Azure AI Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/), [Snowflake Cortex](https://docs.snowflake.com/en/user-guide/snowflake-cortex), [Databricks Mosaic AI](https://docs.databricks.com/en/machine-learning/index.html), [Salesforce AgentForce](https://developer.salesforce.com/docs/einstein/genai), [Pinecone](https://docs.pinecone.io/), [Weaviate](https://weaviate.io/developers/weaviate), [Qdrant](https://qdrant.tech/documentation/), [Langfuse](https://langfuse.com/docs), [LangSmith](https://docs.smith.langchain.com/), [Arize Phoenix](https://docs.arize.com/phoenix), [Weights & Biases Weave](https://wandb.ai/site/weave), [Braintrust](https://www.braintrust.dev/docs), [Promptfoo](https://www.promptfoo.dev/docs/intro/), [RAGAS](https://docs.ragas.io/), [DeepEval](https://docs.confident-ai.com/), [UK AISI Inspect](https://inspect.aisi.org.uk/), [LaunchDarkly](https://docs.launchdarkly.com/), [Statsig](https://docs.statsig.com/), [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/), [Sigstore](https://www.sigstore.dev/) + [SLSA](https://slsa.dev/) + [CycloneDX ML-BOM](https://cyclonedx.org/capabilities/mlbom/).

Every requirement below cites at least one such reference and is now paired with a measured posting-frequency.

## Methodology

1. Sourced ≥25 live Forward Deployed AI Engineer postings (verbatim-title + accepted equivalents) over the 2026-09-08 → 2026-12-07 window via fan-out search per employer archetype. This cycle is a 6-day roll forward from the 2026-12-01 cycle; the 41-posting sample is retained intact because every record remains a live requisition at its employer on 2026-12-07 (FDE roles are long-lived reqs; employers typically keep them posted 2-6 months). Four net-new entrants observed in the 6-day gap — Kong (2026-12-05), Modal, Figma, AMD — are catalogued under `observed_but_not_sampled[]` in the JSON but not added to the counted sample: none shift a theme frequency, and adding them would only confirm existing archetype coverage (developer-platform / hyperscaler / vertical-AI). Final denominator = **41 postings across 25 distinct employers**.
2. Mapped each requirement bullet from every posting to the 20 themes already enumerated in `.aicg/job-requirements.json → requirement_themes[]` (ids `req-01` … `req-20`).
3. Computed `frequency = count(postings carrying theme in themes_present[]) / 41` for each theme. Themes with `(prereq)`, `(peer)`, `(higher)` suffixes retain their suffix.
4. Applied the **ownership rule** — assign coverage to the lowest-level role that genuinely requires the skill; higher-level tracks link back rather than duplicate. In particular, deferred:
   - *Down* to [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) (level 30) for in-house applied LLM feature engineering craft — this track adds the customer-environment overlay.
   - *Down* to [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) (level 30) for deep agent-framework internals (LangGraph, OpenAI Agents SDK, Claude Agent SDK, MCP).
   - *Down* to [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (level 30) for application-layer evaluation methodology depth.
   - *Down* to [`rag-engineer-learning`](https://github.com/ml-engineering-curriculum/rag-engineer-learning) (level 25) for retrieval-engine depth; to [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (level 25) for LLM app fundamentals; to [`ml-engineer-learning`](https://github.com/ml-engineering-curriculum/ml-engineer-learning) (level 20) for classical ML fundamentals; to [`ai-infra-junior-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-junior-engineer-learning) (level 10) for engineering-craft prerequisites.
   - *Sideways* to [`ai-infra-inference-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-inference-engineer-learning) (peer, level 35) for inference serving depth.
   - *Sideways* to [`ai-infra-security-learning`](https://github.com/ai-infra-curriculum/ai-infra-security-learning) / [`security-learning`](https://github.com/ai-infra-curriculum/security-learning) (peer, level 35) for deep MLSec at platform scale.
   - *Sideways* to [`ai-evaluation-engineer-learning`](https://github.com/ai-governance-curriculum/ai-evaluation-engineer-learning) (peer, level 35) for release-assurance / audit-trail / regulator-facing packet composition.
   - *Sideways* to [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer-down, level 25) for risk-engineering craft.
   - *Up* to [`senior-agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/senior-agentic-ai-engineer-learning) (level 40), [`ai-engineering-manager-learning`](https://github.com/ai-engineering-curriculum/ai-engineering-manager-learning) (level 40), [`agentic-systems-architect-learning`](https://github.com/ai-engineering-curriculum/agentic-systems-architect-learning) (level 48), [`principal-ml-engineer-learning`](https://github.com/ml-engineering-curriculum/principal-ml-engineer-learning) (level 48), [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning) (level 40), [`chief-ai-officer-learning`](https://github.com/ai-governance-curriculum/chief-ai-officer-learning) (level 70) for leadership / architecture / executive scope.
   - *Out of scope* to legal counsel, sales, billable professional-services delivery, and customer-side organisational change management.
5. Computed the salary-band summary against 30 salary-bearing postings (29 USD rows, 1 GBP row).

## Requirement themes → curriculum ownership

The table below lists each requirement theme, its measured frequency over the 41-posting sample, its primary owner, and the curriculum coverage path. All 12 FDE-owned modules (mod-101..112) stand without additions this cycle.

| # | Theme | Freq | Owner role | Coverage |
|---|---|---|---|---|
| 1 | Forward-deployed engineering discipline — customer embedment, pilot discovery, ownership from first-call to production hand-off; the Palantir-origin, OpenAI / Anthropic / Scale / Sierra / Hebbia / Harvey-adopted role shape | 1.00 | `forward-deployed-engineer` (this) | [`mod-101-fde-discipline-and-position`](lessons/mod-101-fde-discipline-and-position) |
| 2 | Customer discovery and pilot scoping — JTBD interviews with SMEs, workflow mapping, success-criteria drafting, pilot-to-production exit criteria | 0.78 | `forward-deployed-engineer` | [`mod-102-customer-discovery-and-pilot-scoping`](lessons/mod-102-customer-discovery-and-pilot-scoping) |
| 3 | Enterprise integration engineering — SSO (SAML/OIDC/SCIM), service auth, data integration (REST / GraphQL / webhooks / CDC / event buses), SaaS connectors (Salesforce / ServiceNow / SAP / Workday / Snowflake / Databricks), legacy / on-prem, networking (PrivateLink / VPC / VPN), MCP | 0.49 | `forward-deployed-engineer` | [`mod-103-enterprise-integration`](lessons/mod-103-enterprise-integration) |
| 4 | LLM application engineering in customer environments — provider selection and gateway routing, per-tenant model routing, cost / latency SLOs for contracted workloads | 0.83 | `applied-ai-engineer` (level 30) | [`mod-104-llm-app-in-customer-envs`](lessons/mod-104-llm-app-in-customer-envs) (customer-environment overlay here; craft depth linked out) |
| 5 | Retrieval and grounding on customer data — retrieval auth, PII-safe retrieval, access-scoped indices, citation / freshness / evidence UX | 0.32 | `rag-engineer` (level 25) | [`mod-105-grounding-on-customer-data`](lessons/mod-105-grounding-on-customer-data) (customer-auth overlay here; retrieval-engine depth linked out) |
| 6 | Agentic workflows on enterprise surfaces — tool-calling with customer tools, orchestration vs. autonomy choices, human-in-the-loop, MCP integration, OWASP Agentic Top 10 hardening | 0.76 | `agentic-ai-engineer` (level 30) | [`mod-106-agentic-workflows-on-enterprise`](lessons/mod-106-agentic-workflows-on-enterprise) (enterprise overlay here; framework depth linked out) |
| 7 | Eval engineering on customer data — SME-paired gold sets, pairwise human vs. AI, business-KPI-linked evals, privacy-safe eval infrastructure | 0.39 | `ai-eval-engineer` (level 30) | [`mod-107-eval-eng-on-customer-data`](lessons/mod-107-eval-eng-on-customer-data) (customer-data overlay here; methodology depth linked out) |
| 8 | Enterprise security, privacy, and compliance in customer environments — SOC 2, HIPAA, FedRAMP, GDPR, OWASP LLM Top 10 + Agentic Top 10, MITRE ATLAS, zero-retention / BYOK / data-residency, AI supply-chain provenance | 0.29 | `forward-deployed-engineer` | [`mod-108-enterprise-security-and-compliance`](lessons/mod-108-enterprise-security-and-compliance) |
| 9 | Deployment, rollout, and change management with the customer — VPC install, feature flags, canary / shadow, kill-switch, per-tenant versioning, SME training, admin dashboards | 0.49 | `forward-deployed-engineer` | [`mod-109-deployment-rollout-change-management`](lessons/mod-109-deployment-rollout-change-management) |
| 10 | Observability and on-call for shared customer systems — OpenTelemetry + GenAI conventions, LLM observability dashboards, judge-as-LLM online eval, incident command + blameless post-mortems | 0.17 | `forward-deployed-engineer` | [`mod-110-observability-and-oncall`](lessons/mod-110-observability-and-oncall) |
| 11 | Field → product feedback loop and internal advocacy — telemetry triage (bug / feature / platform gap), design-partner artifact production, platform-request packaging, roadmap influence practice | 0.27 | `forward-deployed-engineer` | [`mod-111-field-to-product-loop`](lessons/mod-111-field-to-product-loop) |
| 12 | Consulting craft — executive communication, demo engineering, pilot-metrics narration, scoping discipline, customer-side resistance handling, knowledge transfer to customer engineers | 0.93 | `forward-deployed-engineer` | [`mod-112-consulting-craft-and-communication`](lessons/mod-112-consulting-craft-and-communication) |
| 13 | Fine-tuning and adapter workflows when prompt + retrieval is insufficient (LoRA / QLoRA / PEFT, DPO / ORPO when quality gaps are preference-shaped) | 0.08 | `fine-tuning-engineer` (level 30) / `training-pipeline-engineer` (level 35) | [`mod-104`](lessons/mod-104-llm-app-in-customer-envs) covers *when-to-fine-tune* and lightweight shape; depth linked out |
| 14 | Python + TypeScript fluency at production depth (one strong, one functional); async, FastAPI / Express / Next.js, tests + CI, Docker + Helm, Terraform basics, SQL, pandas / polars | 0.95 (prereq) | `ai-infra-junior-engineer` (level 10) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| 15 | Classical ML + PyTorch + Hugging Face Transformers fluency at applied level | 0.16 (prereq) | `ml-engineer` (level 20) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| 16 | Deep MLSec at platform scale (model-extraction defence at inference edge, judge supply-chain, eval-set exfiltration prevention, MLSecOps) | 0.00 (peer) | `ai-infra-security` / `security-learning` (level 35) | Working depth in [`mod-108`](lessons/mod-108-enterprise-security-and-compliance); platform-scale depth linked out |
| 17 | Release-assurance methodology and regulator-facing packet composition | 0.00 (peer) | `ai-evaluation-engineer` (level 35) | Interface in [`mod-108`](lessons/mod-108-enterprise-security-and-compliance) and [`mod-107`](lessons/mod-107-eval-eng-on-customer-data); methodology linked out |
| 18 | Inference serving depth — vLLM / TGI / SGLang internals, batching, quantisation, KV-cache, autoscaling | 0.00 (peer) | `ai-infra-inference-engineer` (level 35) | Selection + working integration in [`mod-104`](lessons/mod-104-llm-app-in-customer-envs); deep tuning linked out |
| 19 | Frontier-agent red-team methodology and dangerous-capability evaluation depth | 0.00 (higher) | `agentic-safety-engineer` (level 40) | Enterprise-agent working depth in [`mod-106`](lessons/mod-106-agentic-workflows-on-enterprise) and [`mod-108`](lessons/mod-108-enterprise-security-and-compliance); frontier-lab depth linked out |
| 20 | Build leadership, shared-infra authorship, engineering-management scope | 0.19 (higher) | `senior-agentic-ai-engineer` / `ai-engineering-manager` (level 40) | Linked out — the FDE's career progression typically leads here or into a design-partner-lead / principal-field-engineer shape at the same employer. New this cycle: the OpenAI Forward Deployed Engineering Manager, Financial Services posting is the first explicit FDE-manager role in sample, and Google Cloud now publishes a leveled FDE ladder (I → III → IV → Senior → Staff). |

## Emerging themes — below curriculum threshold this cycle

None of the emerging patterns from the research payload cross the ≥3 postings + ≥0.30 frequency + genuinely-missing-from-existing-module bar this cycle. Trends, movement, and decisions:

- **MCP (Model Context Protocol) as explicit production requirement** — 10/41 postings (0.27), unchanged from the 2026-12-01 cycle within the counted sample; Kong (2026-12-05, observed-but-not-sampled) adds an eleventh explicit named production-MCP posting outside the sample window ("Kong AI Gateway + AI Control Tower + agents and MCP servers"). Named explicitly within the sample by Anthropic Enterprise Tech (in required qualifications), Anthropic Public Sector + FDE Applied AI + Life Sciences, Vercel ("building MCP servers"), Thomson Reuters CoCounsel (MCP + Agent-to-Agent), Cursor, Perplexity Computer FDE, Google Cloud FDE III / FDE IV, Factory (preferred), and OpenAI AI-Infra FDE (preferred). Already covered in `mod-103` (core enterprise-integration exercise) and `mod-106` (agentic workflow integration). The 2026-07-28 MCP spec update — stateless transport, mandatory OAuth 2.1 w/ PKCE + RFC 9207 issuer validation, Client ID Metadata Documents replacing Dynamic Client Registration, Multi Round-Trip Requests, mandatory structured audit logging, first-class enterprise SSO — is a content-refresh signal for the mod-103 MCP exercise. **No module action**; if sampled frequency crosses 0.35 next cycle (Kong + any 2-3 more new MCP-named postings would do it), extend the mod-103 MCP exercise to cover the new spec surface.
- **Vertical specialisation sub-tracks (healthcare, legal, financial services, public sector, life sciences, physical AI, strategic defense, developer-platforms)** — 15/41 postings (0.41), up from 0.34 last cycle. Frontier labs split the single 'FDE' req into 4-7 vertical sub-tracks — OpenAI now publishes Legal-NYC / Legal-SF / Financial Services-NYC / AI-Infra-SF / Gov / (Healthcare / Semiconductor archived in Nov). Applied-AI product now subdivides within verticals — Harvey splits its Legal FDE into Buyout / Private Credit / Real Estate sub-vertical FDEs; Qventus publishes Architect / Software Engineer / Staff Tech Lead variants; Google Cloud publishes FDE I / III / IV / Senior / Staff. **Watch next cycle.** The horizontal curriculum is correct — vertical specialisation belongs in capstone projects, not in the module list. If this crosses 0.45, add explicit health + legal + financial-services capstone projects with vertical-specific scoping, compliance, and SME-pairing tracks.
- **0→1 / founding-engineer framing** — 12/41 postings (0.32), up from 0.29 last cycle. Glean Founding FDE, Harvey Founding FDE + Harvey finance sub-vertical variants, Replit Head-of (leadership), Factory Member of Deployed Staff, Hebbia, Perplexity MTS, Vercel, Decagon, Inception Labs MTS Diffusion, Microsoft MTS FDE Health / Mayo, Sierra Deployed Infra. **Watch next cycle.** Not a curriculum gap — this is the discipline `mod-101` already teaches. If it crosses 0.40 next cycle, consider extending `mod-101` with a 'greenfield-pilot scoping for a founding FDE' exercise.
- **FDE track ladder (IC → Staff → Principal → Engineering Manager / Head of)** — 7/41 postings (0.19), up from 0.14 last cycle. First explicit FDE-manager role in sample: **OpenAI Forward Deployed Engineering Manager, Financial Services** (2026-10). First public leveled FDE ladder at a hyperscaler: **Google Cloud FDE I → III → IV → Senior → Staff**. Other laddered signal: OpenAI Partner Applied AI (Staff), Vercel (Senior), Replit (Head of), ServiceNow Principal AI Platform FDE, Moveworks Senior Staff / Staff. **Watch next cycle.** The discipline is maturing from 'specialist IC' into a laddered track; stays linked out to `senior-agentic-ai-engineer` / `ai-engineering-manager` at level 40. If a second frontier lab publishes a parallel FDE-manager role, cross-link `mod-111` to `ai-engineering-manager-learning` for FDE-team scaling guidance.
- **TS/SCI clearance + air-gapped deployment as public-sector sub-track** — 4/41 postings (0.11), stable from last cycle. Anthropic Public Sector (TS/SCI with Poly, $280-320K), OpenAI Gov, Mistral Sovereign, Anduril Senior FDE Strategic Defense ($113-149K, field-hardware shape). Covered in `mod-108` for the compliance / air-gapped shape. **Defer to peer role** — deeper clearance-specific tradecraft lives with the applied-ai-engineer public-sector project and sibling tracks (security-learning).
- **Voice AI / telephony FDE subcategory** — 1/41 required (Cresta), 1/41 preferred (Qventus). **Defer to peer role** `voice-agent-engineer-learning`.
- **Fine-tuning rarely required (req-13)** — 3/41 postings (0.08). Required only at Databricks (data-platform), Mistral (model vendor), xAI (nice-to-have). Confirms the market treats fine-tuning as owned by `fine-tuning-engineer` / `training-pipeline-engineer` peers; `mod-104` covers when-to-fine-tune only. **No action.**
- **Inference-serving depth, deep MLSec at platform scale, frontier-agent red-team (req-16, req-18, req-19)** — 0/41 in all three. OpenAI AI-Infra FDE partners with inference-infra customers but does not author inference-serving internals. Confirms the linked-out peer ownership. **No action.**
- **Enterprise security, privacy & compliance (req-08)** — 12/41 postings (0.29), up from 0.23 last cycle. Still below the 0.30 bar in the aggregate, but every regulated-vertical / public-sector posting treats it as hard-gated. **No action** — the module stays owned here; JD under-representation is boilerplate noise, not skill de-emphasis.
- **AI gateway / AI firewall as customer-side security control** — not explicitly surfaced as a requirement in any posting. Working coverage in `mod-108` as a build-vs-buy decision. **No action.**

## Posting evidence

41 in-window postings sampled this cycle. Full requirement / nice-to-have / notable-mention records are in [`.aicg/job-requirements.json`](.aicg/job-requirements.json). **By employer archetype:** frontier labs 17, Palantir / Palantir-alumni 2, applied-AI product 9, hyperscaler / data-platform 2, vertical AI 3, enterprise SaaS 8.

| # | Employer | Title | Location | Posted | Seniority | Salary (verbatim) |
|---|---|---|---|---|---|---|
| 1 | OpenAI | Forward Deployed Engineer (FDE), Legal - NYC | New York, NY (hybrid) | 2026-08-26 | Senior IC (5+ yrs) | $185K–$300K + equity |
| 2 | OpenAI | Forward Deployed Engineer (FDE), Financial Services - NYC | New York, NY (hybrid) | 2026-11-05 | Senior IC (5+ yrs) | $185K - $300K + equity |
| 3 | OpenAI | Forward Deployed Engineer - Paris | Paris, France (hybrid) | n/a | Mid/Senior (4+ yrs) | — |
| 4 | OpenAI | Partner Applied AI Engineer | SF / NYC (hybrid) | 2026-09-10 | Staff (8+ yrs) | $197K - $278K |
| 5 | OpenAI | Forward Deployed Software Engineer, Gov | Washington, DC area (on-site) | n/a | Mid/Senior | $153K–$325K base |
| 6 | OpenAI | Forward Deployed Engineering Manager, Financial Services | New York, NY (hybrid) | 2026-10 | Manager / Staff+ (10+ yrs, 3+ as a people manager) | — |
| 7 | OpenAI | Forward Deployed Engineer (FDE) - AI Infra - SF | San Francisco, CA (hybrid) | 2026-10-26 | Senior IC (5+ yrs) | — |
| 8 | Anthropic | Applied AI Engineer, Enterprise Tech | SF / NYC (3 days/wk) | 2026-10-30 | Mid/Senior (4+ yrs) | $200,000 - $320,000 USD |
| 9 | Anthropic | Applied AI Engineer, Public Sector | Washington, DC (on-site secure facility) | 2026-10-15 | Mid/Senior (4+ yrs, TS/SCI w/Poly) | $280,000 - $320,000 USD |
| 10 | Anthropic | Applied AI Engineer, Startups | London, UK | 2026-09-23 | Mid/Senior (4+ yrs) | £225,000 - £255,000 GBP |
| 11 | Anthropic | Applied AI Engineer, Beneficial Deployments (Life Sciences) | SF / NYC | 2026-09-29 | Mid/Senior (4+ yrs) | $280,000 - $320,000 USD |
| 12 | Anthropic | Applied AI Engineer, Startups (Physical AI) | San Francisco, CA | 2026-10-16 | Mid/Senior (4+ yrs) | $280,000 - $320,000 USD |
| 13 | Anthropic | Forward Deployed Engineer, Applied AI | Various EMEA (hybrid 25%) | n/a (current) | Mid/Senior (4+ yrs) | $200,000—$300,000 USD |
| 14 | Palantir | Forward Deployed Software Engineer, New Grad - Commercial | New York, NY (hybrid) | n/a (current, Dec 2026 / Spring 2027 grad) | New Grad | $135,000 - $145,000/year |
| 15 | Google Cloud | Forward Deployed Engineer IV, GenAI (part of leveled FDE I → III → IV → Senior → Staff ladder) | US / EMEA / APAC | 2026-09 (window open through 2026-11+) | Staff-level | — |
| 16 | Databricks | AI Engineer – Forward Deployed Engineering (AI FDE) | US (Remote) | n/a (current, 95 open FDE roles) | Senior (MS + exp) | $182,000—$250,208 USD |
| 17 | Sierra | Deployed Infrastructure Engineer | SF / NYC (on-site) | 2026-10 | Senior (4+ yrs) | $230K - $390K/yr (US band) |
| 18 | Decagon | Forward Deployed Engineer, Agent Builder | NYC / SF | n/a (current) | Senior (5+ yrs) | $175,000 - $230,000 |
| 19 | Harvey | Founding Forward Deployed Engineer | New York, NY (5 days/wk in-office) | 2026-10 | Mid/Senior (2+ yrs) | $165,000-$200,000 USD |
| 20 | Harvey | Forward Deployed Finance Engineer (Buyout / Private Credit / Real Estate) | New York, NY (5 days/wk in-office) | 2026-10 | Senior (5+ yrs) | $254,600 - $350,000 USD |
| 21 | Hebbia | Forward Deployed Engineer | New York, NY (5 days/wk) | n/a (current) | Senior (5+ yrs) | $180,000 to $300,000 |
| 22 | Glean | Founding Forward Deployed Engineer | Remote / Mountain View, CA | 2026-08 (open through 2026-12-28) | Senior (4+ yrs) | $160,000-$270,000 annually |
| 23 | Cresta | Senior Forward Deployed Engineer (AI Agent) | Remote (US) | 2026-09 | Senior (3+ yrs) | 185K to 235K $/yr |
| 24 | Cohere | Forward Deployed Engineer (Agentic Workflows) + Staff FDE Inference + FDE Agentic Platform | Remote (US / Canada) | 2026-10-28 | Mid/Senior/Staff (3-8+ yrs) | $175K–$415K (combined band across variants) |
| 25 | Vercel | Forward-Deployed Engineer | Hybrid - SF / NYC / Austin | 2026-10 | Senior (6+ yrs) | $137,000.00 - $207,000.00 (SF) |
| 26 | Replit | Head of Forward Deployed Engineering | US (Remote) | 2026-10 | Executive / Staff+ (12+ yrs) | 300K to 400K $/yr |
| 27 | Factory | Member of Deployed Staff, Forward Deployed Engineer | SF / NYC / London / DC / Australia (5 days/wk) | n/a (current) | Senior (4-10 yrs) | — |
| 28 | Qventus | Forward Deployed AI Solutions Architect | Remote (US) | 2026-10-12 | Senior (5+ yrs) | $220,000—$245,000 USD |
| 29 | Qventus | Staff Forward Deployed Engineer, Technology Lead | Remote (US) | 2026-10 | Staff (8+ yrs) | — |
| 30 | Anduril | Senior Forward Deployed Software Engineer, Strategic Defense | Costa Mesa, CA / various strategic-defense sites (on-site) | 2026-10 | Senior (5+ yrs, TS/TS-SCI eligibility) | $113,000—$149,000 USD |
| 31 | Salesforce | Forward Deployed Engineer (FDE) (Mid/Senior Level) | New York, NY (hybrid or remote) | 2026-10 | Mid/Senior (3-10 yrs) | $97,860 - $316,750 (NY) |
| 32 | ServiceNow | Forward Deployed Solution Engineer – Applied AI FDE | Santa Clara / remote | 2026-10-07 | Staff (10+ yrs) | $201,300 - $352,300 base |
| 33 | ServiceNow | Principal AI Platform Forward Deployment Engineer | Santa Clara, CA | 2026-11-18 | Principal (12+ yrs) | — |
| 34 | Moveworks (ServiceNow) | Senior Staff AI Agent Engineer – Moveworks Customer Deployment | SF (flex / remote) | 2026-09-01 | Senior Staff (12+ yrs) | $190,900 - $334,100 |
| 35 | Thomson Reuters (CoCounsel) | Senior Software Engineer - AI, CoCounsel FDE | Frisco, TX (on-site) | 2026-11-05 | Senior (5+ yrs) | — |
| 36 | Mistral AI | Applied AI - FDE ML Engineer - Critical & Sovereign (EMEA) | Paris / London / Amsterdam | n/a (current) | Senior (2+ yrs post-PhD/MS) | — |
| 37 | xAI | Forward Deployed Engineer | Palo Alto, CA | n/a (current) | Mid (2+ yrs) | $180K–$440K base |
| 38 | Perplexity | Member of Technical Staff (Forward Deployed Engineer, Applied AI) | NYC / Palo Alto / London | 2026-08 (edge; current) | Senior (5+ yrs) | $220K–$405K (MTS band) |
| 39 | Cursor (Anysphere) | Forward Deployed Engineer | SF / NYC / Remote (EMEA/India/Japan/AU/SG) | n/a (current) | Senior (5+ yrs) | — |
| 40 | Microsoft | Member of Technical Staff - Forward Deployed AI Engineer, Health (Mayo Clinic) | Redmond, WA / Rochester, MN (hybrid on-site at Mayo) | 2026-10 | Senior / Staff (7+ yrs) | — |
| 41 | Inception Labs | Member of Technical Staff, Forward Deployed AI Engineer (Diffusion LLMs) | San Francisco, CA (on-site / hybrid) | 2026-10 | Senior (5+ yrs) | — |

**Travel + customer-onsite pattern.** 22/41 postings call out 25-50% travel or 'embedded with customer' in the same sentence as 'hybrid 2-3 days in office'. Pure remote FDE roles are rare (Cresta, Replit Head-of, Qventus Architect, Databricks); on-site-heavy roles (Anduril Strategic Defense up to 60%, Hebbia 5 days/wk, Factory 5 days/wk, Harvey 5 days/wk, ServiceNow Principal 30%) are the other tail.

## Ownership map — quick reference

The ownership decisions below hold for this cycle; no themes crossed a threshold that would redraw them.

- **AI Infra Junior Engineer** (level 10, [`ai-infra-junior-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-junior-engineer-learning)) — engineering-craft prerequisites assumed here. Python + TypeScript appears in 95% of sampled postings (39/41).
- **ML Engineer** (level 20, [`ml-engineer-learning`](https://github.com/ml-engineering-curriculum/ml-engineer-learning)) — classical ML / PyTorch / HF fundamentals assumed here. Explicit in 16% of postings (6/41), consistent with a prereq.
- **LLM Application Developer** (level 25, [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning)) — LLM app fundamentals assumed here.
- **RAG Engineer** (level 25, [`rag-engineer-learning`](https://github.com/ml-engineering-curriculum/rag-engineer-learning)) — retrieval-engine depth. The FDE consumes this engine and layers customer-auth, PII, and access scoping on top. Retrieval theme at 32% in this cycle's sample.
- **AI Risk Engineer** (peer-down, level 25, [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)) — risk-engineering craft.
- **Applied AI Engineer** (level 30, [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning)) — in-house applied-AI feature engineering end-to-end. **The FDE extends that craft into customer-embedded delivery scope.** LLM app theme at 83% here.
- **Agentic AI Engineer** (level 30, [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning)) — agent-framework depth. **The FDE uses this stack on customer surfaces.** Agentic theme at 76% this cycle.
- **AI Eval Engineer** (level 30, [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)) — evaluation methodology depth. Eval theme at 39%.
- **Forward Deployed AI Engineer** (this track, level 35, AI Engineering family) — customer-embedded delivery craft end-to-end. Mod-101 through mod-112.
- **AI Infra Inference Engineer** (peer, level 35, [`ai-infra-inference-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-inference-engineer-learning)) — inference serving depth. 0% in-sample, confirmed linked-out.
- **AI Infra Security / Security** (peer, level 35, [`ai-infra-security-learning`](https://github.com/ai-infra-curriculum/ai-infra-security-learning) / [`security-learning`](https://github.com/ai-infra-curriculum/security-learning)) — deep MLSec at platform scale. 0% in-sample, confirmed linked-out.
- **AI Evaluation Engineer** (peer, level 35, [`ai-evaluation-engineer-learning`](https://github.com/ai-governance-curriculum/ai-evaluation-engineer-learning)) — release-assurance methodology. 0% in-sample, confirmed linked-out.
- **Training Pipeline Engineer** (peer, level 35, [`training-pipeline-engineer-learning`](https://github.com/ml-engineering-curriculum/training-pipeline-engineer-learning)) — training / fine-tune pipeline depth. Fine-tuning at 8% this cycle (Databricks, Mistral, xAI).
- **Voice Agent Engineer** (peer, level 35, [`voice-agent-engineer-learning`](https://github.com/ai-engineering-curriculum/voice-agent-engineer-learning)) — voice-channel specifics; 1 required / 1 preferred.
- **AI Enablement Lead** (peer, level 35, [`ai-enablement-lead-learning`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning)) — change-management counterpart.
- **Senior Agentic AI Engineer** (level 40, [`senior-agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/senior-agentic-ai-engineer-learning)) — build leadership; 19% in sample (7 postings mixing Staff IC + Manager/Head-of scope: Vercel, Replit Head, ServiceNow Principal AI Platform FDE, Moveworks Senior Staff, OpenAI Partner, OpenAI Forward Deployed Engineering Manager Financial Services, Google Cloud FDE IV).
- **AI Engineering Manager** (level 40, [`ai-engineering-manager-learning`](https://github.com/ai-engineering-curriculum/ai-engineering-manager-learning)) — engineering management scope.
- **Agentic Systems Architect** (level 48, [`agentic-systems-architect-learning`](https://github.com/ai-engineering-curriculum/agentic-systems-architect-learning)) — multi-agent architecture.
- **Principal ML Engineer** (level 48, [`principal-ml-engineer-learning`](https://github.com/ml-engineering-curriculum/principal-ml-engineer-learning)) — principal IC scope.
- **Chief AI Officer** (level 70) — executive scope.

## Salary evidence

30/41 postings publish a verbatim salary band. 29 are USD and 1 is GBP. USD aggregate: **low $97,860 — high $440,000; median low $182,000; median high $300,000.** New cycle-notable entries: Harvey's finance sub-vertical FDEs at $254,600 - $350,000 (vertical-specialisation pay premium confirmed), Cohere's new Staff FDE Inference band at $240-415K (highest Cohere-posted FDE band), and the first OpenAI FDE Engineering Manager posting (band unpublished but inferred similar to Partner Applied AI Engineer at $197-278K+ with people-management premium).

| Employer | Title | Range (verbatim) | Low (USD) | High (USD) |
|---|---|---|---|---|
| OpenAI | FDE, Legal - NYC | $185K–$300K + equity | 185,000 | 300,000 |
| OpenAI | FDE, Financial Services - NYC | $185K - $300K + equity | 185,000 | 300,000 |
| OpenAI | FDSE, Gov | $153K–$325K base | 153,000 | 325,000 |
| OpenAI | Partner Applied AI Engineer | $197K - $278K | 197,000 | 278,000 |
| Anthropic | Applied AI Engineer, Enterprise Tech | $200,000 - $320,000 USD | 200,000 | 320,000 |
| Anthropic | Applied AI Engineer, Public Sector | $280,000 - $320,000 USD | 280,000 | 320,000 |
| Anthropic | Applied AI Engineer, Startups (London) | £225,000 - £255,000 GBP | — | — |
| Anthropic | Applied AI Engineer, Life Sciences | $280,000 - $320,000 USD | 280,000 | 320,000 |
| Anthropic | Applied AI Engineer, Startups (Physical AI) | $280,000 - $320,000 USD | 280,000 | 320,000 |
| Anthropic | Forward Deployed Engineer, Applied AI | $200,000—$300,000 USD | 200,000 | 300,000 |
| Palantir | FDSE New Grad - Commercial | $135,000 - $145,000/year | 135,000 | 145,000 |
| Databricks | AI Engineer – Forward Deployed Engineering | $182,000—$250,208 USD | 182,000 | 250,208 |
| Sierra | Deployed Infrastructure Engineer | $230K - $390K/yr (US band) | 230,000 | 390,000 |
| Decagon | Forward Deployed Engineer, Agent Builder | $175,000 - $230,000 | 175,000 | 230,000 |
| Harvey | Founding Forward Deployed Engineer | $165,000-$200,000 USD | 165,000 | 200,000 |
| Harvey | Forward Deployed Finance Engineer (Buyout / Private Credit / Real Estate) | $254,600 - $350,000 USD | 254,600 | 350,000 |
| Hebbia | Forward Deployed Engineer | $180,000 to $300,000 | 180,000 | 300,000 |
| Glean | Founding Forward Deployed Engineer | $160,000-$270,000 annually | 160,000 | 270,000 |
| Cresta | Senior Forward Deployed Engineer (AI Agent) | 185K to 235K $ a year | 185,000 | 235,000 |
| Cohere | Staff Forward Deployed Engineer, Inference | $240,000-$415,000 USD | 240,000 | 415,000 |
| Cohere | Forward Deployed Engineer, Agentic Platform | $175,000-$385,000 USD | 175,000 | 385,000 |
| Vercel | Forward-Deployed Engineer | $137,000.00 - $207,000.00 (SF) | 137,000 | 207,000 |
| Replit | Head of Forward Deployed Engineering | 300K to 400K $ a year | 300,000 | 400,000 |
| Qventus | Forward Deployed AI Solutions Architect | $220,000—$245,000 USD | 220,000 | 245,000 |
| Anduril | Senior Forward Deployed Software Engineer, Strategic Defense | $113,000—$149,000 USD | 113,000 | 149,000 |
| Salesforce | Forward Deployed Engineer (FDE) | $97,860 - $316,750 (NY) | 97,860 | 316,750 |
| ServiceNow | Forward Deployed Solution Engineer – Applied AI FDE | $201,300 - $352,300 base | 201,300 | 352,300 |
| Moveworks (ServiceNow) | Senior Staff AI Agent Engineer – Customer Deployment | $190,900 - $334,100 | 190,900 | 334,100 |
| xAI | Forward Deployed Engineer | $180K–$440K base | 180,000 | 440,000 |
| Perplexity | Member of Technical Staff (FDE, Applied AI) | $220K–$405K (MTS band) | 220,000 | 405,000 |

**Aggregated bands by employer archetype.**

| Archetype | Representative range | Notes |
|---|---|---|
| Frontier labs (OpenAI, Anthropic, xAI, Cohere, Mistral, Perplexity) | $153K–$440K base | Anthropic consistently anchors ~$280K–$320K across five variants. xAI tops the sample at $440K. OpenAI spans $153K-$325K across its vertical FDE variants (Legal $185K-$300K, Financial Services $185K-$300K, Gov $153K-$325K, Partner Applied AI $197K-$278K). Perplexity MTS band is $220K-$405K. Cohere added a new Staff FDE Inference band at $240K-$415K this cycle (highest Cohere-posted FDE band). |
| Palantir (new grad) | $135K–$145K | The only published new-grad path in the sample; the floor of the market. |
| Palantir-alumni / defense field (Anduril) | $113K–$149K | Field-hardware Senior FDE Strategic Defense — outlier floor reflecting field-engineering rather than knowledge-worker pay shape. |
| Applied-AI product (Sierra, Decagon, Hebbia, Glean, Harvey, Cresta, Cursor, Factory, Inception Labs) | $160K–$390K | Sierra $230K-$390K highest; Harvey Founding $165K-$200K lowest; Harvey finance sub-vertical FDEs (Buyout / Private Credit / Real Estate) at $254,600-$350,000 confirm a clear vertical-specialisation pay premium. Most cluster $175K-$300K. |
| Hyperscaler / data-platform (Databricks, Google Cloud) | $152K–$250K+ | Databricks AI FDE $182K-$250K; Google Cloud FDE IV GenAI band unpublished (part of the new leveled FDE I → III → IV → Senior → Staff ladder). |
| Vertical AI (Qventus, Thomson Reuters, Microsoft Health) | $220K–$245K (Qventus Architect published) | Qventus Staff Tech Lead, Thomson Reuters CoCounsel FDE, and Microsoft MTS FDE Health / Mayo bands unpublished. |
| Enterprise SaaS (Salesforce, ServiceNow, Moveworks, Vercel) | $97K–$352K | Salesforce publishes a wide mid-to-senior leveled band; ServiceNow Staff FDE reaches $352K at the top; ServiceNow Principal AI Platform FDE band unpublished. |
| Executive / Head-of + Engineering Manager (Replit, OpenAI FDE Eng Manager) | $300K–$400K (Replit published) | Replit Head of FDE $300K-$400K. The new OpenAI Forward Deployed Engineering Manager Financial Services band is unpublished but inferred to sit at or above the Partner Applied AI Engineer band ($197K-$278K+) with people-management premium. |

---

Maintained alongside [`.aicg/job-requirements.json`](.aicg/job-requirements.json) and [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json). When a new research cycle lands, update all three — they are kept in sync by design.
