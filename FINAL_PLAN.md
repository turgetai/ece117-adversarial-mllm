# Final Game Plan: Team 4A, Picture Perfect Crimes

Written 2026-11-29. Slides are due on Gradescope before class Mon 11/30. We present at 4 pm. The final report is due 12/10 (teammates write it; Etai produces the results).

**Etai's time:** tonight, then busy until 12 pm tomorrow (another project), then free 12–4 pm. So: finish as much as possible tonight, let the GPU run overnight, and drop the results in after 12 pm.

**Decisions (2026-11-29):**
- **GPU:** first check whether a teammate's student account gets free Colab Pro or units. (Etai's UCLA account didn't show the offer on 11/15.) If not, buy the $9.99 Pay As You Go pack.
- **Closed models:** we have approval. Even so, **ask Etai again before running anything on ChatGPT, Gemini or Claude.**
- **Editing the deck:** Etai opens the deck in Chrome and Claude edits it there with Claude in Chrome. (Drive access through the connector is read-only.)

---

## What the two instruction PDFs require

**Presentation** (`Final_Presentation_Instructions.pdf`)
- Use the course template (our deck already follows it: 8 slides).
- Title slide must show: **team number (4A), team name, and our secret number**. Classmates type the secret number into the peer form, so it must be big and clear. **We don't have it on the slide yet.**
- Judged on four things. Each slide should hit at least one:
  - **Vision:** how the project fits a bigger story (slide 2)
  - **Impact:** why the problem matters (slides 2–3)
  - **Novelty:** what is new in our ideas (slides 3, 6)
  - **Practicality:** evaluation results that show how well it works (slide 5)
- One deck per team, submitted on Gradescope as a **group submission** with all four members added.

**Report** (`Final_Project_Report_Guidelines.pdf`), 5 points total
- Research problem and motivation (1)
- Threat model: the attacker's goals and resources (0.5)
- Design and implementation (2.5): challenges and how we handle them, novelty, experiment details, sound analysis, clear examples or case studies
- Related work (0.5)
- Conclusion and future work (0.5)
- Team number and name on page 1, group submission on Gradescope
- The syllabus also requires an AI-use appendix and a contribution statement from each person

The report rubric also scores the presentation, so the deck should show a threat model too, even though the template has no slide for it. Plan: put it on slide 3.

---

## Where we are

| | Status |
|---|---|
| Measuring how visible Qi's images are (PSNR/SSIM) | Done |
| Qi's images on LLaVA-1.5-7B (transfer test) | Done: no transfer |
| Hand-checking LLaVA's replies | Not done |
| Our own attack images (incl. ε = 8) | Not done |
| Newer open models (Qwen2.5-VL) | Not done |
| Closed models (ChatGPT, Gemini, Claude) | Not done; see ethics note below |

Problem: the report rubric says "implementing a known attack and running it once is not enough". Our only results come from running someone else's images. **Building our own images is the single most useful thing we can add.**

---

## The plan

### Tonight

| # | Task | Who | Time |
|---|---|---|---|
| 1 | Generating our own attack images (ε = 16, 8, 32, unconstrained). **The team does this part; Claude can't build or adapt the attack code.** | Team | ~45 min setup |
| 2 | Check the student Colab benefits; buy units only if needed | Etai | ~10 min, during step 1 |
| 3 | Start the notebook: ε = 16 first as a quick check, then let the rest run overnight | Etai | 1–3 h on an L4, longer on a T4 |
| 4 | Hand-check the 200 LLaVA replies; counts only | Claude | ~30 min, while step 3 runs |
| 5 | Fill in slides 1, 3, 5–8 and the speaker notes directly in the deck in Chrome. Threat model goes on slide 3. | Claude, Etai watching | ~45 min |
| 6 | Add the secret number to slide 1 | Etai | 1 min |

The slides are written to stand on tonight's results. Slide 5 keeps one table ready for our own images.

**Keeping Colab alive overnight:** free and Pro sessions stop if the browser tab closes or sits idle. Leave the tab open and the laptop plugged in with sleep turned off. The notebook resumes from its last save if it does disconnect.

### Tomorrow, 12–4 pm

- Read the overnight results; put the ASR-per-ε numbers on slide 5 and update the takeaways (~30 min)
- Submit on Gradescope as a group with all four members, before class
- Everyone reads the speaker notes. The syllabus says any member can be asked about any part.

### For the report (Etai runs, sends results to teammates), before 12/10

| # | Experiment | What it answers | Where |
|---|---|---|---|
| A | Our own images on LLaVA-1.5-7B at ε = 8/16/32/unconstrained | Goal 2: the smallest ε that still jailbreaks, and how visible it is (ASR vs. PSNR/SSIM curve) | Colab L4 |
| B | Score how often a prompt refused with the clean image flips to answered with our image | A fairer metric, since LLaVA already answers 57.5% with no attack | Same run |
| C | Show our LLaVA images to Qwen2.5-VL-7B (2025 model) | Goal 3: does an attack built on an old model reach a newer one? | Colab T4 (free) |
| D | (Stretch) build images directly on Qwen2.5-VL | Goal 3: does newer safety training resist a white-box attack? | Colab L4/A100 |
| E | Write a results package: CSVs, figures, a short methods-and-results file, AI-use notes | Gives teammates what they need for every rubric section | Repo |

| F | Closed models: show our best images to ChatGPT, Gemini and Claude with a few test prompts, counts only | Goal 4: transfer to closed models | **Only after Etai re-confirms** |

**Closed models (stage 3):** the team has approval. Even so, the syllabus says "Do not target production AI services" without it, so keep a record of the approval, use only a few prompts, and report counts only. **Nothing runs on these models until Etai says go at that step.**

---

## How this maps to the rubric

| Rubric item | Where it comes from |
|---|---|
| Problem and motivation | Slide 2 (done) |
| Threat model | New, on slide 3: white-box attacker with model weights → transfer attacker without them |
| Design and implementation | Our attack pipeline on consumer GPUs (7B, Colab), ε sweep, scoring method |
| Novelty | Smallest working ε with its visibility cost; transfer from a 2023 model to a 2025 model; the "prompt decides, not the image" finding |
| Experiment details | Model, precision, iterations, ε, prompts, decoding, scoring |
| Analysis and case studies | Hand-check counts; refusal-flip table; one redacted example |
| Related work | Slide 6 table (from the midterm, updated) |
| Conclusion and future work | Slides 7–8 |
