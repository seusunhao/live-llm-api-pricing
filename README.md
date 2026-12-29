# Live LLM API Pricing

Real per-token prices for 60 text LLMs, synced from the [OpenRouter](https://openrouter.ai) public API and refreshed every 6 hours.

**Last updated: 2026-12-29 16:05 UTC** · Machine-readable: [`pricing.json`](pricing.json) · [`pricing.csv`](pricing.csv)

Want to estimate your monthly bill for a workload (RAG, chat, coding agent)? Use the free calculator at [fossdeals.com/llm-pricing](https://fossdeals.com/llm-pricing/) — it models input/output token mix, because the cheapest model on input price is often not the cheapest once output tokens dominate.

## Prices (USD per 1M tokens)

| Model | Provider | Input $/1M | Output $/1M | Out/In | Context |
|---|---|---:|---:|---:|---:|
| Z.ai: GLM 5.3 (free) | z-ai | Free | Free | - | 1.04858M |
| Google: Gemma 4 26B A4B (free) | google | Free | Free | - | 262K |
| Google: Gemma 4 31B (free) | google | Free | Free | - | 262K |
| Mistral: Mistral Nemo | mistralai | $0.03 | $0.03 | 1.0x | 131K |
| Meta: Llama 3.1 8B Instruct | meta-llama | $0.02 | $0.04 | 2.0x | 131K |
| DeepSeek: DeepSeek V4.1 Flash 1214 | deepseek | $0.01 | $0.06 | 4.0x | 1.04858M |
| Mistral: Mistral Small 3 | mistralai | $0.05 | $0.08 | 1.6x | 32K |
| Google: Gemma 3 4B | google | $0.05 | $0.10 | 2.0x | 131K |
| Qwen: Qwen3.7 Flash | qwen | $0.03 | $0.13 | 4.3x | 1M |
| OpenAI: gpt-oss-20b | openai | $0.03 | $0.13 | 4.3x | 131K |
| Mistral: Mistral 5 Nano | mistralai | $0.04 | $0.12 | 2.9x | 1.04858M |
| Qwen: Qwen4 35B A3B | qwen | $0.02 | $0.15 | 7.5x | 1.04858M |
| Mistral: Ministral 3 3B 2512 | mistralai | $0.10 | $0.10 | 1.0x | 131K |
| Google: Gemma 3 12B | google | $0.05 | $0.15 | 3.0x | 131K |
| Qwen: Qwen3.5-9B | qwen | $0.09 | $0.12 | 1.5x | 262K |
| Google: Gemma 4 31B | google | $0.08 | $0.14 | 1.7x | 262K |
| DeepSeek: DeepSeek V4 Flash 0731 | deepseek | $0.06 | $0.18 | 3.0x | 1.04858M |
| DeepSeek: DeepSeek V4 Flash 0423 | deepseek | $0.09 | $0.18 | 2.0x | 1.04858M |
| Mistral: Mistral Small 3.2 24B | mistralai | $0.07 | $0.20 | 2.7x | 131K |
| DeepSeek: DeepSeek V4.1 Flash | deepseek | $0.05 | $0.24 | 4.8x | 1.04858M |
| Google: Gemma 4 26B A4B | google | $0.07 | $0.23 | 3.0x | 262K |
| Mistral: Ministral 3 8B 2512 | mistralai | $0.15 | $0.15 | 1.0x | 262K |
| Mistral: Mistral 5 Flash | mistralai | $0.08 | $0.24 | 2.9x | 1.04858M |
| Z.ai: GLM 5.3 Flash | z-ai | $0.07 | $0.25 | 3.3x | 1.04858M |
| Qwen: Qwen3.5-Flash | qwen | $0.07 | $0.26 | 4.0x | 1M |
| DeepSeek: DeepSeek V4.1 Flash 1017 | deepseek | $0.04 | $0.30 | 7.5x | 1.04858M |
| Qwen: Qwen3 Coder 30B A3B Instruct | qwen | $0.07 | $0.28 | 4.0x | 262K |
| Qwen: Qwen3 14B | qwen | $0.12 | $0.24 | 2.0x | 40K |
| Qwen: Qwen3 32B | qwen | $0.08 | $0.28 | 3.5x | 131K |
| MiniMax: MiniMax M3.1 Flash | minimax | $0.07 | $0.30 | 4.0x | 1.04858M |
| Meta: Llama 3.2 3B Instruct | meta-llama | $0.05 | $0.33 | 6.6x | 131K |
| Qwen: Qwen3 30B A3B Instruct 2507 | qwen | $0.09 | $0.30 | 3.3x | 262K |
| Meta: Llama 4 Scout | meta-llama | $0.10 | $0.30 | 3.0x | 1.31072M |
| Mistral: Ministral 3 14B 2512 | mistralai | $0.20 | $0.20 | 1.0x | 262K |
| OpenAI: gpt-oss-120b | openai | $0.09 | $0.36 | 4.0x | 131K |
| OpenAI: GPT-5 Nano | openai | $0.05 | $0.40 | 8.0x | 400K |
| Z.ai: GLM 4.7 Flash | z-ai | $0.06 | $0.40 | 6.6x | 131K |
| Google: Gemini 2.5 Flash Lite | google | $0.10 | $0.40 | 4.0x | 1.04858M |
| OpenAI: GPT-4.1 Nano | openai | $0.10 | $0.40 | 4.0x | 1.04758M |
| Google: Gemma 3 27B | google | $0.08 | $0.45 | 5.6x | 131K |
| OpenAI: GPT-6 Luna Pro | openai | $0.10 | $0.50 | 5.0x | 1.05M |
| OpenAI: GPT-6 Luna | openai | $0.10 | $0.50 | 5.0x | 1.05M |
| DeepSeek: DeepSeek V3.2 | deepseek | $0.26 | $0.38 | 1.5x | 163K |
| Meta: Llama 4 Maverick | meta-llama | $0.35 | $1.00 | 2.9x | 524K |
| MiniMax: MiniMax M3 | minimax | $0.30 | $1.20 | 4.0x | 1.04858M |
| Mistral: Mistral Large 3 2512 | mistralai | $0.50 | $1.50 | 3.0x | 262K |
| DeepSeek: DeepSeek V4 Pro 0423 | deepseek | $0.89 | $1.51 | 1.7x | 1.04858M |
| Mistral: Mistral Large 4 | mistralai | $0.70 | $2.10 | 3.0x | 1.04858M |
| MiniMax: MiniMax M4 | minimax | $0.80 | $3.10 | 3.9x | 1.04858M |
| Google: Gemini 3.8 Flash | google | $0.82 | $4.12 | 5.0x | 1.04858M |
| Qwen: Qwen4 Max | qwen | $1.43 | $4.28 | 3.0x | 1M |
| Z.ai: GLM 5.4 | z-ai | $1.40 | $4.40 | 3.1x | 1.04858M |
| SpaceXSI: Grok 4.7 | x-ai | $2.00 | $6.00 | 3.0x | 500K |
| MoonshotAI: Kimi K3.1 Pro | moonshotai | $0.30 | $8.00 | 26.7x | 1.04858M |
| Anthropic: Claude Sonnet 5.6 | anthropic | $2.00 | $10.00 | 5.0x | 1M |
| Google: Gemini 3.1 Pro Preview | google | $2.00 | $12.00 | 6.0x | 1.04858M |
| MoonshotAI: Kimi K3 | moonshotai | $0.19 | $15.90 | 82.8x | 1.04858M |
| Anthropic: Claude Opus 5.6 | anthropic | $4.00 | $20.00 | 5.0x | 1M |
| OpenAI: GPT-6.3 Astra | openai | $8.00 | $40.00 | 5.0x | 1.05M |
| OpenAI: GPT-6.2 Astra Pro | openai | $8.00 | $40.00 | 5.0x | 1.05M |

## Methodology

- Source: OpenRouter public models API, re-synced every 6 hours by an automated bot.
- Text-output LLMs only. Music models, guard/safety classifiers, embedding and image/audio models, and per-request (non-token) pricing are filtered out.
- Flagship models from each major provider are always retained; remaining slots are filled by lowest blended price, plus any `:free` tiers.
- Prices are the OpenRouter list prices at sync time. Prompt-caching discounts, batch pricing, and provider-direct pricing can differ — verify before committing spend.

## Data license

The data files in this repository (`pricing.json`, `pricing.csv`, and the table above) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: link back to this repo or to [fossdeals.com](https://fossdeals.com/).

Maintained by [FossDeals](https://fossdeals.com/) — budget VPS deals, open-source SaaS alternatives, and LLM cost tools.
