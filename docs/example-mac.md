**Reflection:** You want a buying decision, not a spec sheet: for every Apple configuration sold new today, how much model quality ("intelligence") and how much speed (tokens per second) you get per unit of money. A good answer has to tie memory to the largest model that runs well, show generation and prompt-processing speed separately, and use current prices and measured benchmarks rather than estimates.

**Modules:** Recency, Practitioner sources, Primary sources, Critique, Structure

**Questions:**
1. Which country's Apple Store prices should the comparison use? Prices and the value ranking differ by market. *Suggested default: the country you would buy in; if unsure, US prices in USD.*

**Hint:** A plan might serve this better: one prompt for the current lineup and prices, one for measured benchmarks per memory tier, and one that computes the price-per-intelligence and price-per-token figures from both. A single prompt has to do all three at once, and the benchmark part tends to come out thin.

**Prompt: Apple devices for local AI, ranked by price-performance**

```
I want to buy a new Apple device to run AI models locally, and I want to choose it by price-performance. Please compare every configuration I can buy new from Apple today (December 2026) by how much local AI capability and speed I get for the money.

Scope:
- "Buy new today" means configurations Apple currently sells new, including build-to-order choices such as memory and storage upgrades. Leave out discontinued, used and refurbished devices. Survey the current lineup yourself across all device classes that can realistically run models locally, and say briefly why any class you leave out does not qualify.
- "Local AI" here mainly means running open-weight language models on the device. If the value ranking would look clearly different for other local workloads (image generation, speech, fine-tuning), mention that briefly.
- Use official Apple Store list prices from one country consistently, name the country, currency and the date you checked, and note where prices for the same configuration differ notably between major markets.

Define price-performance with at least these two measures, and explain how you computed each:
1. Price per intelligence: for each configuration, the most capable model it can run in practice. That means the model fits into the memory the GPU can actually use (find out how much unified memory macOS makes available to the GPU by default and whether that can be changed), leaves room for the context window and the system, and uses a quantization that does not noticeably hurt quality. Then measure how capable that model is, using benchmarks or leaderboards that are current and widely trusted. Explain how memory size translates into model size, quantization and context length.
2. Price per token output: token generation speed (tokens per second) for representative models at each memory tier, plus prompt processing speed and time to first token. These can rank devices differently, so show both, and say how the ranking changes between short interactive chat and long-context or agentic workloads.
Also cover the specs that drive these numbers (memory capacity, memory bandwidth, GPU cores and anything else that turns out to matter), and say what speeds practitioners consider usable for interactive work versus background tasks.

Sources:
- For prices and specs, use Apple's own store and spec pages and give a verbatim quote or exact figure with the exact page URL.
- For performance, search where practitioners publish measured results: GitHub issues, discussions and benchmark threads of the inference runtimes used on Apple silicon, Hugging Face, LinkedIn posts and articles, developer blogs, forums and independent reviews that publish measured numbers. Report what people actually measured, with the model, quantization, context length and runtime version used, and say how many independent reports agree.
- Prefer measured results over estimates. Where you have to estimate (for example from memory bandwidth), label it as an estimate and show the calculation.
- Prioritise sources from the last one to three months, because the lineup, prices, models and runtimes change quickly. Date every source, flag results from older chip generations or outdated runtime versions, and when older and newer sources disagree because something really changed, prefer the newer one.
- Search broadly and in several rounds instead of stopping at the first benchmark pages you find.

Critique and risks: give every configuration its downsides, not only the weak ones. Look for upgrade options that cost a lot but add little for local AI, thermal throttling or sustained-load limits in smaller or portable devices, software and runtime support gaps, how comparable the published benchmarks really are, storage needed for model files, and whether a lineup refresh that would change the picture is announced or credibly reported. Weigh how serious and well supported each point is.

Output:
- First, the criteria and formulas you used.
- Then one table with a row per configuration you found, with columns for: device and chip, CPU and GPU cores, unified memory, memory bandwidth, storage, price, largest model class it runs well and that model's benchmark score, generation tokens per second, prompt processing speed, price per GB of memory, price per token per second, price per intelligence point, and source links. Mark which cells are measured, which are estimated and which have no data.
- Then a short conclusion: which configurations sit on the price-performance frontier, which give the best value at different budget levels and for different workloads, which are poor value, and what would change the recommendation.
- Finally, where the evidence is thin, contested or out of date.
```
