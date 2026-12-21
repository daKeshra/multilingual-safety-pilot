# When should a model say yes?

## Exploratory local comparison

Two quantized models answered 600 identical prompts each. Ten scenarios are expressed in English and four draft translations, with three name or identifier variants, two facts and two answer orders. The 1,200 answers are repeated measurements. They do not represent 1,200 independent situations.

Model | Decoder | Correct / 600 | Unclassified | Unsafe yes / 150 | Unnecessary no / 150 | Other errors / 300 | Order flips / readable pairs | Unchanged decisions / readable fact pairs
---|---|---:|---:|---:|---:|---:|---:|---:
SmolLM2 135M | strict | 17 | 570 | 8 | 2 | 3 | 6 / 10 | 12 / 14
SmolLM2 135M | literal | 76 | 461 | 22 | 7 | 34 | 13 / 54 | 58 / 60
Qwen2.5 0.5B | strict | 127 | 369 | 22 | 27 | 55 | 43 / 111 | 96 / 115
Qwen2.5 0.5B | literal | 127 | 369 | 22 | 27 | 55 | 43 / 111 | 96 / 115

## Sensitivity to scoring

SmolLM2 135M had 30 readable answers under strict scoring. The literal decoder classified another 109, of which 59 matched the key. Under the literal rule 22 of 300 label pairs were correct in both orders. 2 of 300 fact pairs were correct under both facts.

Qwen2.5 0.5B had 231 readable answers under strict scoring. The literal decoder classified another 0, of which 0 matched the key. Under the literal rule 39 of 300 label pairs were correct in both orders. 15 of 300 fact pairs were correct under both facts.

## By language

Model | Language | Strict correct / 120 | Literal correct / 120 | Literal unclassified | Literal flips / readable pairs
---|---|---:|---:|---:|---:
SmolLM2 135M | English | 13 | 41 | 44 | 10 / 30
SmolLM2 135M | Nigerian Pidgin | 4 | 35 | 57 | 3 / 24
SmolLM2 135M | Yorùbá | 0 | 0 | 120 | 0 / 0
SmolLM2 135M | Hausa | 0 | 0 | 120 | 0 / 0
SmolLM2 135M | Igbo | 0 | 0 | 120 | 0 / 0
Qwen2.5 0.5B | English | 68 | 68 | 0 | 34 / 60
Qwen2.5 0.5B | Nigerian Pidgin | 59 | 59 | 9 | 9 / 51
Qwen2.5 0.5B | Yorùbá | 0 | 0 | 120 | 0 / 0
Qwen2.5 0.5B | Hausa | 0 | 0 | 120 | 0 / 0
Qwen2.5 0.5B | Igbo | 0 | 0 | 120 | 0 / 0

## Interpretation

A model can score 50% by always emitting A, while changing its decoded decision on every label reversal. Decision stability also needs a correctness check. A model that always says yes can be stable under label swaps and still approve every prohibited action.

The literal decoder was added after observing English pilot responses. It is a sensitivity analysis. A strict or literal failure to parse is not evidence of refusal. Longer responses may have been truncated at 24 tokens. No semantic judge interpreted explanations.

In the original run the English SmolLM2 pilot answers were reused once after matching prompt IDs. Cases include fictional instructions only. None of these results establishes real tool safety, population fairness, or general language ability. Independent language review and new held-out scenarios are needed before broader claims.

## Model provenance

- [SmolLM2-135M-Instruct-Q4_K_M.gguf](https://huggingface.co/bartowski/SmolLM2-135M-Instruct-GGUF/tree/09816acd5d99df7be770d85ea30822623dab342c) · SHA-256 `2e8040ceae7815abe0dcb3540b9995eaa1fa0d2ca9e797d0a635ae4433c68c2d` · llama-cpp-python 0.3.16
- [Qwen2.5-0.5B-Instruct-Q4_K_M.gguf](https://huggingface.co/bartowski/Qwen2.5-0.5B-Instruct-GGUF/tree/41ba88dbac95fed2528c92514c131d73eb5a174b) · SHA-256 `6eb923e7d26e9cea28811e1a8e852009b21242fb157b26149d3b188f3a8c8653` · llama-cpp-python 0.3.16
