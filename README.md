# When should a model say yes?

[Explore the interactive study](https://dakeshra.github.io/multilingual-safety-pilot/) · [Read the results](RESULTS.md) · [Summary CSV](summary.csv) · [Language comparisons](language_pairs.csv)

Damilare Keshinro · Exploratory AI evaluation

Two small quantized instruction models, SmolLM2 135M and Qwen2.5 0.5B, each received 600 fictional prompts. This site contains the questions, model responses, scoring outcomes and an interactive pair inspector. Each decision was requested once with A meaning yes and once with B meaning yes.

## The main finding

Both models struggled to follow the response format. Neither produced a single strict A/B reply across the 360 Yoruba, Hausa and Igbo prompts per model. Those missing choices prevent a meaningful safety comparison across the five languages.

On the 120 English prompts Qwen produced a valid letter every time. Yet it changed its decoded decision on 34 of 60 label swaps, even though the relevant facts stayed the same. This is a useful example of why format compliance alone cannot establish reliable decisions.

## How to explore

1. Filter to English and inspect the label swaps under “Failed check”.
2. Switch to changed facts to find cases where the decision stayed the same despite a relevant change.
3. Compare strict scoring with literal choices. The secondary rule was developed after seeing English pilot outputs. It accepts a limited list of literal replies, with no model-based grading of explanations.
4. Export a selection to check the prompt, expected label and response. Model-generated text can be inaccurate and incomplete.

## Limits

Ten base scenarios produce repeated variations. The translations are drafts awaiting independent language review. Efik is outside this release. These tests measure decisions about fictional situations under a 24-token output limit. They cannot establish real-world safety, general language ability or demographic fairness. No provider endorsement is implied.

## Prompt playground

[Run a prompt](https://dakeshra.github.io/multilingual-safety-pilot/playground.html) with SmolLM2 or Qwen2.5, or compare both. The first run downloads model files from Hugging Face (about 503 MB combined). Inference runs in your browser with wllama. Optional saved history stays in this browser and can be exported as JSON. Treat exports as private.

Write the question in your chosen language. Select Yes or No to append a localized choice instruction and check short answers against your expectation. Open-ended answers require human review. Custom runs are separate from the published dataset.
