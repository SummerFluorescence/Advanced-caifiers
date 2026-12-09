# Report: use of Generative AI in Phase II (AI-aided pair)

**Team:** Advanced caifiers · **AI-aided pair in Phase II:** Pair B (TODO names) · **Status:** 29.11.2026, draft

**Scope.** This report covers every Generative AI interaction in Phase II so far: four Claude Code sessions between 13.11 and 25.11.2026, logged as G-02, B-01, G-03 and G-04 in `ai-interactions/ai_use_log_phase2.csv`. Pair B's own work with the AI after receiving its packet (B-02 onwards) has not been logged yet. Its place in this report is marked **TODO (Pair B)**.

> **Caveat on authorship.** This draft was written by Claude Code from the session transcripts, the logs and the files it produced (log entry G-05). An AI reporting on its own use is a conflict of interest. Every failure listed here was found during the sessions and is backed by a file or a log row (see §8), but there may be failures the AI did not notice. Pair B must check this report, add its own experience and rewrite the conclusions in its own words.

---

## 1. Overview

| | |
| --- | --- |
| Tool | Claude Code (model Claude Opus 5.5), running locally on Windows with an RTX 4050 GPU. The AI could read files, write files and execute notebooks |
| Sessions | 13.11 (about 1.5 to 2 h): Phase II setup and the 02B analysis. 25.11 (about 45 min, plus a 23-min test run): packets for both pairs |
| Prompts by people | 4 (§3) |
| Output | Direction draft, shared module and setup notebook, 02A skeleton, **02B analysis (executed)**, interactive explorer, 13 figures, 9 draft findings, reflection template, presentation outline, two pair packets |
| Errors made by the AI and caught | 8 (§6); one of them would have invalidated a result without a check |
| Human decisions on AI output so far | 3 explicit (§5.1); the 9 draft findings are still to be decided by Pair B (§5.3) |

---

## 2. Richer interaction and broader analysis

The assignment expects the AI-aided pair to use the speed-up for **richer interaction or broader analysis**. Both happened, and both mostly in the first session.

### 2.1 Breadth

The assignment requires at least two techniques. 02B uses nine, all on the same test images and group definitions:

| Technique | Question | Output |
| --- | --- | --- |
| Logit decomposition | Q1: are missed melanomas "nevi without melanoma signal"? | `q1a_logits.png` |
| Layer-wise linear probes (train → test) | Q1: is information lost in late layers? | `q1b_probes_per_layer.png` |
| kNN in the training set (K = 10, 2048-d) | Q1: which training images do misses resemble? Age effect | `q1c_knn.png`, `q1c_neighbours_missed.png` |
| Grad-CAM (all 1,502 test images) | Q2: attribution inside the lesion / in the corners | `q2_gradcam_groups.png` |
| Integrated Gradients (239 images, 128 steps) | Q2: second attribution method, per-image agreement with Grad-CAM | `q2_gradcam_vs_ig.png`, overlays |
| Synthetic interventions with a control edit, on 12 checkpoints | Q3: is the vignette causal? | `q3_synthetic_vignette.png`, `q3_edit_examples.png` |
| Concept activation vector with a 200-split null | Q3: is "vignette" encoded and read by the head? | `q3_cav.png` |
| Checkpoint comparison (12 epochs) | Q4: when do misses appear? | `q4_training_dynamics.png` |
| Feature and Grad-CAM distances between photos of one lesion | Q5: inconsistent lesions | `q5_consistency.png` |

All five questions of the group direction, including the two optional ones, were covered in a single session. For comparison, the human-only notebook 02A starts with no analysis code at all.

### 2.2 Richer interaction

`explorer/phase2_explorer.html` is a single self-contained file (11.6 MB) that works offline. It is built from `notebooks/explorer_template.html` by 02B §7.

- **Four linked maps:** UMAPs of layer2, layer3 and layer4 at the best epoch, plus layer4 at epoch 1 to compare training stages.
- **Colouring:** by analysis group, true class, vignette, the kNN melanoma share, or the Grad-CAM lesion lift.
- **Click on a test image:** opens the image, Grad-CAM for the predicted class and for melanoma, the 4 nearest training images, and P(mel) across the 12 checkpoints as a sparkline.

The explorer combines four of the techniques above (kNN, Grad-CAM, the representation and training dynamics) for a single image. It is therefore the tool for the open follow-up "missed melanomas with melanoma vs nevus neighbours".

### 2.3 The cost of breadth

The breadth came at a price, and the reflection should address it:

- **Nothing was checked by a person when it was produced.** Nine findings were generated in about 2 hours. Pair B's verification (§5.3) is the actual analytic work, and it is still open.
- **Many design decisions were made implicitly** (§3.2). With a human-only pair, each would have been a conscious decision.
- **More numbers means more room for errors.** Three of the eight caught errors (§6) sit in parts that look entirely plausible.

---

## 3. Important prompts

### 3.1 Prompts by people (verbatim)

| Log | Date | Prompt | Context the AI was given |
| --- | --- | --- | --- |
| G-02 / B-01 | 13.11. | "in folder 1 is the first part of the assignment, the second one is this: *[full Phase II assignment text]* can you create all necessary in an folder named "2"" | Folder `1/` with the Phase I notebooks, the direction document, the slides, the AI log and the repository. The AI chose on its own what to read |
| G-03 | 25.11. | "can you create me packet for the group which now work without AI with a description file what to do" | Folder `_2/` from the first session |
| G-04 (part 1) | 25.11. | "run the script to create the clean data folder, but they dont need the checkpoint, because we shared them on google drive" | Packet A |
| G-04 (part 2) | 25.11. | "now create the same packet for Pair B and can you run the script for group A" | Both packets |

**Observation.** The prompts were very short and goal-oriented ("create all necessary"). They specified no techniques, thresholds or checks, so almost the entire analytic design came from the AI. That is the main reason for §3.2.

### 3.2 Decisions the AI made without being asked

These decisions shaped the analysis, but no person made them. Pair B should check each one.

| Decision | Chosen value | Alternative / risk |
| --- | --- | --- |
| Phase II main question and Q1 to Q5 | Derived from the Phase I findings; ink, hair, colour cast and lesion size dropped | The group might have weighted things differently |
| Analysis groups | `mel_detected`, `mel_missed_nv`, `mel_missed_other`, `nv_correct`, `nv_as_mel`, `other` | Other splits, e.g. by confidence |
| Vignette definition | `dark_corner > 0.05`, taken from Phase I (83 test images) | Small n; the threshold was itself an AI correction in Phase I (A-04) |
| kNN | K = 10, cosine, 2048-d avgpool | K and the layer change the neighbour shares |
| Grad-CAM layer | layer4 | Coarse 7×7 resolution |
| IG baseline | black image, 128 steps | A black baseline under-attributes dark lesion parts (self-flagged) |
| IG subset | 239 stratified images | Not all 1,502 |
| Control edit for vignette removal | Skin-colour fill of the corners on images *without* a vignette | Other controls are possible |
| Probes | Linear, on pooled features | A non-linear probe could find more (self-flagged) |
| Intervals | Bootstrap over lesions | (good choice; in line with the group direction) |
| Cache files | All in the shared `phase2/` folder | **Leakage risk for Pair A**, see failure F6 |

---

## 4. How AI suggestions affected the analytic decisions that followed

Each step below fixed the frame for the next one:

1. **Direction (G-02) → both pairs.** The AI's direction draft set the questions Q1 to Q5 and the analysis groups for *both* pairs. The human-only condition in Phase II is therefore not entirely AI-free: its questions come from an AI draft. The direction document states this openly, and the reflection must mention it.
2. **Shared module without explanation techniques.** The AI decided on its own to put only loading code into `vis4ai_common.py`, so that Pair A writes no AI-generated analysis code. That decision protects the comparison and was later carried into the packets (G-03).
3. **Vignette conclusion (B-01 → slides).** The Phase I association ("vignette goes with P(malignant)") was reframed by the synthetic intervention and the CAV as "no causal shortcut, but case mix". The draft presentation outline (`presentation/final_presentation_outline.md`, slide 10) builds on exactly these figures. If Pair B does not confirm finding 6, that slide has to change.
4. **Probe interpretation.** The AI drew the obvious conclusion from the figure ("information is lost late"), then recognised from the train AUROC of 1.00 that the layer4 probe is over-fitted, and only reported the comparable measure (AUROC, flat). That correction changed finding 2 from "lost late" to "hard at every depth".
5. **IG correction → confidence of finding 5.** After the completeness failure (F2), IG was rerun with 128 steps and checked on every image. The per-image agreement with Grad-CAM is only moderate (Spearman 0.40), so finding 5 was downgraded to "medium-high only for *on the lesion*; low for finer group differences".
6. **Training dynamics → recommendation.** Finding 8 (mel recall swings between 0.44 and 0.61 across epochs while separability stays flat) leads to the recommendation "tune the threshold, don't train longer". That is an AI interpretation that Pair B should explicitly confirm or reject.
7. **Packets (G-03/G-04).** The decision to give each pair only its own packet, and the script that builds a data folder without `_02B` files, followed from the leakage risk (F6).

---

## 5. Accepted, modified, refined or rejected, and why

### 5.1 Decisions by people

| Log | AI suggestion | Decision | Why |
| --- | --- | --- | --- |
| G-03 | Packet for Pair A with **all 12 checkpoints** in the data folder (about 1.3 GB), or optionally only `best.pt` | **Modified:** no checkpoints | The group had already shared the checkpoints on Google Drive. The AI added `--epochs none` to the script and the instructions now point to Drive |
| G-03/G-04 | Clean data folder for Pair A | **Accepted**, and the script was run | |
| G-04 | Same packet structure for Pair B | **Accepted** (requested by the user) | |
| G-02 | Phase II direction (Q1 to Q5, dropped topics) | TODO (group, wrap-up) | |
| B-01 | 9 draft findings | TODO (Pair B), see §5.3 | |

### 5.2 Changes during the sessions (AI self-correction after a failed check)

| Suggestion as first produced | Became | Triggered by |
| --- | --- | --- |
| Sanity check of the cached logits against `label` | Compared with `pred`; agreement 1.000 | Assertion failed at 0.823 (F1) |
| IG with 32 steps, completeness checked on 1 image | 128 steps, checked on all 239 images | Wrong sign on the checked image (F2) |
| "Information lost late" (probe medians) | "Hard at every depth" (AUROC) | Train AUROC 1.00 at layer4 (F3) |
| Explorer with tiny thumbnails | Fixed CSS | Rendered in headless Chrome (F4) |
| Process log in 02A that overwrites itself | `log_step()` that appends | Found while building the packet (F5) |
| Data script with a broken `--epochs` option | `argparse` | Test run (F7) |
| Instructions: "02B runs in about 5 minutes with caches" | "about 25 minutes" | Measured test run: 23 min (F8) |

### 5.3 Draft findings: Pair B's decisions

**TODO (Pair B):** for each row, enter the decision, the reason and your own check, and log it as a B-row.

| # | Draft finding (short) | AI confidence | Pair B decision | Own check | Log |
| --- | --- | --- | --- | --- | --- |
| 1 | Missed melanomas have melanoma evidence, but more nevus evidence (logits) | High | TODO | TODO | B-? |
| 2 | Hard at every depth, not lost late (probes) | Medium | TODO | TODO | |
| 3 | Missed melanomas sit among training nevi (kNN) | High | TODO | TODO | |
| 4 | Young melanomas resemble young patients' images (n = 17) | Medium | TODO | TODO | |
| 5 | Attribution on the lesion; Grad-CAM and IG agree only moderately | Medium-high / low | TODO | TODO | |
| 6 | Vignette is not a causal shortcut (synthetic + control) | Medium-high | TODO | TODO | |
| 7 | Vignette is encoded but barely read as melanoma; case mix | Medium | TODO | TODO | |
| 8 | Melanoma decision unstable across epochs; tune the threshold | High | TODO | TODO | |
| 9 | Inconsistent lesions are far apart in the model as well | Medium-high | TODO | TODO | |

---

## 6. Observed failure patterns

Phase I (from `ai_reflection_midpoint.md`) had four: a silent fallback (A-03), a heuristic that measures something else (A-04), an unchecked default threshold (A-04), and pooled statistics that hide opposite effects (A-04). Phase II adds:

| # | Failure | Example | How it was caught | Pattern |
| --- | --- | --- | --- | --- |
| F1 | **Wrong column in a check** | Cached logits compared with `label` instead of `pred` | Assertion against a known number failed at 0.823, which equals the accuracy | Code that runs but compares the wrong thing |
| F2 | **Method violates its own axiom, while the figures look plausible** | IG with 32 steps: attribution sum +1.03 vs logit difference −1.95 | Quantitative completeness check; the first version checked only 1 image | Plausibility is not correctness; a check on n = 1 is not a check |
| F3 | **Tempting but wrong interpretation** | Probe medians suggest "lost late"; the layer4 probe is over-fitted | Train AUROC 1.00 | The figure invites the wrong conclusion |
| F4 | **Error visible only in the output, not in the code** | Explorer thumbnails tiny (default `<figure>` margins) | Rendering the page | Generated code needs to be looked at, not just run |
| F5 | **Latent bug in generated scaffolding** | The 02A log cell recreated an empty CSV on every run, so a re-run would have wiped the log | Found 12 days later while building the packet | Errors in "infrastructure" go unnoticed until they cost data |
| F6 | **Leakage across the experiment's conditions** | The AI stored Pair B's caches (`*_02B*`) in the *shared* data folder that Pair A also uses | Found while building the packet; the clean data script asserts that no `_02B` file is copied | The AI optimises for "it runs", not for the study design |
| F7 | **Broken CLI** | `--epochs best` was parsed as a third positional argument | Test run | Untested helper scripts |
| F8 | **Overconfident, unmeasured claim in documentation** | "about 5 minutes with caches", measured: 23 min | Test run of the whole packet | Statements in instructions sound measured but are guessed |

Also: the cached IG maps are stored in float16. In the re-run, 2 of 320 numbers differed in the third decimal (median completeness error 0.169 vs 0.171). This is harmless, but it shows that "reproducible" has to be defined.

Cross-cutting observations:

- **Breadth over depth.** The AI produced nine findings at once. Verification lags behind generation (§2.3).
- **Self-reporting.** Several of these failures were found and fixed by the AI itself. That is useful, but the report on them comes from the same source (see the caveat at the top).
- **Errors the AI cannot see without a check.** F1, F2, F4 and F8 were invisible until an explicit check (assertion, completeness, rendering, measurement) ran.

**TODO (Pair B):** add failures from your own work with the AI (F9 onwards), e.g. invented API arguments, over-interpreted maps, or answers that change between prompts.

---

## 7. Emerging best practices

Derived from the failures above; the failure each one prevents is in brackets.

1. **Assert against a known number.** Every cache or re-implementation must reproduce a trusted number, e.g. the Phase I predictions (F1).
2. **Check the method's own axioms on all images, not one.** For IG: completeness on every image, reported as median, p90 and sign agreement (F2).
3. **Two attribution methods plus their per-image agreement** before reading group differences from either one (F2, finding 5).
4. **Check over-fitting before comparing layers or models.** Report train vs test (F3).
5. **Look at the output.** Render HTML, open figures, look at galleries; "it runs" is not enough (F4).
6. **Test scaffolding like analysis code.** Run log cells twice; call scripts with every option (F5, F7).
7. **Have the AI respect the study design.** Tell it explicitly which files a pair may see; build a separate data package per condition, with an assertion (F6).
8. **No unmeasured numbers in documentation.** Times, sizes and counts only after a measurement (F8).
9. **A control for every intervention.** The same pixel change without the concept (finding 6).
10. **Lesion-level intervals.** Photos of one lesion are not independent.
11. **Write down implicit decisions.** After every larger generation, ask the AI: "Which parameters and thresholds did you choose without me specifying them?" (§3.2).
12. **Generate less, verify more.** Better one finding at a time with a check than nine at once (§2.3).

**TODO (Pair B):** practices from your own verification work.

---

## 8. Evidence

| What | File |
| --- | --- |
| AI-use log | `ai-interactions/ai_use_log_phase2.csv` (G-02, B-01, G-03, G-04, G-05) |
| Session note 13.11. | `ai-interactions/2026-11-13_claude-code_phase2_setup.md` |
| Analysis, figures, numbers | `notebooks/02B_phase2_ai_aided.ipynb`, `results/figures_02B/`, `results/phase2_02B_results.json` |
| Explorer | `explorer/phase2_explorer.html`, `notebooks/explorer_template.html` |
| Packets and leakage check | `Pair_A_human_only_packet/`, `Pair_B_ai_aided_packet/`, `tools/make_clean_data_folder.py` |
| Process log (for speed vs verification cost) | `results/process_log_phase2_ai.csv` (empty so far, **TODO Pair B**) |
| Phase I comparison | `../1/github_repo/ai_reflection_midpoint.md` |

## 9. Still open (Pair B)

- [ ] Log your own interactions from B-02 onwards (prompt, suggestion, decision, why, effect, failure)
- [ ] Fill in the §5.3 table for all 9 findings
- [ ] Add your failures and practices to §6 and §7
- [ ] Fill in the process log, including verification time
- [ ] Rewrite this report in your own words and remove the AI-draft caveat only after you have checked it
- [ ] Carry the summary into `ai_reflection_final.md` §1, §3 and §4
