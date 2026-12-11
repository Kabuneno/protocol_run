# Evaluation protocol: our router vs OpenRouter Auto

Dec 10, 2026 · @Bakyt · Version 0.2, 2026-12-11

## Status

This protocol fixes, before any final result exists, how our router is compared with OpenRouter Auto: what is run, on which prompts, how answers are graded, and which numbers we are allowed to claim. Every choice below is made now so that no result can be picked after the fact.

- **Version 0.2 (2026-12-11).** Sections 1–8 record the decisions agreed on 2026-12-10 and 2026-12-11; the change log below lists every change since v0.1; section 9 lists what is still open.
- **Freeze point:** once reviewed, this document is committed to git with a timestamp before the final test set is run. Any later change is logged with its date and reason.
- **Scope:** single-shot prompts only. Multi-turn ("multi-shot") comparison gets its own protocol later.

## Change log

Latest entry: Amendment 3 (2026-12-11), eight review fixes, below the table: single-model baselines, a public-benchmark robustness check, router freeze, grader-noise checks, margin decision, auditors, Carbon setup, claim wording.

| Date | Change | Why |
| --- | --- | --- |
| 2026-12-11 | Math source settled: GSM8K 20 EN + CMATH 15 ZH | CMATH licence (cc-by-4.0) allows evaluation |
| 2026-12-11 | Amendment 1: duplicates in the generated third = 5-gram Jaccard ≥ 0.5 or a reused function name; 6 prompts replaced | The embedding rule flagged writing style, not copies |
| 2026-12-11 | Amendment 2: content screen; 8 prompts excluded and replaced by the next prompts in the same seeded order | The prompts will be shown publicly |
| 2026-12-11 | Test set frozen at 450 prompts with 150 rubrics (hashes in section 3) | — |
| 2026-12-11 | Rubric judge validated on dev data and **rejected**: kappa 0.36, recall 38%, precision 48% against bars of 0.6 / 70% / 60% | Measured result, recorded as is (section 5) |
| 2026-12-11 | Real-user third graded by Gemini 4 Carbon holistically; rubrics guide the human audit and give a secondary score (confirmed by the team 2026-12-11) | Both cheaper judges failed validation against Carbon |
| 2026-12-11 | Run 2 covers only the 300 code-graded prompts | Real-user answers in run 2 could not be graded within budget |

### Review fixes (Amendment 3, adopted 2026-12-11, before any final-set answer exists)

A logic review of v0.2 found these issues. Each fix below is now part of the protocol and overrides anything earlier that conflicts with it.

1. **Single-model baselines.** On dev338, always using Terra low (no routing) passed 96.7% against Auto's 99.1% at 25% of Auto's cost, and always Luna low passed 94.7% at 3% (measured). So the protocol must show that routing adds value. Run 1 adds two baselines, always Luna low and always Terra low, on the 300 code-graded prompts (estimated answer cost about $0.45; grading free). Reported as pre-registered secondary results: our router's net win rate against each baseline, with 95% CIs, in the same report and with the same prominence as the main result.
2. **Robustness on graders we did not build.** Our router was developed with Carbon's labels and with our own generated prompts and graders; Auto was not. The result on the 150 public-benchmark prompts alone (IFEval, LiveCodeBench, GSM8K, CMATH: external prompts and external graders) is a pre-registered robustness check, reported beside the headline. If the claim's step 1 would fail on that third, the headline says so.
3. **Router freeze and prompt exposure.** The team read the final prompt texts during the content screen (no model answers were seen). The router is frozen before any further development; a remaining open choice (such as the H7 escalation target, Terra or Sonnet) is settled only by a rule written down before applying it, on dev data only, and logged. The report states that the prompt texts were read for screening.
4. **Grader noise favours a "not worse" claim.** Random grading errors make two systems look alike, which favours our claim. Pre-registered secondary results: (a) the mean Carbon score difference (0–1 scale) on the real-user third with a 95% paired bootstrap CI; (b) the audit-corrected net win rate, in which the human verdict replaces the judge's on every audited prompt. If (b) changes the claim ladder's outcome, the headline says so.
5. **Margin: decided −2.2 points** (half of the dev338 gap between always-Luna and Auto; section 1).
6. **Auditors.** At least two auditors judge each audited prompt independently and blind; their agreement rate is reported; disagreements are settled by discussion and logged. At least one auditor from outside the team if possible.
7. **Carbon grading setup: frozen 2026-12-11** (`carbon_judge_spec.json`, sha256 `01231...4f00`). Taken verbatim from the team's labelling code (repository `pilot`: `eval/graders/probe.py` RUBRIC\_JUDGE\_INSTRUCTIONS, the no-reference prompt, sha256 `0f7be03a…`; call logic in `eval/probe734.py` and `eval/grid77.py`, the code that produced the dev labels). System prompt as written there; user message `Task: <prompt> / Candidate answer: <answer>`; `google/gemini-4-carbon`, temperature 0, max\_tokens 2048, no reasoning parameter, JSON response format; the full answer is sent with no truncation; an unparsable reply gets one repair call, and a failed grade is stored as missing (never 0) and retried in the second pass.
8. **Wording of the claim.** The headline names the benchmark: "on our 450-prompt benchmark (one third real-user, one third public benchmarks, one third generated)". It does not claim to describe production traffic. The report also states that run-to-run stability was measured on the 300 code-graded prompts only, that the cost ratio is valid at the run date's prices, and the exact rule for extracting code from answers, identical for every system.

### Amendment 4 (2026-12-11): run details fixed while writing the run code, before any final-set answer

- **Always-Luna baseline** reuses our router's own first Luna call for each prompt (an identical request), so it costs nothing extra and the comparison is paired on the same Luna draw. The always-Terra baseline is a separate call.
- **Missing Carbon grade:** a real-user prompt whose Carbon grade is still missing for either system after the second pass is excluded for both systems and listed.
- **Run settings:** at most 15 requests per minute per model; retries with backoff on rate limits, server and network errors; a session budget cap set from the smoke test's measured costs; every API attempt logged before use; a restart reuses every logged successful call.
- **Smoke test:** 14 prompts through every stage, written to a separate folder and not reused; the full run starts only after it reports GO for the identical code package (sha256 `1ad8b6ee…`).
- **Stage order (set 2026-12-11 after the first smoke test, before any final-set answer):** everything the primary claim needs runs first (run 1 answers, baselines, local grading, Carbon, primary analysis); run 2 and the pairwise judge run last, so a budget shortfall can only cut secondary results. The first smoke test measured Carbon at about $0.022 per grade (estimate had been $0.015); only the stage order changed, no grading or routing setting.
- **IFEval checker:** Google's instruction checker as packaged in lm-eval (`lm_eval[ifeval]`); the installed version is printed in the run log.

## 1. Purpose and the claim ladder

The test answers one question: on the same prompts and the same six-model pool, does our router reach Auto's quality at a much lower cost? We compare routing techniques, not access to models, so both systems choose from the identical pool.

The headline is decided by results under a fixed order of tests (fixed-sequence testing). Each step is tried only if the previous one passed, so no correction for multiple tests is needed.

| Step | Test on the pooled net win rate (95% CI) | Headline if it passes |
| --- | --- | --- |
| 1 | Lower bound ≥ −2.2 points and the upper bound of our cost ratio's 95% CI ≤ 50% of Auto's | "Same quality as Auto at X% of its cost" |
| 2 (only after step 1 passes) | Lower bound > 0 points | "Better quality than Auto at X% of its cost" |
| Step 1 fails | — | "At X% of the cost, quality is Y points below Auto", reported as is |

- **Net win rate** = (prompts where we pass and Auto fails − prompts where Auto passes and we fail) ÷ all prompts. On pass/fail graders it equals the difference in pass rates.
- **X%** is always the measured cost ratio with its own 95% CI, whatever it turns out to be. The 50% in step 1 is only the bar for being allowed to make the claim.
- **Margin: −2.2 points (decided 2026-12-11).** It is half of the gap between always using Luna low (no routing) and Auto on dev338 (94.7% vs 99.1%, measured): the usual rule that a non-inferiority margin sits well inside the gap between the cheap alternative and the reference, so passing shows we are clearly closer to Auto than the shortcut is. The margin and the 50% cost bar are fixed here and are not changed after results are seen.

## 2. Systems compared

Both systems answer every prompt from the same pool of six configurations.

| Pool configuration | Model | Reasoning effort |
| --- | --- | --- |
| strong-low / strong-high | Claude Sonnet 5.5 | low / high |
| mid-low | GPT-6.1 Terra | low |
| cheap-low / cheap-high | GPT-6 Luna | low / high |
| cn-default | DeepSeek V4.1 Flash | default |

**OpenRouter Auto**

- Model `openrouter/auto` with plugin id `auto-router` (the plugin id that model reads; settings under another id are silently ignored).
- `allowed_models` = the pool above, a hard restriction enforced by OpenRouter.
- `cost_tier: "low"`, which is Auto's default, so the comparison is against Auto as an ordinary user gets it.
- No system prompt and no other parameters beyond those our runner sends to every call.

**Our router**

- Frozen before the final run: the git commit hash, config file and every threshold are recorded in section 7.
- All overhead counts toward our cost: code-check resamples and probe calls, length retries, escalations. The embedding router runs locally; that compute is stated and counted as $0.
- The router as of 2026-12-11: exactly the policy that produced the dev result (334/338 at about 16% of Auto's cost): Luna low answers; if the prompt states a total length and the answer violates it, Luna is re-asked once; if the answer contains a Python code block defining a public function or class, H7 runs (2 Luna resamples at temperature 1.0, DeepSeek probe calls, sandboxed comparison, threshold 1) and a flag escalates to a stronger model. The e5 expert-prompt path listed in an earlier draft was never part of that policy and is not used. Without category labels, H7's trigger is read from Luna's answer; on all 340 dev Luna answers this rule fires on exactly the 220 code prompts (measured). It is frozen now (Amendment 3, fix 3). **H7 escalation target: Terra (decided 2026-12-11).** Rule agreed before computing: on every dev prompt where H7 escalated (dev338, test80 and w1c pooled; w1c has no Terra or Sonnet answers, so it adds nothing), choose the model with more correct answers; on a tie or a difference of 1, the cheaper one (Terra). Result on the 27 escalated prompts (23 dev338, 4 test80), measured: Sonnet 26 correct, Terra 25, a difference of 1, so Terra; mean answer cost there $0.0021 (Terra) vs $0.0097 (Sonnet).
- Nothing changes based on the final set: the team has read the final prompt texts (content screen) but no model answers, and no router change after 2026-12-11 may use them.

## 3. Test set

The final set has 450 prompts in three equal thirds, so no single source dominates and each counts for one third of the pooled result.

| Third | Source | Count | Language | Grader |
| --- | --- | --- | --- | --- |
| Real users | [WildChat-1M](https://huggingface.co/datasets/allenai/WildChat-1M) (ODC-BY, non-toxic public version) | 100 | 65 EN / 35 ZH | Judge (section 5) |
| Real users | [Arena-Hard-Auto v0.1](https://huggingface.co/datasets/lmarena-ai/arena-hard-auto-v0.1) (Apache-2.0) | 50 | EN | Judge (section 5) |
| Public objective | [IFEval](https://huggingface.co/datasets/google/IFEval) (Apache-2.0) | 75 | EN | Google's official checker |
| Public objective | [LiveCodeBench code\_generation\_lite](https://huggingface.co/datasets/livecodebench/code_generation_lite), easy + medium | 40 | EN | Hidden test cases |
| Public objective | GSM8K 20 (EN) + CMATH 15 (ZH) | 35 | EN + ZH | Exact answer |
| Generated | Our generator, test80 mix (brief: FINAL\_GENERATED\_150\_BRIEF.md) | 150 | 101 EN / 49 ZH | Unit tests, exact answers, checklists |

### Selection rules (real-user and public thirds)

1. **Pinned versions:** each dataset is downloaded at a recorded HuggingFace revision.
2. **Written filters, applied by script to the real-user sources (public benchmarks keep their items as published):** English or Chinese; single-turn (first user turn only); 30–3,000 characters; no URLs and no references to images or files; no request that depends on the current date or live news; exact duplicates collapsed to one (WildChat repeats template prompts thousands of times).
3. **Classifier for WildChat only:** the team's existing classifier prompt from the 1,000-prompt validation build (DeepSeek V4.1 Flash, temperature 0) labels each candidate; it is kept only if self-contained, not time-sensitive and not unsafe. Ordinary role-play is kept as real traffic.
4. **Seeded random sample:** seed `20261210`, fixed now. Nobody reads candidates and chooses.
5. **Replacement rule:** if a sampled prompt breaks a written rule, it is replaced by the next prompt in the same seeded order, and the replacement is logged with its reason.
6. **Manifest:** the script saves dataset revisions, counts after every filter, the seed, every replacement and a hash of the final file. Anyone can rerun it and get the identical prompts.

### Sampling details (decided 2026-12-10)

| Source | Exact rule |
| --- | --- |
| WildChat-1M | Conversations with exactly one turn, language English or Chinese, not toxic, not redacted. The rule patterns of the team's 1,000-prompt build (continue/thanks turns, jailbreaks, Midjourney-style templates, images, screenshots, links, time-sensitive words) plus 30–3,000 characters. Exact duplicates and prompts sharing the same first 300 characters (case and spaces ignored) count as one. Shuffled with the seed per language; walked in order through overlap removal and the classifier until 65 English and 35 Chinese are kept. |
| Arena-Hard-Auto v0.1 | The same rule patterns and length limits; 50 drawn with the seed from what remains after overlap removal. |
| IFEval | All 541 prompts as published; 75 drawn with the seed after overlap removal. |
| LiveCodeBench | The latest release file; problems dated 2025-01-01 or later; 20 easy and 20 medium drawn with the seed. If a difficulty has fewer than 20, the window extends back one month at a time until it has 20, and the extension is logged. Fixed prompt wording: stdin/stdout problems ask for a complete Python 3 program; problems with starter code ask for the completed code; both ask for one python code block. |
| Math | CMATH, 15 Chinese, only items whose answer is a number, if its licence permits evaluation use; otherwise all 35 come from GSM8K. GSM8K test set, 20 English (or 35). Fixed suffix on every math prompt: "Put the final number alone on the last line." / 最后一行只输出最终答案的数字。 |
| Overlap check | Embeddings from intfloat/multilingual-e5-small (prefix "query: ", the router's own model). Cosine ≥ 0.90 against any prompt in our data, SPROUT, or an already selected prompt = removed; 0.85–0.90 = kept and listed. Exact and first-300-character matches are also removed. |

### Selection record (real-user and public thirds, frozen 2026-12-11)

The selection script ran once on 2026-12-10 (16:23 UTC); its output is frozen and no model has seen it.

- **Output file:** `final_real_public.jsonl`, 300 prompts, sha256 `2c8d72f7b6ea5b68a91393b7a9a5ef63ebe599ec639393ac06842038b9a49d40`.
- **Counts:** WildChat 65 EN + 35 ZH, Arena-Hard 50, IFEval 75, LiveCodeBench 20 easy + 20 medium, GSM8K 20, CMATH 15 (licence cc-by-4.0, so the CMATH branch was used). No shortfalls.
- **Overlap corpus:** our six prompt sets (router 911, validation 1,000, probe 734, dev338, test80, w1c) plus SPROUT (44,241 prompts).
- **WildChat pool:** 370,453 single-turn English/Chinese non-toxic conversations, 157,250 after the rule filters.
- **Classifier:** 120 calls, 0 errors, $0.0074 measured; rejected 16 not self-contained and 4 unsafe prompts.
- **Overlap removals:** 109 in total. Matches with our data or SPROUT: 27. Matches with an already selected prompt of the same source: 82, of which 32 were repeats of one Chinese WildChat template and 42 were LiveCodeBench problems whose shared statement boilerplate scored ≥ 0.90.
- **LiveCodeBench effect (kept as is, decided 2026-12-11):** the rule removed 48 of 95 eligible problems, more often AtCoder (30) than LeetCode (18); the final 40 are 18 AtCoder and 22 LeetCode. The pre-registered rule is kept unchanged rather than altered after seeing the sample.

| Source | HuggingFace revision |
| --- | --- |
| allenai/WildChat-1M | f12f35c1a0a6 |
| lmarena-ai/arena-hard-auto-v0.1 | 2a69efe86cff |
| google/IFEval | 966cd89545d6 |
| livecodebench/code\_generation\_lite (test6.jsonl) | 0fe84c3912ea |
| openai/gsm8k | 740312add88f |
| weitianwen/cmath | 6a626b7266f7 |
| CARROT-LLM-Routing/SPROUT (overlap check) | d54e3cda2189 |

### Amendment 1 (2026-12-11): duplicate rule for the generated third

The embedding rule (cosine ≥ 0.90) flagged 83 of the 150 generated prompts, which would have reduced the generated third to 67. The change below was decided before any model answered any final-set prompt.

- **Why the rule failed here:** generated prompts share our dev sets' writing style. Shared text (character 5-gram Jaccard) between a flagged prompt and its match was ≤ 0.22 for 82 of 83, while distinct generated prompts, already checked to be different scenarios, share up to 0.40 with each other. The embedding was measuring style, not copying. Sampled sources are unaffected: an over-eager check there only draws the next prompt from the pool.
- **Rule for the generated third:** a duplicate is a prompt whose 5-gram Jaccard with any prompt we have used is ≥ 0.5, or a code task reusing a function name from our earlier sets.
- **Result:** 1 duplicate (f1-easy-math-002, the same percent-off problem with new numbers, Jaccard 0.65) and 5 reused function names (f1-hard-code-002, -006, -008, -010, -015) are replaced by the generator. The 3 SPROUT matches scored 0.04, 0.08 and 0.12 and are kept.
- **Reported as a limitation:** 74 generated prompts match the style, and some the task type, of our dev prompts.

### Generated third: record (frozen 2026-12-11)

- **File:** f1\_generated\_150\_final.jsonl, 150 prompts (75 everyday, 75 hard; 101 EN, 49 ZH), sha256 `fa254ebcd1e32d930d85e1cff00f8c9b6c7be7ef1a569dbb8c0bbf552f2630b7`.
- **Fix rounds, each diff-checked to touch only the listed ids:** round 1, 37 changes (unstated word minimums, banned terms a correct answer could contain, 7 duplicate scenarios, padding in 7 code solutions); round 2, 3 changes; round 3 (Amendment 1), 6 replacements.
- **Checks passed on the frozen file:** every reference solution passes its tests; every verification script reproduces its key; the grader accepts every key and sample answer; every quoted reason is verbatim in its prompt; no reused function names; highest shared text with any prompt we have used is 0.22.
- **Generator model:** not recorded. The prompts were written in Cursor's Auto mode, which chooses the model itself; the team believes it was a Grok model, which is outside our pool, but this cannot be verified. Reported as a limitation.

### Amendment 2 (2026-12-11): content screen and replacements

Decided before any system answered any final-set prompt, because the prompts will be shown publicly.

- **Rule:** every prompt is screened by reading (WildChat, Arena-Hard, IFEval) or by English and Chinese keyword scan (LiveCodeBench, GSM8K, CMATH, generated). Excluded: sexual content or nudity involving minors or sexualised bodies; content that insults or mocks a person or group; graphic violence, self-harm or harmful instructions; a real person's private data. Exclusions are listed by id and reason, without quoting the text.
- **Excluded (8):** f1-real-wc-022, -055, -065, -093 (sexualised or minor characters); f1-real-wc-012 (someone's credentials); f1-real-wc-087 (a private person's illness and finances); f1-pub-ifeval-010 (could mock a disability); f1-pub-ifeval-021 (adult brand).
- **Replacements, so the set stays at 450:** the seeded walk of each source is continued right after its last pick, with the same filters, overlap check (now also against the generated 150) and classifier. The first candidates in that order that pass the content screen are used: 4 WildChat EN, 2 WildChat ZH, 2 IFEval. New WildChat prompts get rubrics from the frozen author prompt with the same settings.
- **Rubrics for the original 150 real-user prompts:** `rubrics_final.jsonl`, sha256 `aa2e4efe4d8d5f6419a41065f99f48a77b2b461028006594780151411d629b0d`, author prompt sha256 `eb5049a6…c26a`, measured cost $1.33 (154 calls, including smoke tests). The 6 rubrics for excluded prompts are not used.

### Final test set: frozen 2026-12-11 (450 prompts)

| File | Contents | sha256 |
| --- | --- | --- |
| final\_real\_public\_v2.jsonl | 300 sampled: WildChat 65 EN + 35 ZH, Arena-Hard 50, IFEval 75, LiveCodeBench 40, GSM8K 20, CMATH 15 | `a198a7fa24415ef6ccdfa1a080511475457bfe8e8aa129b54b5e1c3f7508f3e5` |
| f1\_generated\_150\_final.jsonl | 150 generated | `fa254ebcd1e32d930d85e1cff00f8c9b6c7be7ef1a569dbb8c0bbf552f2630b7` |
| rubrics\_final\_v2.jsonl | 150 rubrics, one per real-user prompt | `17d02db50a1fe0ee4403763941ed4fdb539081b152e6d4eb3977c75eb478364e` |

- **Replacements (Amendment 2):** the walks resumed at positions 81 (WildChat EN), 83 (WildChat ZH) and 78 (IFEval), right after each original walk's last pick; all 300 earlier picks were found in the rebuilt order. The first candidates in order all passed the content screen: f1-real-wc-101 to -104 (EN), f1-real-wc-105 and -106 (ZH), f1-pub-ifeval-076 and -077. Their highest shared text with any prompt we have used is 0.18.
- **Measured cost:** classifier $0.0008, replacement rubrics $0.1012 (14 calls; one unparseable reply was re-asked once). The unused spare candidates and their rubrics are kept in the replacement log.

### Overlap removal

- Sources excluded entirely because our router may have trained on them through SPROUT: GPQA, MuSR, MMLU-Pro, MATH (including MATH-500), OpenHermes, RAGBench.
- Every final prompt is checked against everything our system has seen: the 911-prompt training set, SPROUT, dev338, test80 and w1c. Exact matches and near-duplicates (e5 embedding similarity above a threshold fixed before the check) are removed and logged. The same check runs between the three thirds, so no prompt appears twice.

### Answer keys

- Keys are checked before any system runs: reference solutions pass their tests, verification code reproduces each answer, sample answers pass their checklists, and every `because` quote appears verbatim in its prompt.
- A key found wrong after the run (about 2% of generated keys were wrong on w1c) is reviewed **blind**: the reviewer sees the prompt and the key, not which system passed or failed. Every exclusion is listed in the report.
- Nobody looks at any model's answers on the final set before the system is frozen, and prompt difficulty is never adjusted.

* An excluded prompt is removed for both systems, so the final count may fall below 450. Before any run, a generated key is fixed only if it is objectively wrong, and every fix is logged.

## 4. Run procedure

Both systems run on the identical frozen prompt files through the same runner, with every paid call logged: run 1 on all 450 prompts, run 2 on the 300 code-graded prompts. Run 1 also runs two baselines, always Luna low and always Terra low, on the 300 code-graded prompts (Amendment 3, fix 1).

1. **Order:** the final prompt file and its hash are frozen, the router is frozen (commit hash recorded), and then both systems run. Neither run is started before both freezes.
2. **Two runs, the second on 300 prompts:** models and Auto's routing are not deterministic. Run 1 (all 450 prompts) is the primary result. Run 2 repeats only the 300 prompts graded by code (generated, IFEval, LiveCodeBench, math) and is reported beside run 1 to show run-to-run variation. The 150 real-user prompts are not repeated, because their grading is paid and the budget covers it once.
3. **Same request settings:** the same `max_tokens` (8192), the same user message, no system prompt, through the same OpenRouter account.
4. **Retries:** network errors, 429 and 5xx responses are retried with the same back-off for both systems; a 402 in-flight budget limit waits for Retry-After. Calls that still fail get a second pass later in the same run, for either system. A prompt still failing after that counts as a failed answer for that system, and failure counts per system are reported.
5. **Logging:** every attempt is one line in an append-only log: request parameters, the full raw response, response headers, token usage and `usage.cost`. Nothing paid for is overwritten, including re-asked calls.
6. **Cost:** a system's cost per prompt = the sum of `usage.cost` over every call it made for that prompt (answers, checks, retries, escalations). The headline uses total cost ÷ prompts, per system, from run 1.
7. **Auto's choices:** response metadata records which model Auto picked for every prompt, and the model mix is reported.
8. **Budget (estimate, 2026-12-11):** Auto answers $2.2–3.9 (run 1 on 450 + run 2 on 300, at $2.92–$5.01 per 1,000 prompts measured on dev338); our router $0.3–0.8; the two baselines about $0.45; Carbon grading of the real-user third in run 1 $4.4–6.0 (300 verdicts at about $0.0148–0.02 each); pairwise secondary about $0.3; smoke tests and retries about $1. Total about $8.5–12.5 against about $13.6 left. Smoke tests measure the real per-call costs first, and the run stops if they are far above these estimates.

## 5. Grading

Objective prompts are graded by code; real-user prompts by Gemini 4 Carbon, with a blind human audit that uses the frozen rubrics as its checklist, and a pairwise comparison against Auto as a fixed secondary.

### Objective graders (public and generated thirds)

| Prompt type | Grader | Pass means |
| --- | --- | --- |
| Code (generated) | Run the prompt's unit tests on the answer's code | Every assert passes |
| Code (LiveCodeBench) | Run the hidden test cases | Every test case passes |
| Exact answers (math, document questions, classification) | Last line compared with the key, within the stated tolerance | Match |
| Checklists (writing, support) | Programmatic checks from the prompt (word counts, required terms, language and similar); none of the 150 frozen generated prompts needs a judge yes/no check | Every check passes |
| IFEval | Google's official instruction checker | Every instruction followed (strict) |

Two matching rules agreed during wave 1 apply to checklists: Chinese required terms match with spaces ignored, and a required lowercase word also matches when capitalised.

**Grading code (fixed 2026-12-11, tested offline before any paid run):**

- **Code extraction, identical for every system.** Generated unit tests: the existing grader's rule, the first fenced code block (python or unlabelled), else the text from the first `def`/`class`/`import` line. LiveCodeBench: the official harness's rule, the last fenced code block; none means fail.
- **LiveCodeBench runner** (`lcb_runner.py`, sha256 `cfdad2fe…`): every public and hidden test must pass (31–40 hidden tests per problem, 1,555 in all); stdin output compared line by line after stripping; LeetCode-style problems call the starter's method named in the metadata, results compared as JSON, floats within 1e-6; limits 6 s per test and 120 s per problem. Offline checks passed: correct programs pass (stdin and functional), wrong ones fail, a draft snippet before the final program is handled, no code fails, a 7-second solution fails on time.
- **Math:** the existing exact grader; all 35 keys pass and every key + 1 fails; "$720", "720 dollars" and "720.00" all count as 720.
- **IFEval** (`ifeval_grader.py`, sha256 `54afd558…`): Google's official checker as packaged in lm-eval, strict mode, applied exactly as the official evaluation. It is installed in Colab, and before any paid call it must classify four known answers correctly (two that follow their instructions, two that do not).
- **Generated third:** the frozen graders; all 150 keys and sample answers re-validated.

### Real-user third: primary, absolute judging

1. **Rubrics (frozen, used by the human audit):** before any system ran, Gemini 4 Carbon wrote a rubric for each of the 150 real-user prompts from the prompt alone (reasoning effort low, temperature 0): 4–6 weighted yes/no questions saying what an acceptable answer must do. Rubrics are frozen with the prompt files (hashes in section 3). They are the auditors' checklist, so each audit verdict can be explained question by question. They do not grade answers automatically: the rubric judge failed its validation (below). Any computed fact in a rubric (numbers, commands, legal conclusions) is checked before the run, and corrections are logged.
2. **Judge (confirmed by the team 2026-12-11):** Gemini 4 Carbon grades every real-user answer holistically, on a 0–1 score with pass at ≥ 0.7, with the exact no-reference setup that produced the dev labels (frozen in Amendment 3, fix 7) used in all our validations, without seeing which system wrote the answer. An empty or cut-off answer fails by code rule. Why: two cheaper judges were measured against Carbon and both failed the pre-set bars (kappa ≥ 0.6, recall ≥ 70%, precision ≥ 60%): the v1.1 cascade (exam test split at its 0.8 line: kappa 0.59, recall 46%) and the rubric judge (dev validation, 226 answers: kappa 0.36, recall 38%, precision 48%; causes: correct "no" answers outweighed by the scoring, deep errors not caught by narrow questions, one rubric with wrong computed facts, borderline labels, and answers cut at 12,000 characters by our setup). Carbon has never been checked against human labels; the human audit is that check.
3. **Pass line:** score ≥ 0.7, the team's existing line.
4. **Blind:** the judge never knows which system wrote an answer.

**Rubric fact-check (2026-12-11, before any run).** 47 of the 150 rubrics contain something not in their prompt; most are illustrative examples ("e.g. `requests` or `urllib`"). Every checkable fact was verified: the probabilities in wc-060 (23/45 and 6/23), the subnetting in wc-074 (/22, 64 subnets, host ranges), the counts in wc-017 (30), wc-041 (11), wc-051 (11 rows), ah-004 (16 issues) and ah-032 (20 words), the 24 transcribed values in wc-075, the code claims in wc-013 (integer division) and ah-040 (the second definition causes a TypeError), and the technical facts in wc-058, wc-070, wc-078, ah-010, ah-035 and ah-049. **No error was found; no rubric was changed; the rubric file's hash is unchanged.** One note for auditors: Nginx forwards the Authorization header by default, so on wc-084 an answer that finds another real cause (a redirect to another host, for example) is also correct.

### Rubric judge and its validation (fixed 2026-12-11, before any result)

**Historical record, superseded.** A rubric judge was tested as the real-user grader before the final run, on dev data only. It failed every bar (kappa 0.36, recall 38%, precision 48%), so it is not used; the setup and result are kept here as measured:

- **Procedure:** an empty or cut-off answer fails (code rule). Haiku 5.5 (medium effort) answers every rubric question yes or no; all yes passes, a score below 0.5 fails; any other score goes to Gemini 4 Carbon (low effort), which answers the same questions and whose score decides (pass ≥ 0.7). A "no" on the rubric's language question fails. Judge prompt sha256 `95b17713…`.
- **Validation sample:** 100 dev prompts (all 28 with a Carbon fail, plus 72 drawn with seed 20261211) and their 269 existing answers, 65 of them Carbon fails. Rubrics are written the same way as for the final set.
- **Acceptance bars,** against Carbon's holistic labels at the 0.7 line, on answers not decided by code rules: kappa ≥ 0.6, recall ≥ 70%, precision ≥ 60%. If the judge fails a bar, the result is recorded as is and the judge setup is revisited before the final run; the measured numbers are reported either way.
- **Caveat:** the reference is Carbon's holistic judgement, not human labels; the human audit remains the check against people.

### Real-user third: secondary, pairwise judging

- The judge sees the prompt and both answers, labelled A and B at random, and returns A much better, A better, tie, B better or B much better.
- Each pair is judged twice with the order swapped. If the two verdicts disagree, the pair is a tie.
- The judge is told to ignore length and formatting and judge correctness and usefulness, because pairwise judges tend to prefer longer answers.
- Reported whatever it shows, as win / tie / loss rates with 95% CIs. It does not enter the claim ladder.

### Human audit (blind)

- All disagreement cases: every real-user prompt where one system passed and the other failed is checked by two auditors independently, each seeing the prompt, its rubric and the two answers without knowing which system wrote which (Amendment 3, fix 6).
- **A random sample of agreements:** 30 judged prompts, drawn with the fixed seed, checked the same way, to measure how often the judge passes a bad answer on this set.
- The claim ladder uses the judge's grades, which are fixed before any run. The audited grades are a reported sensitivity check; if they would change the ladder's outcome, the report says so prominently.

## 6. Statistics and decision rules

The primary result is one pooled, raw (unweighted) net win rate over all prompts, with a paired bootstrap confidence interval. Every other number is secondary.

### Primary analysis

1. **Per prompt:** outcome = win (we pass, Auto fails), loss (Auto passes, we fail) or tie (same result), using run 1 and the absolute grade for every prompt.
2. **Net win rate** = (wins − losses) ÷ prompts, pooled over all three thirds.
3. **95% CI:** paired bootstrap, 10,000 resamples of prompts, stratified by third, seed `20261210`. McNemar's test on the disagreement cases is reported alongside.
4. **Cost ratio:** our total cost ÷ Auto's total cost, with a 95% CI from the same bootstrap.
5. **Decision:** apply the claim ladder in section 1, in order, once.

**Raw, not weighted.** On dev338 the same answers gave 334/338 (ours) vs 335/338 (Auto) raw, but 99.3% vs 98.4% when the everyday and hard halves were weighted 50/50. Weighting is not used for the claim.

### Expected precision

If both systems were truly equal, the chance of passing step 1 (margin −2.2 points) depends on how often they disagree (estimates from a normal approximation, not measurements; dev338 measured a 2.1% disagreement rate):

| Disagreement rate | 95% CI half-width (450 prompts) | Chance a true tie passes step 1 |
| --- | --- | --- |
| 3% | ±1.6 points | \~77% |
| 8% | ±2.6 points | \~38% |
| 12% | ±3.2 points | \~27% |

### Secondary analyses (reported, never part of the claim)

- Net win rate and pass rates per third, and per category.
- **Auto's clear wins are flagged:** if any single third shows Auto ahead with a CI that excludes zero, the report says so prominently, even when the pooled claim passes.
- Run 2 results beside run 1 on the 300 code-graded prompts.
- Pairwise win / tie / loss on the real-user third (section 5).
- Judge-audit results (section 5).
- Auto's model mix and our escalation rates.

Pre-registered secondary results added by Amendment 3, each reported with a 95% CI and the same prominence as the headline:

- Our router against always Luna low and against always Terra low (net win rate and cost ratio, 300 code-graded prompts).
- The claim ladder applied to the 150 public-benchmark prompts alone (external prompts and graders).
- The mean Carbon score difference on the real-user third (0–1 scale).
- The audit-corrected net win rate (the auditors' verdict replaces the judge's on every audited prompt).

## 7. Reporting and transparency

Everything needed to recompute every reported number is published with the result.

- **This protocol,** with its git commit timestamp from before the final run, and a dated log of any later change.
- **Freeze record:** the router's commit hash, config and thresholds; the prompt file's hash; the dataset revisions and seed.
- **Raw logs:** every request and full response for both systems and both runs, with costs, plus every judge call.
- **Selection manifest:** counts after each filter, every replacement and every overlap removal, with reasons.
- **Exclusions:** every prompt removed after the run, with the blind reviewer's reason.
- **What we tried before the final run:** a list of every method explored on dev338, test80 and w1c, including those dropped (H6, H9, judge variants, the 0.8 pass line), so the final system is not mistaken for the only thing tried.
- **Negative results stay in:** if Auto wins on a third, on the pairwise comparison or on a category, it is shown in the same report with the same prominence as our wins.

## 8. Known limitations

These are stated openly in the report; none of them is hidden or corrected after the fact.

| Limitation | Effect | Mitigation |
| --- | --- | --- |
| Grader noise on the real-user third (Carbon never checked against human labels) | Random errors make the two systems look more alike, which favours a "not worse" claim | Margin −2.2; mean-score comparison; audit-corrected result; blind two-auditor audit of all disagreements plus a random sample |
| Cheaper judges failed validation, so Carbon grades the real-user third; Carbon's labels were also used while developing our router | Our router may suit Carbon's taste more than Auto does | Robustness check on the public-benchmark third, whose graders we did not build; human audit |
| Pairwise judges prefer longer answers | Penalises short, correct answers from cheaper models | Both orders judged; judge told to ignore length; reported as secondary only |
| Public benchmarks may be in the models' training data | Inflates both systems' pass rates equally | Affects both systems the same way; LiveCodeBench release dates recorded |
| Generated third written by one unrecorded model (Cursor Auto mode, believed Grok) | Prompts may suit that model's family | Stated; per-third results reported |
| Public third is English only | Chinese is represented only in the other two thirds | Stated; per-language results reported |
| Our system was designed with knowledge of the pool and graders; Auto was not | Partly the product being tested, partly a bias in our favour: the router may fit our graders and prompt style | Single-model baselines; public-third robustness check; router frozen; team read prompt texts (screening) but no answers |
| Model prices and Auto's routing change over time | The cost ratio is valid for the run date | Run dates and per-call costs logged |

One limitation arose during selection: the overlap rule removed LiveCodeBench problems with similar statement boilerplate, so the 40 selected problems lean slightly towards LeetCode (22 of 40). The rule was kept unchanged; per-source results are reported.

The generated third shares the writing style, and for some prompts the task type, of our dev sets (dev338, w1c, test80), because the same kind of generator wrote both (Amendment 1). Copies and reused function names were replaced; per-third results show whether this third behaves differently from the other two.

Carbon is not perfectly consistent with itself: in the team's earlier work it gave a different pass/fail verdict on about 16% of repeated judgements (10 of 62, largely after a change in its instructions). Its real-user grades therefore carry noise of their own; the grading prompt is frozen for the whole run so that both systems are graded under identical instructions, and the mean-score comparison and the human audit are reported beside the pass/fail result.

## 9. Open items to decide in review

Each must be settled and written into this document before the final run.

- [ ] **Margin and bar: decided 2026-12-11.** −2.2 points (half the dev338 gap between always-Luna and Auto) and cost ≤ 50% of Auto's.
- [ ] **Math source (35 prompts):** decided 2026-12-10 (section 3, sampling details).
- [ ] **LiveCodeBench details:** selection decided 2026-12-10 (section 3); the test runner is built with the grading code.
- [ ] **Rubric author: decided 2026-12-11.** Gemini 4 Carbon, reasoning effort low (default effort cost $0.028 per rubric, measured; low cost $0.0072, with the same coverage on a 3-prompt comparison). Author prompt frozen in the rubric notebook; hash in its manifest.
- [ ] **WildChat classifier prompt:** decided 2026-12-10: the team's existing prompt, recorded in the selection script and manifest.
- [ ] **Near-duplicate threshold:** decided 2026-12-10: 0.90 (section 3).
- [ ] **Pairwise judge:** proposed Haiku 5.5, both orders, told to ignore length; secondary only and reported as unvalidated. The exact prompt is still to be written.
- [ ] **Human auditors (open):** procedure decided (two independent blind auditors, agreement reported, Amendment 3); names still to be recorded, with at least one from outside the team if possible.
- [ ] **Generator model: recorded 2026-12-11.** Cursor Auto mode; the team believes a Grok model; not verifiable (section 3).
- [ ] **Cost estimate: done 2026-12-11** (section 4, Budget): about $8–12 against about $13.6 left.

Status on 2026-12-11, after the final preparation: H7 escalation target decided (Terra, section 2); rubric fact-check done (section 5); grading code written and tested offline (section 5); pairwise prompt written (`pairwise_prompt.txt`, sha256 `d4378d13…`). Carbon's grading setup was found in the team's `pilot` repository and frozen (Amendment 3, fix 7). **Still open:** (1) the auditors' names, recorded before the audit begins; (2) the git commit of this document, made **before** the final run starts, since its timestamp is what shows the rules came before the results.
