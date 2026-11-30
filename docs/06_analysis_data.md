# `<analysis_data>` Block

- **Paper:** Section 3.3.6
- **Template:** [`prompt/prompt_template.txt`, lines 54–64](../prompt/prompt_template.txt#L54-L64)

## Prompt text

```text
<analysis_data>
- Resource limits: 2 CPU cores, 4GB memory per container
- Idle baseline for each component: bono(~0.018 CPU core(s), ~200 MB), sprout(~0.02 CPU core(s), ~5500MB), homer(~0.008 CPU core(s), ~1200MB), homestead(~0.012 CPU core(s), ~500MB)
- Similar historical scenarios (RAG retrieved):
  CPU patterns: {historical_cpu_data}
  Memory patterns: {historical_memory_data}
  Network patterns: {historical_network_data}
  Pod count patterns: {historical_pod_counts}
- Recent Scaling History by Component: {scaling_history}
- Cluster: {cluster_id}
</analysis_data>
```

## Explanation

### Purpose

`<analysis_data>` injects the current state of the system into the prompt: the resource limits of each container, the idle baseline of each component, the utilization records of the last three minutes, the recent scaling history and the cluster identifier.

We noticed that the idle baseline can also affect scaling decisions: without it, the model may mistake a component's normal idle usage for load. We therefore measured the idle resource usage of each component and added it to the prompt. Users applying the template to their own environment should measure these values again.

The historical utilization data are kept in a ChromaDB vector store and inserted into the prompt through RAG, which is why line 57 is labeled "RAG retrieved" (see Section 3.2.2 of the paper).

---

← [05 `<scaling_decision_framework>`](05_scaling_decision_framework.md) · [Back to README](../README.md) · [07 `<<<ABSOLUTE_OUTPUT_CONSTRAINTS>>>`](07_absolute_output_constraints.md) →
