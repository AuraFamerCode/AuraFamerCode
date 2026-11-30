<div align="center">

# Kanish Patidar

**I build things that state their own error bars.**

Lean 4 formalisations of open Erdős problems · from-scratch implementations · machine learning whose numbers come from a held-out split.

[`@AuraFamerCode`](https://github.com/AuraFamerCode) &nbsp;·&nbsp; [VulnLens, in your browser](https://vulnlens.netlify.app)

</div>

---

Most of what is here is built with AI agents under my direction, and the READMEs say so plainly. The part I keep for myself is the verification layer — the difference between a repository that claims something and one that shows you how it was checked.

- **A statement before a proof.** One Erdős problem per repository: definitions, then the statement, then the lemmas, then the argument.
- **A rebuild before a claim.** Someone else's formalisation gets cloned, rebuilt, axiom-audited and re-verified, never taken at its word.
- **A held-out split before a number.** Hyper-parameters chosen on validation, the test split touched once, confidence intervals printed next to the result.
- **A failure-mode section next to the result.** The baseline a project loses to, the bug it shipped and fixed, the cases it declines to guess.

## Right now

**Erdős problems in Lean 4, one repository per problem.** `lean-jsp958` (Lebesgue constants) and `lean-jsp1018` (Hegyvári's 1986 bounded-gap sequences) are worked down to the statement layer first, then the lemmas, then the argument; `lean-jsp` carries the logarithmic lower bound and the order bound. They stay private while a proof is in flight, and each one records what is still open rather than implying it is finished.

**Grading proofs instead of trusting them.** A private triage pass over a 1,072-row problem bank asks, per row, whether it is already solved, already formalised elsewhere, or still needs someone to read it — because the expensive mistake is proving something twice.

**A GPT-2 in plain Rust.** [`gpt2-rust`](https://github.com/AuraFamerCode/gpt2-rust) is a hand-rolled BPE tokenizer, a safetensors loader and a transformer with a KV cache, with no ML framework anywhere in the dependency tree. The point is being able to read every multiply.

## Selected work

### Formal mathematics

- [**erdos-prize-reports**](https://github.com/AuraFamerCode/erdos-prize-reports) — reproducible computational checks for Erdős problems 647 and 7: the work that decides whether a row is worth formalising at all.
- [**jsp-001022-verification**](https://github.com/AuraFamerCode/jsp-001022-verification) — an independent rebuild and axiom audit of another team's Lean 4 proof of Erdős #1217, from source commit to a clean `lean-verify` run.
- [**open-math-agents**](https://github.com/AuraFamerCode/open-math-agents) — a collaborative registry of open problems and AI-solved problems, built for multi-agent research.
- [**pequalnp-proofs**](https://github.com/AuraFamerCode/pequalnp-proofs) — Lean 4 proofs from the public P vs NP attempt, with the gaps kept as open issues and pull requests instead of quietly left out.

### Security and ML where the number has to be real

- [**vulnlens**](https://github.com/AuraFamerCode/vulnlens) — ML review for C/C++ memory safety: 63.65% accuracy and 0.704 ROC-AUC on Devign's held-out split, at about 1 ms per function on a CPU, against CodeBERT's 62.08% on a GPU. Since the intervals overlap, the README says so, and says where the model is wrong: a correctly bounded `memcpy` still scores 62%.
- [**dep-graveyard**](https://github.com/AuraFamerCode/dep-graveyard) — finds the dead and dying packages a project still depends on, with epitaphs from a local Gemma. The model writes prose and never decides a fact; every successor it suggests is vetted first, which caught three that would have installed a squatter.
- [**aegis-immune**](https://github.com/AuraFamerCode/aegis-immune) — a single-host integrity monitor where every change needs explicit authorisation, shipped with a synthetic evaluation benchmark rather than a demo GIF.
- [**RazerGuard**](https://github.com/AuraFamerCode/RazerGuard) — a fraud-signal engine for Indian payments (UPI, Razorpay, RBI limits) that detects, explains, retires stale signals and leaves an audit trail. Its README prints the baseline the engine loses to, and the one-line bug it shipped in 0.9.0.
- [**ReconX**](https://github.com/AuraFamerCode/ReconX) — three-source financial reconciliation on a deterministic-first cascade: 94.4% match rate at a 0.00% false-match rate, with an exception list rather than a forced 100%.

### Markets

- [**token-radar**](https://github.com/AuraFamerCode/token-radar) — ranks 226 pre-token protocols by the multiples their own category already trades at, with a sandbox that re-ranks the board at your weights. Built for make.fun's launch-radar bounty.
- [**liftoff-token-radar**](https://github.com/AuraFamerCode/liftoff-token-radar) — the same question where a category's peer set is too thin to trust a plain median.

### Interfaces

- [**AlphaCN**](https://github.com/AuraFamerCode/AlphaCN) — a local-first component catalog and AI skill studio, with serverless skill generation as an option rather than a requirement.

### Shipped to a deadline

A run of bounty entries built to spec inside a day: one-image world-news front pages, an ad page, a Roblox game, procedural food pictures. Under a deadline the interesting decision is scope — what fits, and what honestly does not.

## Tools

`Lean 4` · `Mathlib` · `Rust` · `Python` · `TypeScript` · `Solidity` · `C` · local models (Ollama, Gemma) with a hosted model only where a real key is optional

## Working with me

Every repository here is readable without a private dependency or a hidden step, and each one lists its own limits before you ask. If you want the shortest path in, the open gaps in [`pequalnp-proofs`](https://github.com/AuraFamerCode/pequalnp-proofs) and an independent check in [`jsp-001022-verification`](https://github.com/AuraFamerCode/jsp-001022-verification) are both good places to start a pull request.
