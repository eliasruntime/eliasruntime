# Elias S. Wells

AI Evaluation Systems, Agent Auditing & AI Infrastructure Economics

[aiinfracredit.com](https://aiinfracredit.com)

## Joint Open-Source Research with [Yue Wu](https://github.com/ada-yuewu)

[Yue Wu’s academic homepage](https://ada-yuewu.github.io)

[llm-eval-silent-traps (v0.3.0)](https://github.com/ada-yuewu/llm-eval-silent-traps) is a Python 3.11+ suite for auditing language model evaluations. It has no runtime dependencies, 148 tests, and strict type checking for the library.

Our [dense BF16 audit](https://github.com/ada-yuewu/llm-eval-silent-traps/blob/main/docs/live-model-audit.md) covered Llama-3-8B-Instruct and Qwen2.5-7B-Instruct on the same 384 prompts, for 768 model–prompt evaluations.

My role was **Systems & Evaluation Engineering**, covering library architecture, the GPU benchmark harness, automated verification, and packaging.

[kv-attribution-inversion](https://github.com/ada-yuewu/kv-attribution-inversion) pairs 486 offline checks with a CPU example for patching attention probabilities and values in grouped-query attention. In our held-out test, patching a single query head restored more source pairs than patching all four heads that share its keys and values.

## AI Infrastructure Economics

I lead [AI Infra Credit](https://aiinfracredit.com/en/about). We publish reproducible [capex and cash flow ledgers](https://aiinfracredit.com/en/research/september-capex-who-paid-for-the-buildout) based on public filings, [GPU pricing data](https://aiinfracredit.com/en/research/aws-gpu-prices-and-the-flexibility-premium), and [models of cost per accepted task](https://aiinfracredit.com/en/agent-cost).
