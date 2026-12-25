# Deepak Singh Kandari

AI engineer in Toronto with 13+ years of shipping production software. I train small models, build retrieval and agent systems, and measure whether they work.

**Portfolio: [aptsalt.github.io/aptsalt-landing](https://aptsalt.github.io/aptsalt-landing/)**

## Selected work

- **[ml-portfolio](https://github.com/aptsalt/ml-portfolio)**: a GPT, DPO and PPO written directly in PyTorch, plus encoder fine-tuning. Fine-tuning MiniLM raised NDCG@10 on the SciFact test queries from 0.645 to **0.703**.
- **[rag-eval-engine](https://github.com/aptsalt/rag-eval-engine)**: RAG with evaluation built in. Hybrid search scores **0.687** NDCG@10 on SciFact, against 0.654 for BM25 alone and 0.645 for vectors alone.
- **[llm-gateway](https://github.com/aptsalt/llm-gateway)**: one OpenAI-style API over five providers, with an eval of its own cache. At the default threshold, **2 of 20** near-identical but different questions got a wrong cached answer, so the README says when not to use it.
- **[alpha-advisor](https://github.com/aptsalt/alpha-advisor)**: a LangGraph wealth-advisory copilot on synthetic data, with graph RAG, human approval and an audit trail. Its rebalancing maths is tested on **200** random portfolios. [Demo with recorded runs](https://aptsalt.github.io/alpha-advisor/)
- **[context-engineering-academy](https://github.com/aptsalt/context-engineering-academy)**: 74 free chapters on building LLM agents. One reproducible example trims a tool result from 7,336 tokens to **188**. [Read it](https://aptsalt.github.io/context-engineering-academy/)

## Working on now

- **[Discuria](https://discuria.space)**: reason through an open problem, and an LLM judge scores the thinking on six dimensions. Live; the source is private.
- **[NavikLab](https://naviklab.com)**: scores how a developer steers an AI coding agent, on the same six dimensions. Live; the source is private.
- **[Token sparsity](https://aptsalt.github.io/aptsalt-landing/projects/token-sparsity)**: a study of how much of a video a model really has to redraw when only one person in it changes.

Each figure above comes from the README of the repo it describes, which also gives the method and the limits.

<img src="./assets/banner.gif" width="440" alt="A graphics card turned into a tiny glowing city">
