# Resume Screener: a LoRA experiment with honest boundaries

## Problem

A small language model can produce valid JSON while still applying a screening rubric poorly. The project asks whether fine-tuning a compact Qwen model can make structured resume-fit judgments more consistent, and whether that improvement transfers beyond the synthetic data used for training.

## Architecture

The system fine-tunes Qwen2.5-0.5B-Instruct with PEFT LoRA. The adapter targets the q/k/v/o projections with rank 16, alpha 32, and dropout 0.05. Only 0.44% of the base model's parameters are trainable.

The training data contains 800 synthetic examples and the held-out set contains 96 examples. A CLI accepts a resume and target role, applies an input guard, and returns a structured JSON verdict with a score, verdict label, matched skills, and missing skills. The repository also contains a notebook, comparison scripts, a model card, an adapter, a GGUF artifact, and a deployment path.

## Evaluation

On the held-out synthetic set, the fine-tuned adapter reaches 88.5% verdict accuracy, compared with 17.7% for the zero-shot base model. Mean absolute score error falls from 32.0 to 5.4 points. The project compares the adapter with prompted baselines and records the full result tables.

The more valuable result is the transfer test. On 36 handwritten resumes written in layouts the generator never produced, accuracy falls to 44.4%. Pairwise ordering remains better than random in the reported check, but the result clearly limits the claim to the evaluated rubric and data conditions.

Robustness checks cover prompt injection, hidden characters, keyword stuffing, output formatting, and sensitivity to names or neutral prefixes. The project also measures how the hosted demo behaves when an injected instruction tries to control the score.

## Failure cases and limits

The labels are synthetic and generated from a rubric. They are not real hiring outcomes. The project has no real-world hiring validation and does not claim to measure fairness; its documentation explicitly distinguishes a sensitivity check from a bias audit. The hosted demo uses a larger Groq model rather than the trained adapter, so the deployment is not a direct demonstration of the fine-tuned artifact.

## Ayush's contribution

Ayush built the data generation and training pipeline, evaluation baselines, robustness suite, input guard, CLI, model packaging, hosted demo, documentation, and responsible-use framing. The strongest contribution is methodological discipline: the project reports where the impressive number holds, where it collapses, and why neither result should be presented as hiring validity.

## Links

- [Repository](https://github.com/ayush-s-tomar/resume-screener-lora)
- [Live demo](https://resume-screener-finetune.onrender.com/)
- [Adapter](https://huggingface.co/Kus-hal/resume-screener-lora)
- [Model card](https://github.com/ayush-s-tomar/resume-screener-lora/blob/main/docs/MODEL_CARD.md)
