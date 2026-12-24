# Hadi Irvani

Founder and operator in Atlanta. I have started and run companies in e-commerce, meal kits, real estate and hotels. Today I build private AI: an AI worker that runs on a company's own machines, tested on its own work before it goes live.

## What I'm building

- **[Staffbox](https://github.com/Staffbox-ai/staffbox)**, which I have built mostly myself, is an open-source AI worker (MIT) that runs on a Mac mini inside a small business, for example a trade supplier quoting from its price list. It runs [Hermes Agent](https://github.com/NousResearch/hermes-agent) on a local model. The model picks the item and quantity; code does the arithmetic. Version 0.1 runs in-house. No customer has run it yet.
- **[Staffbox scorecards](https://huggingface.co/datasets/staffbox/staffbox-scorecards)** (Hugging Face dataset), misses kept. On three unseen fictional trades, `qwen3:8b` on an RTX 3090 scored 22 to 31 of 40 on clean requests and 2 to 5 of 15 on messy ones. All three gave wrong prices, so all failed my bar of none. On the two demo companies I wrote the notes and quote rules for, it scored 351 of 360 on a Mac mini, after I fixed the rules on the first run's misses (345). Each company needs its own notes and its own test before go-live. 3,205 graded answers over 50 runs, comparison models included.
- **[Retrofit Atlas](https://retrofitatlas.org)** (in progress): nearly 7,000 former malls and suburban sites and what became of them. It uses the public map by the authors of *Retrofitting Suburbia* as a source, with credit. They have not reviewed or endorsed the Atlas, and many records are model-extracted and not yet reviewed.
- **A model tuned on my own writing** (personal project): Qwen3-8B (QLoRA) on my sent email, trained locally on one RTX 3090. Not published, and no public eval yet.
- **Hardware**: an ESP32 harness with ESPHome firmware that drives an adjustable-bed control box over its serial line from Home Assistant.

## Companies I've started and run

- **Infill Capital Partners and Lume, to September 2026**: founded a European real estate firm and its capsule-hotel platform.
- **Real estate, since 2009**: bought my first commercial property in 2009, then nine adaptive reuse projects in Blandtown, West Midtown Atlanta, 2019–2024.
- **PeachDish, 2013–2019**: founded and ran a meal-kit company.
- **Okabashi, 2009–2013**: led online sales and grew them from $1.3M to $5.4M.

## Boards

SwissChain Holding · Save Our Streams USA

## Tools

Python · Claude Code · Ollama · llama.cpp · Hermes Agent · MCP · Hugging Face · QLoRA · ESPHome · Home Assistant

**Working with me.** I build AI models around a company's own processes and data. If you own a real estate, e-commerce or professional services firm and one job costs your team time every week, I start with one small project with a fixed price and a fixed end date. I am also open to a senior AI product or solutions role, in Atlanta or remote. Message me on [LinkedIn](https://www.linkedin.com/in/hadi1/).
