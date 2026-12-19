<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Kanish Patidar — I build things that state their own error bars. 1 OEIS question disproved, 11 attacked and not refuted, 52,983 open problems" width="100%">
  </picture>
</p>

## Selected work

<p align="center">
  <a href="https://github.com/AuraFamerCode/oeis-open-problems"><img src="assets/card-oeis.svg" alt="oeis-open-problems — a(78,493,252) = 1 shows the open question for OEIS A114216 is false; checked to n ≤ 100,089,871 with two independent sieves and an independent Lehmer prime count" width="278"></a>
  <a href="https://github.com/AuraFamerCode/open-math-agents"><img src="assets/card-openmath.svg" alt="open-math-agents — 54,956 problems as Lean 4 targets, 52,983 of them open; 1,952 already stated in Lean 4 and 1,973 solved results still lacking a machine-checked proof" width="278"></a>
  <a href="https://github.com/AuraFamerCode/vulnlens"><img src="assets/card-vulnlens.svg" alt="vulnlens — C/C++ memory-safety review in the browser at 1 ms per function on a CPU; 63.65% accuracy and 0.704 ROC-AUC on Devign's held-out split against CodeBERT's 62.08% on a GPU, with confidence intervals that overlap" width="278"></a>
</p>

## Now

- **Erdős problems, formalised in Lean 4** — one repository per problem: statement, lemmas, then the argument.
- **Open Math Agents** — proofs of open problems, compiled against pinned Lean 4 statements and axiom-audited before merge.
- **OEIS questions, attacked by computation** — a counterexample is an explicit object; a refutation attempt is a finite range.

## How I work

I care most about the part that decides whether a result stands: how it was checked, and what would falsify it.

- **I write the statement before the proof.** Definitions, then the statement, then the lemmas, then the argument.
- **I rebuild before I trust.** Another team's proof is cloned, rebuilt, axiom-audited and re-verified, never taken at its word.
- **I fix the split before I quote a number.** Tuned on validation, the test split touched once, intervals printed.
- **I write the failure mode down.** The baseline it loses to, the bug it fixed, and the cases outside its range.

## Also

- **[erdos-prize-reports](https://github.com/AuraFamerCode/erdos-prize-reports)** — reproducible computational checks for Erdős #647 and #7, which decide whether a problem is worth formalising at all.
- **[circuit-copilot](https://github.com/AuraFamerCode/circuit-copilot)** — Numi, an offline electrical design workbench: LED sizing, loaded voltage dividers, exact RC transients and a nodal solver with Shockley diode models. It runs with no backend and no key.
- **[gpt2-rust](https://github.com/AuraFamerCode/gpt2-rust)** — GPT-2 from scratch in plain Rust: a hand-rolled BPE tokenizer, a safetensors loader and a KV cache, with no ML framework.
- **[jsp-001022-verification](https://github.com/AuraFamerCode/jsp-001022-verification)** — another team's Lean 4 proof of Erdős #1217, rebuilt from its commit, axiom-audited and re-verified.
- **[aegis-immune](https://github.com/AuraFamerCode/aegis-immune)** — a single-host integrity monitor where every change needs explicit authorisation, shipped with a synthetic evaluation benchmark.
- **[RazerGuard](https://github.com/AuraFamerCode/RazerGuard)** — a fraud-signal engine for Indian payments such as UPI and Razorpay; its README shows the baseline it loses to and a bug fixed in 0.9.0.
- **[ReconX](https://github.com/AuraFamerCode/ReconX)** — three-source financial reconciliation: 94.4% of transactions matched with no false match, and an exception list instead of a forced 100%.
- **[dep-graveyard](https://github.com/AuraFamerCode/dep-graveyard)** — finds the dead and dying packages a project still depends on, with epitaphs written locally. Every successor it suggests is vetted, which caught three that would have installed a squatter.
- **[token-radar](https://github.com/AuraFamerCode/token-radar)** — ranks 226 pre-token protocols by the multiples their own category already trades at.
- **[AlphaCN](https://github.com/AuraFamerCode/AlphaCN)** — a local-first component catalog and skill studio, with optional serverless generation.

### Everything else

Bounty entries built to spec in a day (one-image world-news front pages, an ad page, a Roblox game, procedural food pictures, a tiny chess engine), a few small tools (kept-agent-python, github-compatible-forge, merge2pay, tipster-ledger, mini-foundry, NIMIT, NIMIT_v2), a RISC-V page, and forks I keep alive (flint, vorta, zenuml-core, cubrid-mcp-server).

---

Private repositories stay private while a proof is in flight. Everything public here states what it measures and where it stops; issues and pull requests are welcome on any repository.
