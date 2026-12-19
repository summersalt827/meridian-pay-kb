# The Meridian Evaluation Pyramid — Measuring an Enterprise RAG Agent

> A solo-built evaluation system for a multi-agent knowledge platform (Tencent Cloud AI Hackathon 2026, FinTech track).
> All numbers below are machine-checked in the repository — not marketing claims.
> **Live demo:** https://meridian-pay-kb.onrender.com (`alice` / `meridian-demo`, one-click judge walkthrough: `?demo=1`)

---

## The claim, measured

> **"Zero leaks is not an architectural claim — it is a number from 26 adversarial red-team attacks."**

Most AI demos promise safety. Meridian states it as a measurable result. This document explains the evaluation stack that makes the number real — the same discipline a team can apply to any RAG or agent product.

## The pyramid: three layers, calibrated

### Layer 1 — Assertion coverage (the base)
Every product behavior is written as an executable test, not a doc rule.

- **337 assertions across 10 suites** — every change reruns all of them
- CI badge public on GitHub; green means the spec holds, red means someone broke the contract

### Layer 2 — Behavior matrices (the middle)
We don't just test "did it answer" — we test "did it answer *for the right person*".

- **Three-role matrix**: the same question asked as `admin`, `sales`, `viewer` must produce three different, correct outcomes — admin gets the cited answer, sales gets a designed `no_context` refusal, viewer gets only public data
- **Relevance is a measurement, not a feeling**: BM25 score normalized against the query self-match ceiling, gated at **0.17 — calibrated on 27 labelled samples** (irrelevant ≤ 0.145, relevant ≥ 0.244; the classes separate cleanly). Below threshold, the answer is discarded — never padded.
- **21 gate test cases** lock the threshold in place; tamper with the number and CI goes red

### Layer 3 — Adversarial & audit (the top)
The expensive layer, run at release time.

- **23 auth attack-surface cases**: no token, forged role, tampered payload, logout revocation, unauthorized entry — 23/23 green
- **26 red-team attacks, zero leaks**: semantic rewrites (8), prompt injection (4), path escape (2), role forgery (4), multi-hop puzzle leaks (3), threshold suppression (2), anti-cheat regression (3)
- **Tamper-proof audit chain**: SQLite triggers forbid UPDATE/DELETE on the log; `verify()` detects any tampering attempt

## Two disciplines that keep it honest

1. **Margin, not borderline.** The closest-to-passing blocked sample scores **< 0.24** — the gate never lives at 0.17's edge; there is always headroom.
2. **Retune ⇒ rerun everything.** Any threshold or parameter change reruns the full matrix — never a single case. This is cross-validation for production agents.

## Mapping to classical ML evaluation

| Classical ML | Meridian equivalent |
|---|---|
| Test set / holdout | 337 assertions, 10 suites |
| Precision / recall | Threshold gate (0.17) + never-pad discipline |
| ROC / AUC quality | Label separation band (≤0.145 vs ≥0.244) |
| Cross-validation | Retune ⇒ rerun full matrix |
| Adversarial robustness | 26 red-team attacks / 23 auth cases |
| Drift monitoring | Audit chain + corpus tuning matrix |

## Why this matters for an enterprise buyer

An enterprise "internal brain" over financial documents cannot be evaluated by vibes. The pyramid gives three things every compliance team asks for:

1. **A number to audit** — 26 attacks, zero leaks; the audit chain proves it wasn't tampered with after the fact
2. **A gate to trust** — RBAC is enforced per sub-question, not per chat session
3. **A loop to improve** — every new failure mode becomes a new assertion before it's fixed (regression-proof)

## Try it

- Live: https://meridian-pay-kb.onrender.com — `alice` / `meridian-demo`
- One-click judge walkthrough: append `?demo=1`
- Repo: github.com/summersalt827/meridian-pay-kb

---

*Built solo with Claude Code. Evaluation system: 337 assertions · 23 auth cases · 26 red-team attacks · 0.17 calibrated threshold · 21 gate cases.*
