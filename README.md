# Forge Experiments

**I removed the language model from a system that scored 100%. The score stayed at 100%.**

This is my notebook for small experiments in memory, adaptation and model evaluation. I use short runs to decide which questions deserve a larger training budget.

[All experiments](https://jimpopoola-website.vercel.app/lab) · [Mirror 3](https://jimpopoola-website.vercel.app/lab/mirror-3) · [Correction trials](https://jimpopoola-website.vercel.app/lab/corrections) · [Mirror 2](https://jimpopoola-website.vercel.app/lab/mirror-2)

## Mirror 3 · What did the model contribute?

I froze Qwen3.5-0.8B and trained a small recurrent memory separately. Training that component took 0.77 seconds. I evaluated three configurations on the same 72 held-out cases.

| Configuration | Correct | What the comparison tells us |
| --- | ---: | --- |
| Frozen model | 36/72 | Where the model starts on this task |
| Frozen model with memory | 72/72 | Adding the memory closes the entire gap |
| Memory alone | 72/72 | The smaller component can solve every case by itself |

The first two rows suggest a useful next step would be to improve how the model uses memory. The third row changed my priority. **I needed a harder evaluation.** Once the memory reaches the ceiling, the score has no room to reveal what the model adds.

### A harder test I’d run next

Give the system a previous correction that looks useful, then change which project it applies to. For example, one repository switches its test command while another keeps the original. Hold out whole task families during training. Can the system tell when to reuse the correction and when to leave a correct answer alone?

## A second surprise · Training on corrections

In a separate pilot, the model stopped correcting itself after I trained it on corrections. A final accuracy score alone would make it hard to diagnose that change.

| Trial | What happened | What I’d check next |
| --- | --- | --- |
| Show prior attempts | The score rose. | Give the control the same amount of extra context. |
| Train on corrections | Revisions stopped in the pilot. | Count repaired mistakes and newly spoiled answers separately. |
| Move memory inside the model | Performance fell. | Match the training budget and isolate which cases changed. |

These were brief trials on one Mac. A LoRA baseline trained in about 38 seconds. Its timing and the 0.77-second memory run cover different training jobs. In a separate navigation task, a four-parameter system steered a simulated rover across 2,048 routes.

## Mirror 2 · What survives the next task?

I trained on five classification tasks in sequence without replaying stored examples. Across 20 random seeds, mean forgetting fell from **0.4226 with Adam to 0.0999 with the experimental update rule**. Lower values mean less loss of earlier performance.

There is a catch worth testing. A network that learns less on the latest task may disturb earlier tasks less. I’d pair the seeds and compare forgetting at matched new-task accuracy. In another trial, an apparent optimizer advantage disappeared after I matched compute budgets.

## Research materials

The Mirror code and datasets are private. For experiments with public artifacts, see [the replay measurements](https://github.com/bdrazn/nueralMEM) and [BlobPager’s validation data](https://github.com/bdrazn/blobpager/blob/main/blobpager/logs/e7b-validation-digest.json).

**Tools** · Python, MLX, LoRA, Qwen3.5-0.8B and Node.js

[Forge Memory](https://github.com/bdrazn/forge-memory) · [Jimmy Popoola](https://github.com/bdrazn/bdrazn)
