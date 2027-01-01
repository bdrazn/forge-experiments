# Forge Experiments

**What would convince me that a model learned from a mistake?**

I run small experiments before committing to a larger training run. The most useful one so far produced a perfect score and a reason to question it.

## Mirror 3 · Which component learned?

I tested a frozen Qwen3.5-0.8B model with a separate memory on 72 held-out cases. The combined system answered twice as many cases correctly. Then I removed the language model.

| Condition | Correct |
| --- | ---: |
| Frozen model alone | 36/72 |
| Frozen model with memory | 72/72 |
| Memory alone | 72/72 |

The memory trained in 0.77 seconds. Its performance on its own changed my interpretation. This task established that the memory could solve the cases. It gave me no evidence of an improvement in the frozen model.

### Other trials from the same session

| Trial | Observation |
| --- | --- |
| LoRA baseline | An adapter trained in about 38 seconds. |
| Show the model its prior attempts | The score rose, but the comparison did not isolate a benefit from prior experience. |
| Train on corrections | The trained model stopped correcting itself on the test. |
| Move memory inside the model | Performance declined. |
| Separate navigation experiment | A four-parameter system steered a simulated rover across 2,048 routes. |

These were short pilots on one Mac. The navigation task used a different evaluation from the 72-case comparison.

## Mirror 2 · What survives the next task?

Across five sequential classification tasks and 20 random seeds, mean forgetting fell from 0.4226 with the Adam baseline to 0.0999 with the experimental training method. Lower is better. The result is specific to this sequence of tasks.

Two checks also changed the direction of the work. A reduced memory budget performed comparably to full retention in a separate replay, and an apparent optimizer advantage disappeared after matching compute budgets.

## Next experiment

I would separate three kinds of failure. Did the system miss relevant evidence? Did it answer without support? Did a correction break an answer it had previously gotten right? Scoring all three would make it harder for a system to improve one metric by simply refusing more questions.

## Related work

- [Forge Memory](https://github.com/bdrazn/forge-memory) covers retrieval and latency measurements.
- [BlobPager](https://github.com/bdrazn/blobpager) documents a separate inference study I directed with ForgeAI, the research agent I built.

The training code and datasets for Mirror remain private.

**Tools** · Python, MLX, LoRA, Qwen3.5-0.8B, Node.js
