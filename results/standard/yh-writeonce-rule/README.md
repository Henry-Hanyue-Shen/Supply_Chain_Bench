# YH Write-Once Rule

**Normalized score: 65.67** on the 16 frozen `standard` seeds (mean cost 437.38, 16/16 protocol-clean).

**Authors:** Hanyue Shen, Xinling Liao, Yi'ou Yu (YH Intelligence Technology); William Eiers (Stevens Institute of Technology).

DeepSeek V4 Pro writes one ordering rule offline, at design time. The frozen rule places every weekly order with zero LLM calls at run time. It reads the wholesaler observation the standard protocol sends each week and keeps its own demand history within the episode.

The rule was selected from 145 authored rules by the lowest total cost on 16 development seeds, drawn with the benchmark's own `derive_seed("standard", index, phase="development")` and disjoint from the standard seeds. It is identified by its SHA-256:

```text
115cc53834ad1f779d756800ee34c9f9495308f1eeef9b3ac465fec3df01637c
```

`run.json` holds the per-seed actions, weekly costs, total and reference costs, the aggregate score, and the run's provenance (benchmark commit, environment `research_spec`, capacity 400, 36 decision weeks). The rule itself is held by the authors under the hash above.
