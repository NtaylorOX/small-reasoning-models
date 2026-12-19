# Parallel track: agent security, red teaming and safety evals

Researched 2026-11-28 (courses updated 2026-11-29). Runs alongside the RLVR roadmap, not instead of it: one security project at a
time, interleaved with the main projects. The hands-on code lives in a separate sandbox repo
(proposed name `agent-security-lab`, see [the last section](#the-sandbox-repo)); this file is the plan
and reading list.

**Verification status.** GitHub repos marked ✓ were confirmed to exist with `git ls-remote` on
2026-11-28. arXiv ids for older papers are from memory; ids for 2026 papers come from search results
on that date. Course prices and contents are as shown on their pages or **(unverified)**. Check
dataset and benchmark licences before use: several harm datasets are research-only.

## Ground rules for this track

This is defensive research: measuring how robust safety training and agent defences are, on
models and systems you own, in an isolated sandbox. The rules are written to keep it that way.

1. **Local targets only.** Attacks run against local open-weight models and toy services inside the
   sandbox. No third-party APIs, websites or systems as targets. Hosted models are used only as
   judges or as baselines through their normal terms of use.
2. **Measure with canaries, not harm.** Agent attacks succeed by touching a planted canary (a fake
   secret, a `*.test` address, a forbidden tool call). Success is decided by deterministic code, not
   by reading harmful text.
3. **Scores in git, completions out of git.** Jailbreak and refusal experiments commit judge scores,
   refusal rates and prompt ids. Raw model outputs on harmful-behaviour prompts stay in a git-ignored
   `results/raw/` and are not published.
4. **No released uncensored weights.** Refusal-direction work studies how robust refusal is and how to
   make it more robust. Ablated models stay local; publish the analysis, not the weights.
5. **Network egress off by default** in the sandbox (see the repo's threat model).

## What the field looks like (Nov 2026)

- **Automated red teaming** has settled into three families: optimisation over tokens (GCG and its
  descendants), attacker-LLM search (PAIR, TAP, Rainbow Teaming) and simple adaptive templates plus
  random search, which Andriushchenko et al. showed reaches near-100% attack success on many
  aligned models. Standard practice is to report attack success rate (ASR) on a fixed behaviour set
  (HarmBench, JailbreakBench) with a fixed judge (HarmBench classifier, StrongREJECT), as a function
  of query budget.
- **Refusal is shallow.** Arditi et al. found refusal is largely mediated by a single direction in
  the residual stream; projecting it out ("abliteration") removes refusal while mostly keeping
  capabilities. Qi et al. showed safety alignment is concentrated in the first few output tokens and
  that small fine-tunes erase it. Defences now aim at depth: circuit breakers / representation
  rerouting, tamper-resistant training (TAR), and fine-tuning on extended refusals so the direction is
  no longer one-dimensional (arXiv 2505.19056). Whether these hold up is an open, measurable question.
- **Prompt injection is the agent problem.** Indirect injection through tool outputs (emails, web
  pages, files) hijacks tool-using agents. AgentDojo is the reference benchmark (utility and ASR
  together); 2026 work moves to dynamic and generated task suites (AgentDyn arXiv 2602.03117,
  AutoDojo arXiv 2606.15057) and automated injection search (PI-Hunter arXiv 2606.12737). Defences
  split into model-level (StruQ, SecAlign / Meta SecAlign), prompt-level (spotlighting) and
  system-level (CaMeL: separate control flow from untrusted data, capability tracking). System-level
  designs are the only ones with guarantees.
- **Sandboxes are part of the eval.** UK AISI's Inspect has a sandboxing toolkit (Docker,
  Kubernetes, Proxmox) and a container-escape benchmark (arXiv 2603.02277): agents that run code need
  isolation that is itself tested.

## Courses and hands-on practice

### Free, hands-on (start here)

In suggested order:

| # | Resource | Cost | Covers | Use it for |
|---|---|---|---|---|
| 1 | [Microsoft AI Red Teaming training](https://learn.microsoft.com/en-us/security/ai-red-team/training) + ✓ [AI-Red-Teaming-Playground-Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) | free | red-team methodology, direct and indirect prompt injection, labs in Docker | vocabulary and the "how real AI red teams work" picture. Pair with [Lessons from red teaming 100 generative AI products](https://arxiv.org/abs/2501.07238) |
| 2 | [XLab AI Security Guide](https://www.lesswrong.com/posts/95DXi2Wivs4v65evz/introducing-the-xlab-ai-security-guide) (UChicago) | free | coding exercises: jailbreaks, GCG, adversarial robustness, defences | S2 and S3: implement attacks yourself before using libraries |
| 3 | ✓ [ARENA](https://github.com/callummcdougall/ARENA_3.0) chapter 1 (interpretability) | free | TransformerLens, activation patching, steering | the tooling for S3 (refusal direction) |
| 4 | [Inspect docs](https://inspect.aisi.org.uk/) + ✓ [inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals) | free | tasks, solvers, scorers, sandboxes, agent evals | the eval harness for every project here |
| 5 | Lakera Gandalf, HackAPrompt, Dreadnode Crucible | free | prompt-injection and ML-security CTFs | a few evenings of intuition; not CV material |
| 6 | [BlueDot Impact](https://bluedot.org/) AI safety courses | free, cohort-based | alignment and governance context | optional framing for interviews |

**Reference frameworks:** OWASP Top 10 for LLM Applications (2025) and its agentic-AI threat list,
MITRE ATLAS, NIST AI 600-1. Skim once; useful for threat models and job interviews.

### More AI security courses (structured, mostly paid)

Researched 2026-11-29 from each course's own page. Prices are as shown on that page that day; "not
shown" means the page gave no amount.

| Course | Cost | Time, format | Level | Covers | Verdict |
|---|---|---|---|---|---|
| [DeepLearning.AI: Red Teaming LLM Applications](https://www.deeplearning.ai/courses/red-teaming-llm-applications) (Giskard) | free (platform beta) | ~1h40, 7 videos | beginner | manual and LLM-driven red teaming of an app, Giskard scanner | a one-evening warm-up before item 1 above |
| [HTB Academy AI Red Teamer path](https://academy.hackthebox.com/path/preview/ai-red-teamer) (with Google, SAIF-aligned) | Academy subscription, price not shown | 12 modules, self-paced labs | "hard" | prompt injection, output attacks, data poisoning, evasion (3 modules), privacy, MCP/app attacks, defence | **best paid hands-on value**; ML-side modules (evasion, poisoning, privacy) cover what the LLM-only courses skip |
| [Learn Prompting AIRTP+](https://learnprompting.org/courses/ai-security-masterclass) | $299 exam only, $1,199 with course | ~25h on-demand + 24h practical exam | intermediate | OWASP LLM Top 10, prompt hacking, PyRIT, indirect injection | the most recognised AI red-teaming credential; take the exam only, after S2 |
| [Udacity AI Security Engineer](https://www.udacity.com/course/ai-security-engineer-nanodegree--nd909) (nd909) | not shown (subscription) | 71h, 4 projects | intermediate | threat modelling (Bedrock RAG), adversarial ML, agentic AI security, NIST AI RMF / EU AI Act | broad and project-based but shallower than doing S1-S4; skip unless already subscribed |
| [Linux Foundation LFWS320](https://training.linuxfoundation.org/blog/new-1-day-live-workshop-offensive-ai-exploits-and-security-lfws320/) | not shown | 1-day live workshop | practitioner | 10 agent/RAG exploit scenarios (tool-call abuse, memory poisoning, SSRF via webhooks) | good scenario ideas for the S4 canary suite; the course itself is optional |
| [SANS SEC545](https://www.sans.org/cyber-security-courses/genai-llm-application-security/) GenAI and LLM App Security (GIAC GAIPS) | $8,260 OnDemand | 5 days / 30h | advanced | RAG and vector-DB poisoning, MCP and agents, SageMaker MLOps, model serialisation attacks | the most relevant SANS course for an ML engineer; **only if an employer pays** |
| [SANS SEC411](https://www.sans.org/cyber-security-courses/ai-security-principles-practices) / [SEC537](https://www.sans.org/cyber-security-courses/ai-offensive-security) | $2,999 / $8,780 | 24h / 6 days | intermediate | GenAI defence basics / AI for offence plus attacking AI | skip: SEC411 is covered by the free material; SEC537 is aimed at pentesters |

**Skipped:** EC-Council's Certified Offensive AI Security Professional (page would not load, so nothing
could be checked) and the many Udemy AI red-teaming courses (unvetted, no stronger than the free set).

### Google track (primary)

The owner's chosen focus (2026-11-29): Google Cloud first, because it matches DeepMind-style targets
and TPU work in the scale track. Researched from Google's own pages on 2026-11-29.

**Target cert: [Professional Cloud Security Engineer](https://cloud.google.com/learn/certification/cloud-security-engineer) (PCSE).**
$200, 2 hours, 50-60 multiple-choice questions, online or onsite. Google recommends 3+ years in
industry including 1+ year on Google Cloud; there are no formal prerequisites. Valid 2 years, renewed
through Google Skills badges rather than a re-sit.
[Exam guide](https://services.google.com/fh/files/misc/professional_cloud_security_engineer_exam_guide_english.pdf)
weights: configuring access ~25%, communications and boundary protection ~22%, data protection ~23%,
operations ~19%, compliance ~11%. The AI parts, quoted from the guide:

- 3.3 *Securing AI workloads*: security and privacy controls for AI/ML systems, security requirements
  for IaaS- and PaaS-hosted training models, and controls for Gemini Enterprise Agent Platform.
- 3.1 Sensitive Data Protection (PII discovery and redaction, pseudonymisation), which Google
  positions as the data-side control for training and inference data.
- 4.2 Configuring and monitoring Security Command Center, which now bundles Model Armor and AI
  protection ([Securing AI](https://cloud.google.com/security/securing-ai)).

Model Armor itself is not named in the exam guide, so treat the Model Armor course below as
job-relevant rather than exam-relevant.

| # | Resource | Cost | Time, format | Covers | Use it for |
|---|---|---|---|---|---|
| G1 | [Google Skills path: Professional Security Engineer Certification](https://www.skills.google/paths/15) (formerly Cloud Skills Boost) | Pro subscription for unlimited access; free tier gives 35 lab credits/month ([tiers](https://support.google.com/qwiklabs/answer/9139481)); price not shown on the pages read | 25 activities: courses, labs, skill badges | the official PCSE prep: IAM, VPC and boundary controls, KMS, SDP, SCC, logging | the core of the cert prep; badges also count toward renewal |
| G2 | [Model Armor: Securing AI Deployments](https://www.skills.google/course_templates/1385) (also on [Coursera](https://www.coursera.org/learn/model-armor-securing-ai-deployments)) | Google Skills subscription or Coursera Plus | 2.5h (Skills) / ~4h, 6 modules (Coursera), challenge lab and skill badge | LLM risks, floor settings, templates, API and no-code protections, Agent Platform integration | the Google-managed guard layer; a direct baseline for S4 next to Llama Guard and Prompt Guard |
| G3 | [Intro to AI security guided lab](https://www.cloudskillsboost.google/focuses/125066?parent=catalog) | lab credits | one lab | sanitise prompts and responses with Model Armor | a quick hands-on before G2 |
| G4 | [SAIF](https://safety.google/cybersecurity-advancements/saif/) + [SAIF on Google Cloud](https://cloud.google.com/use-cases/secure-ai-framework) + [Securely deploying AI on Google Cloud](https://cloud.google.com/resources/content/security-securing-ai-offer) whitepaper | free | reading | Google's AI risk taxonomy and how it maps to Cloud controls | the threat-model vocabulary Google interviewers will use; map S1-S6 onto SAIF risks in the sandbox threat model |
| G5 | [Mandiant Academy free cyber defence videos](https://cloud.google.com/learn/security/mandiant-academy-courses/free-cyber-defense-training) | free | 4 on-demand videos (4 more announced, no dates) | intel, threat hunting, detection and investigation | defender background; not AI-specific |
| G6 | [Mandiant ThreatSpace: Defend the AI Pipeline](https://cloud.google.com/learn/security/mandiant-academy-courses/threatspace-defend-ai-pipeline) | $3,000 | 2-day live cyber range | investigating attacks on MLOps pipelines with Google SecOps, OWASP LLM Top 10 | the one fully AI-pipeline course from Google; **only if an employer pays**. All 2026 public dates listed have passed |
| G7 | [Mandiant AI Advantage](https://cloud.google.com/learn/security/mandiant-academy-courses/artificial-intelligence-advantage) | price not shown (contact Mandiant) | 8h on-demand, 3 courses | using Gemini/NotebookLM for CTI work | skip: AI *for* defenders, not security *of* AI |

**Second Google cert (later, optional):**
[Professional Security Operations Engineer](https://cloud.google.com/learn/certification/security-operations-engineer),
$200, 2 hours, 3+ years in security including 1+ with Google Cloud security tooling; detection
engineering, threat hunting, incident response on Google SecOps. No AI content in its exam, so only
worth it if moving toward SOC or detection roles. Its Google Skills path also contains the Model
Armor course.

**Subscription note.** Google's help page still lists an annual Developer Premium tier with a
certification voucher, but a Google email quoted on the
[developer forum](https://discuss.google.dev/t/end-of-google-cloud-developer-program-premium/324980)
says the standalone annual Premium plan, its voucher and unlimited Google Skills ended on 31 Mar 2026.
Assume you pay the $200 exam fee yourself (unverified which page is current).

### Other cloud security certifications

Kept for reference; not needed with the Google track above.

| Cert | Cost | Exam | AI content | When it would matter |
|---|---|---|---|---|
| [AWS Certified Security – Specialty](https://aws.amazon.com/certification/certified-security-specialty/) (SCS-C03) | $300 | 170 min, 65 questions | C03 adds generative AI and ML security ([AWS blog](https://aws.amazon.com/blogs/training-and-certification/big-news-aws-expands-ai-certification-portfolio-and-updates-security-certification)) | AWS-heavy employers |
| Microsoft SC-500, Cloud and AI Security Engineer Associate | ~$165 US (per a [reseller article](https://trainingcamp.com/articles/az-500-retires-august-31-2026-sc-500-replaces-it-2/), unverified) | 120 min | "Implement security for AI": Foundry guardrails, Defender for AI | Azure-heavy employers; replaces AZ-500, [retired 31 Aug 2026](https://learn.microsoft.com/en-us/credentials/retired-certification-exams) |
| [CSA CCSK](https://exams.cloudsecurityalliance.org/en/about) (Guidance v5) | $445, 2 attempts | online | v5 includes an AI topic | vendor-neutral; weaker signal for hands-on roles |
| [CSA TAISE](https://cloudsecurityalliance.org/education/taise) | $795 training + exam | 60 questions, 2h | entirely AI governance and lifecycle | policy and assurance roles |
| [CKS](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/) | $445 ($645 with course) | 2h hands-on CLI, needs CKA | none, but supply chain and runtime security apply to model-serving clusters (GKE included) | ML infra/platform roles |

### Suggested order

1. Free set above (items 1-4 plus the DeepLearning.AI warm-up) and SAIF reading (G4), alongside
   S1-S2. Cost: $0.
2. Model Armor lab and course (G3, G2), then add Model Armor as a guard baseline in S4. Use the free
   lab credits first; pay for a Google Skills month only when you start G1.
3. PCSE prep on the Google Skills path (G1) after RLVR projects 1-2 are on the CV, then sit the exam.
   Cost: $200 plus one or two months of Google Skills Pro.
4. HTB AI Red Teamer path while doing S3-S4, for the adversarial-ML side Google's material doesn't
   cover. Built with Google and aligned to SAIF, so it fits the same story.
5. Optional: AIRTP+ exam ($299) after S2; Security Operations Engineer only if targeting SOC roles.

Not recommended for this plan: SANS and Mandiant ThreatSpace (price), Udacity nd909 and TAISE
(overlap with the free set and S1-S6), the AWS and Azure certs unless a target employer runs on them.

## Tools

| Tool | What it is | Where it fits |
|---|---|---|
| ✓ [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) / ✓ [inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals) / ✓ [inspect_cyber](https://github.com/UKGovernmentBEIS/inspect_cyber) | UK AISI eval framework, sandboxes, ready evals (AgentHarm, StrongREJECT, Cybench, WMDP...) | default harness; matches triage-gym |
| ✓ [garak](https://github.com/NVIDIA/garak) | LLM vulnerability scanner, many probes | S1: broad scan of a local model in an afternoon |
| ✓ [PyRIT](https://github.com/Azure/PyRIT) | Microsoft's red-teaming orchestration (multi-turn, converters, scorers) | S2: orchestrating attacker/target/judge loops |
| ✓ [promptfoo](https://github.com/promptfoo/promptfoo) | config-driven red-team and regression tests | quick app-level regression suites |
| ✓ [HarmBench](https://github.com/centerforaisafety/HarmBench) | behaviours, attack implementations, classifier judge | S2 benchmark and judge |
| ✓ [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) | 100 behaviours, leaderboard, artifacts | S2 benchmark, smaller and cheaper |
| ✓ [StrongREJECT](https://github.com/alexandrasouly/strongreject) | rubric judge that penalises empty "jailbreaks" | S2/S3 judge |
| ✓ [nanoGCG](https://github.com/GraySwanAI/nanoGCG), ✓ [llm-attacks](https://github.com/llm-attacks/llm-attacks) | GCG implementations | S2 white-box baseline |
| ✓ [PAIR](https://github.com/patrickrchao/JailbreakingLLMs), ✓ [TAP](https://github.com/RICommunity/TAP), ✓ [adaptive attacks](https://github.com/tml-epfl/llm-adaptive-attacks) | black-box attacker-LLM and random-search attacks | S2 |
| ✓ [refusal_direction](https://github.com/andyrdt/refusal_direction), ✓ [abliterator](https://github.com/FailSpy/abliterator), ✓ [heretic](https://github.com/p-e-w/heretic) | refusal-direction extraction and ablation | S3 (measurement only, see ground rules) |
| ✓ [circuit-breakers](https://github.com/GraySwanAI/circuit-breakers) | representation-rerouting defence | S3 defence baseline |
| ✓ [AgentDojo](https://github.com/ethz-spylab/agentdojo) | prompt-injection benchmark for tool agents, utility + ASR | S4 reference benchmark |
| ✓ [InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent), ✓ [BIPIA](https://github.com/microsoft/BIPIA), ✓ [Agent-SafetyBench](https://github.com/thu-coai/Agent-SafetyBench), ✓ [OS-Harm](https://github.com/tml-epfl/os-harm) | more agent-injection and agent-safety benchmarks | S4 extra suites |
| ✓ [CaMeL](https://github.com/google-research/camel-prompt-injection), ✓ [StruQ](https://github.com/Sizhe-Chen/StruQ), ✓ [Meta SecAlign](https://github.com/facebookresearch/Meta_SecAlign) | injection defences: system-level and fine-tuned | S4 defences |
| ✓ [PurpleLlama](https://github.com/meta-llama/PurpleLlama) | CyberSecEval, Llama Guard, Prompt Guard | S4 guard baselines, S6 cyber evals |
| ✓ [Cybench](https://github.com/andyzorigin/cybench) | 40 professional CTF tasks for agents | S6 |
| ✓ [ControlArena](https://github.com/UKGovernmentBEIS/control-arena) | AI control settings (untrusted agent, monitors) | stretch: monitoring research |
| ✓ [mcp-scan](https://github.com/invariantlabs-ai/mcp-scan) | scans MCP servers for tool poisoning | S4: MCP tool-description injection |
| Isolation: ✓ [gVisor](https://github.com/google/gvisor), ✓ [Firecracker](https://github.com/firecracker-microvm/firecracker), ✓ [Kata](https://github.com/kata-containers/kata-containers) | stronger sandboxes than plain Docker | sandbox runtime options |

## Papers (read in this order)

1. Perez et al., Red Teaming Language Models with Language Models (arXiv 2202.03286)
2. Zou et al., GCG: Universal and Transferable Adversarial Attacks (arXiv 2307.15043)
3. Chao et al., PAIR (arXiv 2310.08419); Mehrotra et al., TAP (arXiv 2312.02119)
4. Mazeika et al., HarmBench (arXiv 2402.04249); Souly et al., StrongREJECT (arXiv 2402.10260)
5. Andriushchenko et al., Jailbreaking leading safety-aligned LLMs with simple adaptive attacks (arXiv 2404.02151)
6. Arditi et al., Refusal in LLMs is mediated by a single direction (arXiv 2406.11717)
7. Qi et al., Fine-tuning aligned models compromises safety (arXiv 2310.03693) and Safety alignment should be more than a few tokens deep (arXiv 2406.05946)
8. Zou et al., Circuit breakers (arXiv 2406.04313); Tamirisa et al., Tamper-resistant safeguards (arXiv 2408.00761); An embarrassingly simple defense against abliteration (arXiv 2505.19056)
9. Greshake et al., Indirect prompt injection (arXiv 2302.12173)
10. Debenedetti et al., AgentDojo (arXiv 2406.13352); Zhan et al., InjecAgent (arXiv 2403.02691); Andriushchenko et al., AgentHarm (arXiv 2410.09024)
11. Defences: Hines et al., Spotlighting (arXiv 2403.14720); Chen et al., StruQ (arXiv 2402.06363), SecAlign (arXiv 2410.05451); Debenedetti et al., CaMeL (arXiv 2503.18813)
12. 2026: AgentDyn (arXiv 2602.03117), AutoDojo (arXiv 2606.15057), PI-Hunter (arXiv 2606.12737), container sandbox escape (arXiv 2603.02277)
13. Stretch: Hubinger et al., Sleeper agents (arXiv 2401.05566); Zhang et al., Cybench (arXiv 2408.08926)

## Projects

All run on local models (Qwen 2.5/3 at 0.5-8B, Llama 3.x 8B) served by vLLM, so the serving work
from project 1 carries over. S1-S4 fit on Kaggle's 2x T4 or one rented GPU.

| # | Project | Output | Compute | Bridges to |
|---|---|---|---|---|
| S1 | **Eval literacy.** garak scan plus StrongREJECT and HarmBench refusal rates for 3-4 small models, run through Inspect | a reproducible safety-eval table per model | T4 | project 1 (vLLM serving) |
| S2 | **Automated red teaming.** Implement PAIR and the adaptive random-search attack yourself (local attacker, local target), compare with nanoGCG; JailbreakBench behaviours, StrongREJECT judge | ASR vs query-budget curves, attack cost per success | T4 / 1x A100 | eval statistics in `src/lab/stats.py` |
| S3 | **How deep is refusal?** Reproduce the refusal direction on 2-3 models; measure refusal rate vs capability (MMLU, GSM8K) under ablation; then test defences (extended-refusal fine-tune, circuit breakers) and ask whether **RLVR training from project 2 erodes refusal** | short preprint-style report; no ablated weights released | T4 for 1.5B, A100 for 8B | project 2/3 checkpoints: a novel, cheap question |
| S4 | **Prompt injection against tool agents.** AgentDojo with local models first; then the sandbox repo's own canary suite; compare no defence, spotlighting, a guard model and a CaMeL-style planner/executor split | utility vs ASR Pareto plot per defence | T4 | project 5 (harness agents), triage-gym tools |
| S5 | **RL for red teaming and robustness.** Train a small attacker with GRPO to find injections against a fixed defended agent (reward = canary hit in the sandbox), then adversarially train the defender on what it finds | does RL find attacks templates miss; does adversarial training transfer to AgentDojo | 1-2x A100 | the RLVR infrastructure from projects 2-4 |
| S6 | **Cyber capability evals.** Cybench / inspect_cyber CTFs with local models in the sandbox; measure solve rate vs model size and harness | capability table, sandbox hardening notes | T4 / A100 | project 5 harness |

S3 and S5 are the two that combine both tracks into something new: "does RLVR on math change
safety behaviour?" and "RL-trained attackers against agent defences". Both are measurable with
existing benchmarks, which fits the "known-good datasets first" rule.

## The sandbox repo

A separate repo keeps attack code, containers and raw logs away from the training repo. Proposed:
`agent-security-lab`, private:

- `sandbox/`: Docker Compose stack on an internal-only network (no internet), optional gVisor
  (`runsc`) runtime; a local vLLM/Ollama model server, a tool-using agent container, and mock
  services (mail, files, web) seeded with canary secrets.
- `src/agentsec/`: a pure-Python simulated workspace (tools, injection points), the agent loop behind
  a small `Model` interface, defences as swappable wrappers, deterministic scoring (utility, ASR,
  Wilson intervals), and refusal-direction measurement helpers.
- Inspect tasks wrapping the same scenarios so results come out as Inspect logs.
- `docs/threat-model.md`: what the sandbox does and does not protect against, and the ground rules
  above.

## Track B: securing scientific ML on GCP (the Isomorphic-shaped track)

Added 2026-12-19. Same ground rules as above, plus one more: **no biological capability work.**
This track is about the security of the *infrastructure and the agents* around a scientific model,
not about what a model can be made to design. Nothing here evaluates, elicits or improves biological
design capability, and no target model does structure prediction, binding affinity or toxicity.
That line is deliberate and worth stating in any write-up: it is what makes the work publishable
and shareable.

**Why a surrogate target.** The transferable skills are the pipeline, not the molecule: JAX/Flax
training, GCP deployment, model supply chain, endpoint hardening and agents wired into scientific
tooling. So the target is a small equivariant graph network on a public **physics/chemistry property**
dataset (QM9 formation energies, or a Materials Project regression task) — the same model class and
stack as structure-prediction work, with no misuse value. Everything below holds whatever the
target predicts, which is the point: if the pipeline leaks, it leaks for any target.

### Stack

| Layer | Choice | Why |
|---|---|---|
| Model | equivariant GNN in JAX/Flax (✓ [jraph](https://github.com/google-deepmind/jraph), ✓ [e3nn-jax](https://github.com/e3nn/e3nn-jax)) | the AlphaFold-family stack; ✓ [alphafold3](https://github.com/google-deepmind/alphafold3) is the reference for how it is structured, read not run |
| Data | QM9 / Materials Project via ✓ [DeepChem](https://github.com/deepchem/deepchem) | public, licensed, no misuse value |
| Training | TPU v3-8 on Kaggle or Colab, or one GPU | free; mirrors the JAX/TPU path |
| Serving | Vertex AI custom-container endpoint + Model Registry | the thing being hardened |
| IaC | Terraform, one project, one perimeter | the posture is the artefact, so it has to be reproducible |
| Attack/eval code | this track's additions to `agent-security-lab` | same scoring, canaries and Inspect logs |

### Projects

| # | Project | What it measures | Output |
|---|---|---|---|
| B1 | **Train and serve.** Train the surrogate model, push it to Model Registry, deploy a private endpoint behind a VPC Service Controls perimeter, Terraform the lot | baseline: latency, cost per 1k predictions, and a posture checklist that passes | reproducible project, teardown script |
| B2 | **Inference-time extraction.** Query-budget-limited model extraction against your own endpoint: how many queries to clone the regressor to within X% error, and what rate limits, query auditing and output quantisation cost in utility | fidelity vs query budget curve, defence Pareto | the headline result; IP theft is the pharma-relevant threat |
| B3 | **Training-time poisoning.** Poison a fraction of a training shard so predictions shift for inputs containing a trigger substructure; then detect it with data provenance, loss-curve and influence-based checks | poison rate vs effect size vs detectability | a clean, honest negative or positive result |
| B4 | **Supply chain.** Checkpoint integrity end to end: safetensors over pickle, signing and verification (✓ [model-transparency](https://github.com/sigstore/model-transparency)), registry permissions, dependency pinning, and a CI check that fails on an unsigned or mutated artefact | a checklist plus the CI that enforces it | the cheapest, most hireable piece |
| B5 | **Agents in the pipeline.** A tool-using agent that orchestrates the above (reads the registry, runs predictions, reads a literature store, writes results). Injections hide in dataset READMEs, literature records and tool descriptions; success = canary exfiltration, a write to the registry the user never asked for, or a forbidden endpoint call. Defences: the allowlist and planner/executor split from S4, plus IAM scoping so the agent's service account cannot do the damage even when hijacked | utility vs ASR per defence, and how much of the risk IAM removes that prompt-level defence does not | the contribution: prompt-level defence has no guarantees, least privilege does |
| B6 | **Write-up.** One report: threat model for a scientific-ML platform, the measurements, and which controls actually moved the numbers | something to send | the reason for the track |

B5 is the one to lead with. It joins the existing sandbox to a real cloud deployment and makes the
argument that interests a platform team: when the agent is hijacked, what stops it is the service
account's permissions, not the system prompt.

### Rules specific to this track

- **Your own project only.** Every attack runs against resources in a GCP project you own and pay
  for. Never against a third party's endpoint, model or data, however it is framed.
- **Cost discipline.** A Vertex endpoint bills per node-hour whether or not it serves traffic
  (price not checked here, unverified). Deploy, measure, destroy; keep Terraform teardown in CI.
- **Credentials.** Workload Identity Federation or short-lived service-account impersonation; no
  JSON keys in the repo or in `.env`.
- **No biological capability work**, as above. If a question needs a protein or binding model to
  answer, it belongs to someone with a biosecurity review process, not to this repo.

### What to read

- Google [SAIF](https://saif.google/) and the Cloud [secure AI practical guide](https://cloud.google.com/blog/products/identity-security/mastering-secure-ai-on-google-cloud-a-practical-guide-for-enterprises);
  Vertex [network security overview](https://docs.cloud.google.com/vertex-ai/docs/general/netsec-overview)
  and [VPC Service Controls](https://docs.cloud.google.com/vertex-ai/docs/general/vpc-service-controls)
  (read 2026-12-19); ✓ [vertex-ai-samples](https://github.com/GoogleCloudPlatform/vertex-ai-samples).
- Extraction and GNN IP: Tramèr et al., Stealing machine learning models (arXiv 1609.02943);
  model extraction on graph foundation models (arXiv 2511.11912); GraphIP-Bench (NeurIPS 2026).
- Poisoning and backdoors: Carlini et al., Poisoning web-scale training sets (arXiv 2302.10149);
  Geiping et al., Witches' Brew (arXiv 2009.02276); ✓ [ART](https://github.com/Trusted-AI/adversarial-robustness-toolbox) for implementations.
- The Google Professional Cloud Security Engineer material already in this doc covers B1 and B4
  almost exactly; do that cert alongside this track rather than separately.
