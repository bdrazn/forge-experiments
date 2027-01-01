# Forge Experiments — small models, honest results, and the infra that's missing

Where Forge tries the ideas that aren't ready for production: memory inside model weights, learning from mistakes on a 0.8B model, and a computer compiled into a language model. Most of it fails. The failures are the point.

> Most code and data are private. This page is the public lab record.

## The goal

From the Mirror 3 working note:

> A stable small model that recognises when it lacks evidence, investigates with tools, corrects errors, and retains verified lessons in removable weights. Model size and closed-book recall are secondary. Measure unsupported claims alongside useful answers, so that refusing everything cannot count as success.

That last clause matters: an abstention is cheap, so the bench scores refusals and answers on the same board.

## Mirror 3 — Qwen3.5 0.8B on one Mac

Four-bit Qwen3.5 0.8B, LoRA, MLX, five-minute pilots. Six experiments in one sitting:

| # | Experiment | Result | Time |
| --- | --- | --- | --- |
| 1 | LoRA fine-tune | Baseline trained adapter | ~38 s |
| 2 | Feed it its previous experiences | Improved, but **no measurable difference** from experience | 63 s |
| 3 | Train on corrections | **The trained model stopped correcting itself** | 81 s |
| 4 | Frozen Qwen + small prediction-error-driven **recurrent memory** | **36/72 → 72/72 (100%)** on the held-out set; recurrent memory alone reached the same score | 0.77 s train · 6.96 s total |
| 5 | Tiny rover | A **4-parameter** learning system steered a simulated rover across **2,048 routes** — no LLM | 1.36 s total |
| 6 | Recurrent memory **inside** Qwen's hidden states (32,800 trainable params) | **Degraded the model** | 3.98 s train · 24.6 s total |

**The honest headline:** the 100% result was the memory doing the work, not Qwen getting better. We made a small learning mechanism that can complement a frozen model — we did not yet improve the frozen model. Experiment 6 is what trying to do that looked like, and it failed. The next lead came from published work on selective memory in this exact model family: we were injecting in the wrong place.

## Mirror 2 — the "brain equation", tested

- **Two-timescale continual learning** — protected slow weights + fast updates, no replay buffer: mean forgetting **0.0999** vs **0.4226** for default Adam across five sequential classification tasks (20 seeds).
- **Active forgetting** — a 15%-retention buffer was statistically indistinguishable from a perfect-recall buffer on real Forge task-memory sessions, so the perfect-recall target was dropped.
- **Two results that killed their own ideas** — a recency term turned out to be the wrong shape, and an optimizer-search "win" was a budget artifact once budgets were matched. Both stayed in the record.

## The computer

**Qwenputer** (an open project by divagr18) is the spur for this thread: a CPU compiled into the weights of a language model — an exact computer inside Qwen3.5-4B with its Gated DeltaNet state as RAM: a hashed directory, chunk chains, registers and snapshot persistence, all in-weights.

Forge's contribution was to port that memory-store design out of the weights into an ordinary Node module with no dependencies, then add the piece the model didn't have — recall by meaning — and use it to prototype the embedding-free retrieval geometry now used in production (a 4D golden-angle torus; see **Forge Memory**).

The port is deliberately blunt about its limits: word-overlap is recall, not semantics; a 64-bit signature collided too often in practice, so the default became 256 bits; a one-word query cannot tell a real match from a hash coincidence.

## What's missing: training infrastructure

Every experiment above ran on one laptop under a five-minute budget. That is enough to falsify an idea in seconds — and not enough to train a model that keeps what it learns.

What this work needs next is infrastructure, not more ideas:

- a real training setup (more than one consumer GPU) and the queueing to use it;
- reproducible dataset construction and seeded runs as a default, not a favour;
- regression evals that weight **unsupported answers** as heavily as wrong ones, and track newly spoiled answers after every edit;
- versioned checkpoints and detachable weight changes, so "did it learn?" has an answer that survives a restart.

That is the next thing I want to build. The experiments are waiting for it.

## Also in the lab

Retrieval-judge calibration · thought-loop triage · phyllotaxis search (golden-angle parallel byte-target search) · memory activation experiments · PHY evidence sharing across a swarm · an embedding-free 4D torus retriever.

## Stack

Python · MLX / LoRA · Qwen3.5-0.8B · Node (dependency-free prototypes) · replay benchmarks

## Status

Ongoing research. No production code is in these experiments; the results here are from controlled, seeded runs.
