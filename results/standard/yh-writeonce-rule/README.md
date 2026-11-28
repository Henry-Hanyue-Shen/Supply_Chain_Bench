# YH Write-Once Rule

**Normalized score: 61.47** on the 16 frozen `standard` seeds (mean cost 467.22, 16/16 protocol-clean).

**Authors:** Hanyue Shen, Xinling Liao, Yi'ou Yu, William Eiers (YH Intelligence Technology).

DeepSeek V4 Pro writes one ordering rule offline, at design time. The frozen rule places every weekly order with zero LLM calls at run time. It reads the wholesaler observation the standard protocol sends each week and keeps its own demand history within the episode.

The rule was chosen from twelve authored rules by their score on separately generated development seeds, before any run on the standard seeds. It is identified by its SHA-256:

```text
e4e2d333f238418dc4fc45b137dd6d879f4905d58cbd8403266bee9c44fc3af5
```

`run.json` holds the per-seed actions, weekly costs, total and reference costs, the aggregate score, and the run's provenance (benchmark commit, environment `research_spec`, capacity 400, 36 decision weeks). The rule itself is held by the authors under the hash above.
