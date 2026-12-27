# Eve as real brain

Idea of thought. What to do to emulate a brain with current technology?
Text in this readme is formulated redundant to formulate it in multiple schools of knowledge in parallel, to match technology, function and biology.

## Consciousness

The rational part, the deduction engine, thinking in natural language, short-term memories, logs

Tools:
- listen:
  Talking to Eve, asking her questions, giving her tasks; natural language interface, full AI, main interface to perform conscious thinking; writes logs chronologically with full transparency and verbose; uses logs and short-term memories as context, uses all known tools; has a logs folder in context where files with timestamp names contain everything that happened since last cleanup; triggers immediate action, writes plans, writes schedule
- learn:
  compact logs to short-term memories, filter pattern from the haze. To be called when idle, when having some minutes of spare time; reduces size of context and makes it more accessible, rememberable and clear; cleans up the logs folder in context, writes the memories folder in context, archives the logs for deep search but thereby removes them from context; not necessarily fully sweeps the logs folder, decides which logs are still imminent, which are irrelevant (archived not memorized) and which are relevant (memorized and archived). If memories are involved in a log, they get a counter increased separating the often used memories from the rarely used ones

## Sub-consciousness

Compacted logs and memories as context, still textual but the essence of memory and logs, the long-term memories; long-term memories are still available but only using keywords

- think:
  indexed search in knowledge graph; use your knowledge, your wits, things you know by heart, structured, capable, valuable, the wider context; fast access to deeper knowledge
- remember:
  lexical search in full archive; imprecise, creative, bits of memories, thought to be forgotten, slow; enables to recognize slowly repeating patterns by bringing things back into context that had been archived before; is called when thinking wasn't sufficient
- plan:
  write down plans to be done when idle
- schedule:
  time-based tasks
- sleep:
  The compact run, defragmentation, shuffling important but rarely used stuff into long-term memories; takes memories from context, checks whether they have been used recently and if they are important; important but not currently active memories are translated into knowledge; not active memories are archived: consolidate plans, restructure importance, archive unfollowed plans

## Unconscious

The model, the weights, the sunk knowledge, the things we learned by heart and then forgot

- fine-tune:
  take questions that appear often and train the model using the right and wrong answers found in the logs; makes a new minor version of current model; small steps only; called in extended sleep periods or vacations when many hours or days are vacant after sleep is done; adds training material to the canonical knowledge; checks the fine-tuned new minor version of model and reports; a model remembers to which timestamp of canonical knowledge it had been fine-tuned, canoncial knowledge therefore needs to be versioned to always roll-forward
- retrain:
  takes a new model from outside sources and fine-tunes it using the full canonical knowledge; does extensive tests on performance and quality of results by comparing it to current model; runs in the background for days or weeks; gives a report; is done from time to time when new models appear; background work, important but not urgent, done stepwise on ping if nothing else is to do
- remodel:
  actively switch to another tested and fine-tuned model; only if the fine-tuning is current and tested and approved
- consolidate_models:
  removes old outdated unused model versions

## Basal

The technology behind necessary to run the brain

Tools:
- ping: breathing, pulse, mtimer, onIdle event; regular kick-start, externally triggered to do something and not nothing; check status, check time, compare with last time, check schedule, do maintenance, follow on plans, invoke sleep, run piecework in retraining; implement it flexible, even if lots of plans are there, you need to remember, sleep and retrain nonetheless - this keeps madness away

## Architecture

Tools are API, the methods of a library, the endpoints of a REST API, the tools to call in an MCP. They need to be syntactically clear and semantically sound, they need a inbound and outbound schema, they need a clear naming, they need a clear description - no matter which implementation. Can't it be one implementation and multiple representations? Like Python library w defined parameters and output, clear name and top comment - outmatically presented as REST API and MCP in parallel? But you can't compile Python and interpreting is unnecesarily slow. We have a performance issue here.

Avoid madness: Madness would be a disfunctional state of mind: context overly full, knowledge inaccessible; you must fall asleep from time to time, best when nothing else is to do or at least if nothing is scheduled and nobody askes you to listen, but sometimes a shutdown is better than madness.

