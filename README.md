**English** | [ภาษาไทย](README_TH.md)

# LLM Inference Foundation Demo

A beginner-friendly Google Colab project exploring how a chat model tokenizes text, formats conversations, and generates responses. The project uses controlled experiments and reports observed outputs without treating fluent responses as proof of factual accuracy.

## What This Project Demonstrates

- Loading `Qwen/Qwen2.5-0.5B-Instruct` and its tokenizer in Google Colab
- Inspecting token IDs and token counts for Thai and English text
- Formatting `system` and `user` messages with a chat template
- Comparing `temperature`, `top_p`, and `max_new_tokens` while changing one main variable at a time
- Designing an independent experiment comparing an ambiguous prompt with an LLM-specific prompt
- Separating topic relevance from factual correctness
- Explaining the difference between inference and training

## Recorded Environment

| Item | Value |
|---|---|
| Platform | Google Colab |
| GPU | Tesla T4 |
| Model | `Qwen/Qwen2.5-0.5B-Instruct` |
| PyTorch | `2.11.0+cu128` |
| Transformers | `5.15.0` |
| Seed | `42` |

These versions were recorded from the original notebook run. They are evidence of the experiment environment, not strict requirements for reproducing the project.

## Controlled Generation Experiments

Experiments A–E used the same prompt and seed. Each experiment changed one main generation parameter relative to the baseline.

| Experiment | Temperature | Top-p | Max new tokens | Observation from this run |
|---|---:|---:|---:|---|
| A — Baseline | 0.7 | 0.9 | 120 | Produced a broad explanation and stopped mid-sentence |
| B — Low temperature | 0.2 | 0.9 | 120 | Was more readable than C but interpreted “token” as a blockchain term |
| C — High temperature | 1.2 | 0.9 | 120 | Also selected the blockchain meaning and produced more confused wording and errors |
| D — Low top-p | 0.7 | 0.4 | 120 | Changed to a list format, but one run cannot establish a general causal pattern |
| E — Short output | 0.7 | 0.9 | 40 | Matched the beginning of A and was truncated earlier |

The full outputs and analysis are available in [experiment_summary.md](experiment_summary.md) and [sample_outputs.json](sample_outputs.json).

## Independent Experiment: Prompt Context

**Question:** Does adding “in the context of LLMs and tokenizers” make an explanation of `token` more relevant to the intended topic?

The result supported the hypothesis only partially. The contextual prompt produced an answer that mentioned NLP, language model training, and prediction, making it more relevant to LLMs than the ambiguous prompt. However, both answers were incomplete and factually unreliable.

Key conclusion:

> Adding context improved topic relevance in this run, but it did not guarantee factual accuracy.

## How to Review or Reproduce

1. Open [week_01_llm_basics.ipynb](week_01_llm_basics.ipynb) in Google Colab.
2. Select a GPU runtime if you want to rerun model inference.
3. Run the notebook cells from top to bottom.
4. Compare the new outputs with the recorded samples while accounting for differences in package versions, hardware, and sampling behavior.

## Limitations

- Only one 0.5B model was evaluated.
- Each generation configuration was run once.
- The word `token` in experiments A–E was ambiguous and acted as a confounding variable.
- Several outputs were truncated before completion.
- Topic relevance was not evidence of factual correctness.
- No evaluation dataset or human-scoring rubric was used.

## Skills Demonstrated

`Google Colab` · `Python` · `Hugging Face Transformers` · `Tokenization` · `Chat Templates` · `LLM Inference` · `Controlled Experiments` · `Evidence-Based Analysis`

## Project Status

This is the Week 1 foundation project in an eight-week applied LLM fine-tuning learning program. Later projects will cover dataset preparation, training diagnostics, LoRA/QLoRA, and model evaluation.
