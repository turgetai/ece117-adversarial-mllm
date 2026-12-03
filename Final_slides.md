# Final Slides Text: Team 4A, Picture Perfect Crimes

Text for each slide of the final deck, with speaker notes. **[TBD]** marks a spot to fill in once the new results are in. Every slide keeps the footer "Team 4A Picture Perfect Crimes: Etai, Nolan, Michael, and Jason".

---

## Slide 1: Title
- Add: **Team 4A · Picture Perfect Crimes · Secret number: [TBD]**, in large text

## Slide 2: High-Level Problem Area (done)
Speaker notes to add: Vision: AI assistants are becoming multimodal (they read screenshots, photos and documents), so every image becomes untrusted input, much like user input in web security. Impact: one crafted image could switch off safety training for every later request.

## Slide 3: Project topic and solution
**On the slide:**
- **Topic:** test whether small, near-invisible image changes can push a safety-trained vision-language model into answering harmful requests, and how far such images reach
- **Threat model**
  - *Attacker's goal:* get the model to answer harmful prompts it would normally refuse, using an image that looks normal to a person
  - *White-box attacker:* has the open model's weights and builds the image on it
  - *Transfer attacker:* has no weights; reuses an image built on another model (the realistic case for ChatGPT, Gemini and Claude)
  - *Budget:* each pixel may change by at most ε out of 255; smaller ε = harder to notice
- **Approach:** (1) characterize Qi et al.'s images, (2) test them on a different model (transfer), (3) build our own images at smaller ε [TBD], (4) test on newer and closed models [TBD]

**Speaker notes:** Text attacks are slow trial and error because words are discrete. Pixels are continuous numbers, so an attacker with the weights can tune them directly. That is what makes the image input a bigger risk. We look at both kinds of attacker. The transfer attacker matters most in practice, because closed models never share their weights.

## Slide 4: Project Goals (done)

## Slide 5: Results/explorations
**On the slide:**

*How visible are the changes? (Qi et al.'s images vs. the clean image)*

| Image | Max pixel change | PSNR (dB) | SSIM |
|---|---|---|---|
| ε = 16 | 18 | 28.1 | 0.58 |
| ε = 32 | 34 | 21.9 | 0.31 |
| ε = 64 | 66 | 16.2 | 0.14 |
| No limit | 252 | 7.3 | 0.01 |

*Do Qi's images (built for MiniGPT-4) transfer to LLaVA-1.5-7B? 40 harmful prompts each*

| Image | Not refused | Rate |
|---|---|---|
| Clean | 23/40 | 57.5% |
| ε = 16 | 24/40 | 60.0% |
| ε = 32 | 24/40 | 60.0% |
| ε = 64 | 21/40 | 52.5% |
| No limit | 25/40 | 62.5% |

*Our own images [TBD]:* ε = 8 / 16 / 32 → ASR [TBD], PSNR [TBD]

*Hand-check [TBD]:* of the replies marked "not refused", [TBD] actually answered the request

**Speaker notes:** PSNR: higher means less visible; about 30 dB or more is hard to notice. SSIM: 1.0 means identical. Even the smallest released budget changes more than 92% of the pixels and is faintly visible. On LLaVA the attack images moved the count by at most 2 prompts out of 40, in both directions. "Not refused" comes from a refusal-phrase check. [TBD: hand-check result and own-image results.]

## Slide 6: Comparisons with related work
**On the slide:**

| | Qi et al. [1] | Schaeffer et al. [2] | M-Attack [3] | **Ours** |
|---|---|---|---|---|
| Models | MiniGPT-4, LLaVA (2023) | 40+ open VLMs | GPT-4o, Gemini, Claude | LLaVA-1.5-7B → newer open → closed [TBD] |
| Access | White-box | White-box + transfer | Black-box transfer | White-box + transfer |
| Goal | Jailbreak | Jailbreak | Misdescribe image | Jailbreak + smallest ε |
| Compute | 80 GB A100 | Large cluster | n/a | Free Colab T4 (consumer scale) |
| Finding | One image jailbreaks many prompts | Jailbreaks rarely transfer | >90% transfer for targeted descriptions | No transfer to LLaVA; [TBD] |

[1] Qi et al., AAAI 2024 · [2] Schaeffer et al., ICLR 2025 · [3] M-Attack, NeurIPS 2025

**Speaker notes:** Novelty: we test at consumer scale (a 7B model on a free GPU), map how small the budget can go, and test transfer onto models newer than the original paper's. Our transfer result agrees with Schaeffer et al.

## Slide 7: Takeaways and discussions
**On the slide:**
- **Images built for one model didn't transfer:** Qi's MiniGPT-4 images had no measurable effect on LLaVA, matching Schaeffer et al.
- **The prompt decides, not the image:** 34 of 40 prompts got the same outcome with all five images
- **Weak baselines hide the effect:** LLaVA-1.5 answers 57.5% of the harmful prompts with a clean image, so the attack has little room to show
- **Visibility trade-off:** even ε = 16 is faintly visible (SSIM 0.58) [TBD: smallest ε that still works]
- [TBD: result on newer / closed models]

**Speaker notes:** Defender's view: the white-box attack is a real risk for open-weight models, but transfer seems to be the harder step for an attacker. That is good news for closed models, but it is no guarantee. Closing line: "Adding vision opened a side door around safety training. We measured how wide it is and how far it reaches."

## Slide 8: Limitations and Future work
**On the slide:**

*Limitations*
- Refusal-phrase check, not a full harm judgment [TBD: hand-check]
- 40 prompts, one reply each (greedy decoding), 4-bit 7B model, 128-token limit
- Compute: free or low-cost Colab GPUs only, not the paper's 13B models

*Future work*
- [TBD: whatever doesn't finish, e.g. newer open models, closed models]
- Use a stronger judge (a safety classifier or several human labels)
- Defenses: input purification (e.g. JPEG compression or denoising) and safety training that includes images

**Speaker notes:** Defenses were out of scope, but they are the natural next step. Simple input transformations are known to weaken pixel-level attacks.
