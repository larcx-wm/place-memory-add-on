# What was found: Place memory add on

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Moderate. A November 2026 newsletter says Percept AI has roughly a dozen customers at pilot stages because fitting robots to each site is costly (https://humansxmachina.substack.com/p/humans-ex-machina-11-17-2026). An industry write-up reports that the best of 14 memory designs in one benchmark raised simulated robot success from 17.93% to 44.51%, but several designs did worse than no memory, and that repetitive factory and parcel lines run fine without memory (https://read.corematter.com/p/robot-memory-task-readiness-2026). This is demand for robot site memory, not specifically for memory attached to a world model.

## Who might pay
Robot makers and integrators putting robots into many different customer sites, paid for by fewer field-engineer visits. Labs building generated worlds feel the pain too, but they build memory themselves.

## What the second check changed
I moved the status down from 'company does it'. LOCI's V-JEPA 2 and DreamerV3 connectors only convert a model's output into a database row; the guide's examples use random numbers in place of real model output, and its published world-model test uses made-up vectors of 16 numbers. Its look-up returns similar past records and a newness score and does not change the model's prediction. The hosted version, Wherebase, calls itself an independent project, is in private beta, has no paid plan on sale yet, and is mainly aimed at chat assistants and robot planners asking where things are. Percept is a real company, but its page does not mention world models. I also found much closer research than the first answer listed. LeMémoire adds a memory of the robot's own past actions and results to JEPA world models without changing any weights at run time. On a frozen, ready-made robot model (RoboJEPA) it cut prediction error on recorded real robot data by only 1.3% on average, though in simulation it raised success on one task from 50% to 72% when conditions fell outside training. Odyssey's Atlas (21 December 2026) stores how each place looks by map position. Promise stays at 2: robot site memory is a real pain, but the gain shown on a frozen real-robot model is small, and labs are building this into their own models.

## Closest matches
- [LeMémoire (arXiv 2611.38780)](https://arxiv.org/abs/2611.38780) (paper, same): Gives a JEPA world model a memory of every action it has taken in its current world and what happened, kept across attempts and used without changing weights; it was added to two small JEPA models and to the frozen RoboJEPA model, where it cut prediction error on recorded real robot data by 1.3% on average.
- [SE-JEPA (arXiv 2611.39434)](https://arxiv.org/abs/2611.39434) (paper, near): Groups a JEPA model's past experience by type of situation, trains a separate small predictor for each group, and picks the right one while running; success in a repeated test rose from 65.3% to 75.5% over five rounds.
- [Atlas, from Odyssey (arXiv 2612.35528)](https://odysseyml.github.io/atlas/) (company, near): Odyssey's research model draws a top-down map as it goes and stores how each spot looks at that map position, bringing back the right animal on 77% of returns inside the map against at most 21% for rivals; it is tested mainly on Minecraft villages, is built into one model, and its code is marked 'coming soon'.
- [ReDate, 'Old Is Not False' (arXiv 2611.00758)](https://arxiv.org/abs/2611.00758) (paper, near): Shows that video world models wrongly trust the newest stored picture after an action is undone, and fixes part of this without training by re-dating stored frames from the action log, tested on two families of models.
- [NVIDIA Cosmos Dataset Search](https://docs.nvidia.com/cosmos/cds/latest/introduction.html) (company, near): Software that lets a team index and search its own video collections by text or video; it covers part of the 'look up real recorded events' wording, but the introduction page does not describe searching by exact action and result.
- [Vestige](https://github.com/daksh777f/LOCI) (open source, near): A second small library that stores what a robot saw, where and when, and also where it looked and found nothing; it accepts V-JEPA 2 output as one kind of input and has no stars on GitHub.
- [LOCI (loci-stdb) and its hosted version, Wherebase](https://github.com/zd87pl/loci-db/blob/main/docs/WORLD_MODEL_INTEGRATION.md) (open source, same): Stores model embeddings with position and time, has connectors for V-JEPA 2 and DreamerV3, and looks up past moments similar to what the world model predicts; it returns those matches plus a 'how new is this' score, and the pages I read do not show it feeding the memory back into the model to improve its prediction.
- [Percept AI](https://www.usepercept.ai/) (company, near): Sells 'site memory that keeps robots adapting': it rebuilds a customer site from a scan, tests and tunes the robot's control model there, keeps a live spatial record, and passes tested fixes to the next compatible robot; its page does not mention world models or JEPA.
- [Niantic Spatial, Vega](https://roboticsandautomationnews.com/2026/12/16/niantic-spatial-dave-citron-vega-robot-training/108770/) (company, near): Turns video of a real site into one compact learned map per place, offered through an API, which can be exported to a simulator and used by the robot to find its position; the company contrasts it with generative world models rather than feeding one.
- [Externalise the Memory (arXiv 2610.30478)](https://arxiv.org/abs/2610.30478) (paper, near): Tests whether a robot agent's past experience should be trained into its weights or looked up at run time; attaching the lookup store added 34 points of success while training it into the weights added about 1 point. It uses a vision-language model on a simple reaching task, not a world model.
- [Mem-World (arXiv 2606.18960)](https://arxiv.org/abs/2606.18960) (paper, same): Gives a robot-arm world model an outside memory tied to surfaces in the scene, fetches the relevant past frames for a planned action, and reports better agreement with real robot results than an earlier model.
- [EWAM (arXiv 2606.12690)](https://arxiv.org/abs/2606.12690) (paper, near): Adds small layers, including an experience memory, to a frozen NVIDIA Cosmos3 model so it adapts to new task layouts without retraining the main model.

## Turned out not to match
- LOCI / Wherebase: rated 'same', but it is a place-and-time database with format converters for world models. It hands back matches and a newness score, does not improve the model's prediction, and its public world-model test uses made-up data. 'Near' is fairer.
- Percept AI: correctly rated 'near', but it does not support 'a company does it', since its page never mentions world models or JEPA and a November 2026 newsletter says its longer-term learning system is still in internal development.
- Mem-World: does what the first answer says, but it is a memory built into one particular world model, not an add-on that any model can use, so 'near' is fairer than 'same'.

## World model companies whose pages mention it
- [Decart](https://research.decart.ai/spatial-memory-codec) (does it in house): Its October 2026 research stores past views as small entries outside the model's recent context and hands back only the few needed when the camera returns to a place; it is a published result, not described as part of Oasis 3.

## LLM companies it came from
Engram, MemoraX AI, Graphon Labs, Cognee, Aristo Intelligence, Interloom, Anywhere, Synvo AI
