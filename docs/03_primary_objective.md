# `<primary_objective>` Block

- **Paper:** Section 3.3.3
- **Template:** [`prompt/prompt_template.txt`, lines 20–24](../prompt/prompt_template.txt#L20-L24)

## Prompt text

```text
<primary_objective>
After analyzing the resource usage in the additional information provided, please determine:
1. Whether scaling is needed: Scale Out, Scale In, or Maintain
2. If scaling is recommended, please specify which component (bono, sprout, homestead, homer, etc.)
</primary_objective>
```

## Explanation

### Purpose

`<primary_objective>` states the task and the expected result. Instead of asking for a free-form assessment, it turns each decision cycle into a choice among three predefined actions plus, when scaling is needed, the name of the target component, so that every response can be acted on directly by the downstream components.

### Design rationale and purpose

The opening line asks the model to base its decision on the resource usage in "the additional information provided", that is, the data supplied later in the prompt, in particular the telemetry inserted into [`<analysis_data>`](06_analysis_data.md) (block 6). It also states explicitly what we expect the response to contain:

#### 1. Whether to scale (line 22)

Because the components are containerized, the model is asked to choose one of three actions:

- **Scale Out** — add replicas of the component;
- **Scale In** — remove replicas of the component;
- **Maintain** — leave the deployment unchanged.

In the system, the Executor carries out Scale Out by increasing and Scale In by decreasing the replica count of the component, never going below one replica. Maintain is an action in its own right, so leaving the deployment unchanged is an explicit answer rather than the absence of one.

#### 2. Which component (line 23)

If scaling is recommended, the model also names the component to scale. The components in parentheses, bono, sprout, homestead and homer, are the four core components examined in the paper's evaluation. The list ends with "etc.", so it is not exhaustive; when the components under evaluation change, users should update this part of the prompt as well. When the decision is Maintain, no component is named and `<target>` stays empty ([block 8](08_valid_examples.md), Example 2).

---

← [02 `<system_role>`](02_system_role.md) · [Back to README](../README.md) · [04 `<applications_domain_knowledge>`](04_applications_domain_knowledge.md) →
