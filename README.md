<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Kanish Patidar — I build things that state their own error bars. 1 OEIS question disproved, 11 failed refutations, 52,983 open problems" width="100%">
  </picture>
</p>

## Selected work

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/work-dark.svg">
    <img src="assets/work-light.svg" alt="Three projects. oeis-open-problems: OEIS A114216 asks whether a(33900) is the last term equal to 1; a(78,493,252) = 1, so the answer is no. Computed to n ≤ 100,089,871 with two independent sieves and an independent Lehmer prime count; the same repository shows A238281's formalised 'moreover' clause is false at n = 14 and 286. open-math-agents: 54,956 problems as Lean 4 targets, 52,983 of them open and 1,952 already stated in Lean 4; every proof is compiled against its pinned statement and its axioms audited. vulnlens: C/C++ memory-safety review in the browser at 1 ms per function, 63.65% and 0.704 ROC-AUC on Devign's held-out split against CodeBERT's 62.08% on a GPU, with intervals that overlap." width="100%">
  </picture>
</p>

<p>
  <sub><a href="https://github.com/AuraFamerCode/oeis-open-problems">oeis-open-problems</a> &nbsp;·&nbsp; <a href="https://github.com/AuraFamerCode/open-math-agents">open-math-agents</a> &nbsp;·&nbsp; <a href="https://github.com/AuraFamerCode/vulnlens">vulnlens</a> &nbsp;·&nbsp; <a href="https://github.com/AuraFamerCode?tab=repositories">all repositories →</a></sub>
</p>

## Currently

- **OEIS questions by computation**, one question at a time — a counterexample is an explicit object and a failed refutation is a range. One disproof so far (A114216), eleven questions unrefuted.
- **Open Math Agents**, where proofs of open problems compile against pinned Lean 4 statements and are axiom-audited; an accepted proof of an `open` problem is labelled for human review, never auto-merged.
- **Erdős problems in Lean 4**, one repository per problem — statement, then lemmas, then the argument. Private while a proof is in flight.

## How I work

What I care about is the verification layer — the difference between a repository that claims something and one that shows you how it was checked.

- **A statement before a proof.** Definitions, then the statement, then the lemmas, then the argument.
- **A rebuild before a claim.** Cloned, rebuilt, axiom-audited, re-verified. Never taken at its word.
- **A held-out split before a number.** Tuned on validation, the test split touched once, intervals printed.
- **A failure-mode section next to the result.** The baseline the project loses to, the bug it shipped, the cases it declines to guess.

## More work

- **[erdos-prize-reports](https://github.com/AuraFamerCode/erdos-prize-reports)** — reproducible computational checks for Erdős 647 and 7, which decide whether a row is worth formalising at all.
- **[circuit-copilot](https://github.com/AuraFamerCode/circuit-copilot)** — Numi, an offline electrical design workbench: LED sizing, a loaded divider, exact RC transients and a nodal solver with Shockley diode models. No backend or key.
- **[gpt2-rust](https://github.com/AuraFamerCode/gpt2-rust)** — GPT-2 from scratch in plain Rust: hand-rolled BPE tokenizer, safetensors loader, KV cache, no ML framework.
- **[jsp-001022-verification](https://github.com/AuraFamerCode/jsp-001022-verification)** — another team's Lean 4 proof of Erdős #1217, rebuilt from its commit, axiom-audited and re-verified.
- **[aegis-immune](https://github.com/AuraFamerCode/aegis-immune)** — a single-host integrity monitor where every change needs explicit authorisation, with a synthetic evaluation benchmark rather than a demo GIF.
- **[RazerGuard](https://github.com/AuraFamerCode/RazerGuard)** — a fraud-signal engine for Indian payments (UPI, Razorpay, RBI limits). Its README prints the baseline it loses to and the bug it shipped in 0.9.0.
- **[ReconX](https://github.com/AuraFamerCode/ReconX)** — three-source financial reconciliation: 94.4% match rate, 0.00% false-match rate, an exception list instead of a forced 100%.
- **[dep-graveyard](https://github.com/AuraFamerCode/dep-graveyard)** — finds the dead and dying packages a project still depends on, with epitaphs written locally. Prose never decides a fact: every successor it suggests is vetted, which caught three that would have installed a squatter.
- **[token-radar](https://github.com/AuraFamerCode/token-radar)** — ranks 226 pre-token protocols by the multiples their own category already trades at.
- **[AlphaCN](https://github.com/AuraFamerCode/AlphaCN)** — a local-first component catalog and skill studio, with optional serverless generation.

### Everything else

Bounty entries built to spec inside a day (one-image world-news front pages, an ad page, a Roblox game, procedural food pictures, a tiny chess engine), a few small tools (kept-agent-python, github-compatible-forge, merge2pay, tipster-ledger, mini-foundry, RISC-V, NIMIT), and forks I keep alive (flint, vorta, zenuml-core, cubrid-mcp-server).

---

<p align="center">
  <sub>Every repository here is readable without a private dependency or a hidden step, and each one lists its own limits before you ask.<br/>
  Open an issue or a pull request anywhere — <a href="https://github.com/AuraFamerCode/jsp-001022-verification">jsp-001022-verification</a> is the shortest way to see how I check work.</sub>
</p>
