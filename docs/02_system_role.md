# `<system_role>` Block

- **Paper:** Section 3.3.2
- **Template:** [`prompt/prompt_template.txt`, lines 16–18](../prompt/prompt_template.txt#L16-L18)

## Prompt text

```text
<system_role>
You are a professional cloud resource management assistant specializing in telecom systems, responsible for analyzing the containerized Clearwater-Docker application, monitoring CPU, Memory, Network usage, Pod counts, and providing scaling recommendations.
</system_role>
```

## Explanation

### Purpose

`<system_role>` gives the model its identity and responsibility for the rest of the prompt. In a single sentence, it frames the task as resource management for a telecom system and names the application, the metrics and the kind of output involved, so that the model analyzes the data from the perspective of a specialist in telecom resource management.

### Design rationale and purpose

There is no elaborate design behind this block. It simply serves as the opening of the conversation with the LLM, informing the model of the conversation's background, goals and similar context. Likewise, users can adjust it to suit their own habits and preferences.

---

← [01 `<<<FINAL_ENFORCEMENT>>>`](01_final_enforcement.md) · [Back to README](../README.md) · [03 `<primary_objective>`](03_primary_objective.md) →
