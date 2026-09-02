# Research Divergence

Forgeflow automatically routes focused research tasks to normal research or divergent research. The automatic decision is deterministic, local, and visible before work begins.

## Using it

```text
/research choose a service boundary under uncertain growth
/research --no-diverge investigate a verified root cause
/research --diverge compare consequential architecture approaches
/forgeflow-research-divergence-advice <task>
```

Focused `/research <task>` selects the route from the task text. `--no-diverge` forces normal research and `--diverge` forces divergent research. An unfocused `/research` invocation remains normal because there is no task text to classify. The advice command previews the route without starting research.

## What divergence changes

Divergent research produces isolated alternatives through fixed frames, then uses a separate critic and an independent codebase-evidence lane to converge. It is useful when a decision has meaningful tradeoffs, several plausible approaches, uncertain requirements, or a risk of premature convergence.

Normal research remains the right route for narrow factual questions, confirmed defects, established conventions, and tasks where a focused answer matters more than comparing alternatives.

Routing is read-only. It does not write project files, invoke the network, or make the decision irreversible. Every automatic recommendation remains overrideable.

## Evidence and boundaries

The policy was evaluated with paired normal-versus-divergent research tasks, holdout cases, routing controls, and blinded human scoring. The benchmark supports automatic routing as a convenience, not as a replacement for judgment. Use the overrides whenever the task context calls for a different route.
