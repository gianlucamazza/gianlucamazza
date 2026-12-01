# Gianluca Mazza

Independent AI consultant.

I take LLM systems into production: **state, recovery, eval, cost**.
The first step is a written production readiness review, with no code changes →
[gianlucamazza.it/en/services](https://gianlucamazza.it/en/services)

## Proof

- [xllama](https://github.com/gianlucamazza/xllama): local language models on
  Xbox Series X|S consoles in Developer Mode. It is an app you sideload onto the
  console, running llama.cpp (GGUF) on the CPU or on a D3D12 GPU backend, with an
  optional OpenAI- and Ollama-compatible API on your local network (off by default).
  Independent project, not affiliated with or endorsed by Microsoft.
  Not affiliated with or endorsed by Ollama Inc.
- [xllama-remote](https://github.com/gianlucamazza/xllama-remote) (`xlr`): a
  command-line client and terminal UI for the xllama LAN API, also usable with other
  OpenAI-compatible servers. The model runs on the console; when it proposes a tool
  call, `xlr` runs that tool on your computer; writes and shell commands ask first.
  `pip install xllama-remote`
- [ragfs](https://github.com/gianlucamazza/ragfs): a FUSE filesystem for LLM agents,
  with structured file operations, audit logging, undo and semantic search.
- [mklang](https://github.com/gianlucamazza/mklang): a declarative language for
  LLM-driven state machines. Gates decide, checkpoints resume, and the experiment
  pages publish their negative results.
- [orka](https://github.com/gianlucamazza/orka): a self-hosted Rust agent runtime.
  One priority queue takes requests from many channels into bounded LLM workflows.
  Pre-release, no SLA.
- [emotional-memory](https://github.com/gianlucamazza/emotional-memory): a memory
  layer for LLMs with reproducible benchmarks
  ([DOI 10.5281/zenodo.19972258](https://doi.org/10.5281/zenodo.19972258)); results
  outside the regime where it helps are reported.
- [openfatture](https://github.com/gianlucamazza/openfatture): open-source FatturaPA
  e-invoicing for Italian freelancers, CLI-first.

[gianlucamazza.it](https://gianlucamazza.it) · info@gianlucamazza.it ·
[LinkedIn](https://www.linkedin.com/in/gianlucamazza) · [X](https://x.com/gmazza1989) ·
[Hugging Face](https://huggingface.co/gianlucamazza)
