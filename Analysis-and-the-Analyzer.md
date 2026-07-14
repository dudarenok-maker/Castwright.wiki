# Analysis & the Analyzer

This is where Castwright reads your book. Once a manuscript is saved, the analyzer works through it chapter by chapter — finding every character who speaks, and tagging each line with who's saying it — before a single second of audio gets rendered. Get this step right and everything downstream (casting, voices, the performance itself) inherits that accuracy; it's worth understanding what's actually happening on this screen rather than just watching a bar fill.

Under the hood it's a phased pipeline, not one giant pass: chapter boundaries are found first with a measured, observed-rate ETA rather than a guess; each chapter's cast is detected on its own, so one difficult chapter's failure doesn't torch the whole run; and every claimed line of evidence is checked back against your actual source text before it's trusted. The Analysing screen streams all of this live — phase, percentage, ETA, and the cast roster growing in front of you as it's discovered.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/analysis-and-the-analyzer/01-analysing-progress-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/analysis-and-the-analyzer/01-analysing-progress.png">
  <img alt="Analysing" src="images/analysis-and-the-analyzer/01-analysing-progress.png">
</picture>

## Choosing an analyzer

The model picker on the upload screen groups two kinds of analyzer:

- **Local Ollama (on-device)** — free, private, runs on your own GPU/CPU.
  Whatever tags you've pulled with Ollama show up here automatically.
- **Gemini / Gemma (cloud)** — Google's free-tier API. Useful on a
  low-VRAM machine, or when you'd rather not tie up local compute.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/analysis-and-the-analyzer/02-analyzer-choice-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/analysis-and-the-analyzer/02-analyzer-choice.png">
  <img alt="Analyzer choice" src="images/analysis-and-the-analyzer/02-analyzer-choice.png">
</picture>

See [Installing Castwright](Installing-Castwright) for setting up either
path (pulling an Ollama model vs. adding a Gemini API key).

## Two models, reading in parallel

A cloud analyzer also unlocks a **pipelined two-model split** on the Analysing screen itself — one model races ahead detecting characters (Phase 0) while a second, more careful model trails behind verifying attribution (Phase 1), gated by a warm-up lag so the second model always has a roster to work against before it starts. Configure each phase independently, or leave both on "(use server default)" for the ordinary single-model path.

## Model choice affects attribution quality — and it varies by language

Not every analyzer model reads every language equally well. A few things worth knowing before you pick one in Advanced Settings (or `server/.env`):

- **`gemini-3.1-flash` (the non-lite model) doesn't work with the analyzer today** — it fails outright at Phase 0 (cast detection), before attribution even starts. Stick to `gemini-3.1-flash-lite`, a `gemma-*` model, or a local Ollama model.
- **English, Spanish, French, and Russian** all attribute well on the default lite model — roughly 46–55% of sentences land on a named speaker rather than the narrator, which is the expected shape for prose that's mostly narration with dialogue woven through.
- **German currently under-attributes** — only about 12–17% of sentences get a speaker, regardless of which model you point at it (a stronger local model doesn't fix it). This is a known pipeline issue, not a model-choice problem — see [issue #1598](https://github.com/dudarenok-maker/Castwright/issues/1598) for the root cause (a German-specific quote-glyph pairing ambiguity) and its status.
- **Chinese and Japanese** (still in final validation ahead of general release — see [Multi-language Support](Multi-language-Support) and [fs-59 tracking issue #1004](https://github.com/dudarenok-maker/Castwright/issues/1004)) need a bigger local model to attribute well. On the Coalfall test book, a local `qwen3.5:9b` (`ollama pull qwen3.5:9b`) reached ~62% speaker recall / ~72% dialogue coverage at 100% precision; the general-purpose lite default landed around 54% and was unstable — occasionally collapsing almost entirely to the narrator on a chapter. If you're testing a CJK manuscript ahead of general release, switch the local Ollama model to a 9B-class Qwen model rather than the small/lite default.

## For local analysis, prefer a Qwen model

If you run the analyzer locally, a **Qwen model — e.g. `qwen3.5:9b` via Ollama** (Alibaba's own model) — is the recommended choice. It's a strong general-purpose local analyzer, and for **Chinese or Japanese it's essentially required**: the small/lite defaults under-attribute CJK dialogue (see the metrics above) and can wedge the attribution-drift retry gate on a CJK book, where it retries fruitlessly instead of settling. A 9B-class Qwen model avoids both.

**How to set it:**

1. **Pull it once:** `ollama pull qwen3.5:9b` (a larger download and heavier on VRAM than the ~4B default — budget accordingly).
2. **Pick it in the analyzer picker.** Any tag you've pulled with Ollama appears automatically under **Local Ollama (on-device)** in the model picker — select `qwen3.5:9b` there for the run. The same choice is saved as your **Analysis model** default under **Admin → Model Manager**.
3. **Or go fully local via `server/.env`** — set `ANALYZER=local` and `OLLAMA_MODEL=qwen3.5:9b`, then restart. This is the most robust setup for a no-cloud machine.

Whichever route you use, the rule is the same: **a model id containing a colon** (like `qwen3.5:9b`) routes to your local Ollama daemon; **a model id without a colon** (like `gemma-4-31b-it`) is treated as a Gemini/Gemma cloud model. The optional two-model split above (**Phase 0 model — cast detection** and **Phase 1 model — attribution**, in the same Model Manager settings) accepts the same model ids, so you can point both phases at `qwen3.5:9b` for a fully-local CJK run.

Next: [Reviewing Low-Confidence Speaker Tags](Reviewing-Low-Confidence-Speaker-Tags).
