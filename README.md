<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Kanish Patidar — I build things that state their own error bars" width="100%">
  </picture>
</p>

<p>
  <sub><b>8</b> Lean 4 repositories &nbsp;·&nbsp; <b>1,072</b> problem-bank rows triaged &nbsp;·&nbsp; <b>94.4%</b> match rate &nbsp;·&nbsp; <b>0 GPU</b></sub>
</p>

## Start here

**[vulnlens](https://github.com/AuraFamerCode/vulnlens)** — C/C++ memory-safety review that runs in your browser at 1 ms per function. 63.65% accuracy and 0.704 ROC-AUC on Devign's held-out split, against CodeBERT's 62.08% on a GPU. The intervals overlap, and the README says where the model is wrong.

**[jsp-001022-verification](https://github.com/AuraFamerCode/jsp-001022-verification)** — another team's Lean 4 proof of Erdős #1217, rebuilt from its source commit, axiom-audited and re-verified. The clearest picture of how I check work.

**[gpt2-rust](https://github.com/AuraFamerCode/gpt2-rust)** — GPT-2 in plain Rust: hand-rolled BPE tokenizer, safetensors loader, transformer with a KV cache, no ML framework anywhere in the tree.

## Currently

- **Erdős problems in Lean 4**, one repository per problem — statement layer first, then the lemmas, then the argument. Private while a proof is in flight.
- **Grading 1,072 problem-bank rows** for what is already solved, already formalised elsewhere, and what still needs someone to read it.
- **A GPT-2 from scratch in Rust**, on the principle that a model you cannot read is a model you cannot check.

## How I work

Almost everything here is built with AI agents under my direction, and the READMEs say so plainly. What I keep for myself is the verification layer — the difference between a repository that claims something and one that shows you how it was checked.

- **A statement before a proof.** Definitions, then the statement, then the lemmas, then the argument.
- **A rebuild before a claim.** Cloned, rebuilt, axiom-audited, re-verified. Never taken at its word.
- **A held-out split before a number.** Hyper-parameters on validation, the test split touched once, intervals printed next to the result.
- **A failure-mode section next to the result.** The baseline the project loses to, the bug it shipped, the cases it declines to guess.

## Selected work

### Formal mathematics

- **[erdos-prize-reports](https://github.com/AuraFamerCode/erdos-prize-reports)** — reproducible computational checks for Erdős problems 647 and 7: the work that decides whether a row is worth formalising at all.
- **[open-math-agents](https://github.com/AuraFamerCode/open-math-agents)** — a collaborative registry of open problems and AI-solved problems, for multi-agent research.
- **[pequalnp-proofs](https://github.com/AuraFamerCode/pequalnp-proofs)** — Lean 4 proofs from the public P vs NP attempt, with the gaps kept as open issues and pull requests.

### Security and ML

- **[dep-graveyard](https://github.com/AuraFamerCode/dep-graveyard)** — finds the dead and dying packages a project still depends on, with epitaphs from a local Gemma. The model writes prose and never decides a fact; every successor it suggests is vetted, which caught three that would have installed a squatter.
- **[aegis-immune](https://github.com/AuraFamerCode/aegis-immune)** — a single-host integrity monitor where every change needs explicit authorisation, shipped with a synthetic evaluation benchmark rather than a demo GIF.
- **[RazerGuard](https://github.com/AuraFamerCode/RazerGuard)** — a fraud-signal engine for Indian payments (UPI, Razorpay, RBI limits) that detects, explains, retires stale signals and leaves an audit trail. Its README prints the baseline the engine loses to, and the one-line bug it shipped in 0.9.0.
- **[ReconX](https://github.com/AuraFamerCode/ReconX)** — three-source financial reconciliation on a deterministic-first cascade: 94.4% match rate, 0.00% false-match rate, and an exception list instead of a forced 100%.

### Markets

- **[token-radar](https://github.com/AuraFamerCode/token-radar)** — ranks 226 pre-token protocols by the multiples their own category already trades at, with a sandbox that re-ranks the board at your weights.
- **[liftoff-token-radar](https://github.com/AuraFamerCode/liftoff-token-radar)** — the same question where a category's peer set is too thin to trust a plain median.

### Interfaces

- **[AlphaCN](https://github.com/AuraFamerCode/AlphaCN)** — a local-first component catalog and AI skill studio, with serverless skill generation as an option rather than a requirement.

## Everything else

<details>
<summary><b>Bounty entries, forks and smaller tools</b></summary>

<br/>

Built to spec inside a day: one-image world-news front pages, an ad page (`bring-the-humans-ad`), a Roblox game (`roblox-brainrot-01`), procedural food pictures (`food-picture-01`), a tiny chess engine (`tiny-chess-01`). Under a deadline the interesting decision is scope — what fits, and what honestly does not.

Smaller tools: `github-compatible-forge`, `merge2pay`, `tipster-ledger`, `mini-foundry`, `RISC-V`, `NIMIT`. Forks I keep alive: `flint`, `vorta`, `zenuml-core`, `cubrid-mcp-server`.

</details>

## Tools

`Lean 4` · `Mathlib` · `Rust` · `Python` · `TypeScript` · `Solidity` · `C` · local models (Ollama, Gemma), with a hosted model only where a key is optional

---

<p align="center">
  <sub>Every repository here is readable without a private dependency or a hidden step, and each one lists its own limits before you ask.</sub>
</p>
