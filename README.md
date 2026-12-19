# Assignment 1B — LLM Adaptation & Production Optimization
**Domain:** Cybersecurity (6 NIST publications) · **Model:** Qwen2.5-1.5B-Instruct · **Hardware:** Google Colab Tesla T4

| File / folder | Contents |
|---|---|
| `assignment1b.ipynb` / `assignment1b.html` | Full notebook with outputs and inferences (Parts A–C) |
| `raw_pdfs/` | Source PDFs: CSF 2.0, SP 800-61r3, SP 800-63B-4, SP 800-30r1, SP 800-207, SP 800-12r1 |
| `domain_corpus/` | Cleaned corpus (6 `.txt` files) |
| `instruction_dataset.jsonl` | 729 instruction–response pairs (452 heuristic + 277 synthetic via Qwen2.5-7B-Instruct) |
| `outputs/` | Corpus stats, train/eval split (583/146), synthetic raw generations |

**Key results**
- **Part A:** header/footer removal was the main cleaning step (6,977 words, 99.7% of all removed text).
- **Part B:** QLoRA Adapter B (r=16, α=32, q/v_proj, 0.14% trainable): eval loss 1.590 → 1.447 in 3.3 min. Answers became shorter and more NIST-styled; strong outdated priors persisted.
- **Part C:** greedy decoding recommended; speculative decoding 0.54–0.57× (draft too costly on a T4); bf16 cheapest at ₹50.44 / 1M tokens vs ₹63.38 (4-bit) and ₹89.49 (4-bit + speculative).