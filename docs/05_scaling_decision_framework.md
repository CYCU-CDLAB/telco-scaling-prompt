# `<scaling_decision_framework>` Block

- **Paper:** Section 3.3.5
- **Template:** [`prompt/prompt_template.txt`, lines 45–52](../prompt/prompt_template.txt#L45-L52)

## Prompt text

```text
<scaling_decision_framework>
***PRIORITY 100 - CONSERVATIVE SCALING GUIDELINES (MUST FOLLOW)***:
- Maintain generous operational headroom → systems with manageable load stay unchanged
- Scale Out when resources show signs of approaching exhaustion
- Temporary spikes and moderate increases do NOT justify scaling
- Multiple pods with low utilization over time → consider reducing pod count
- Pod-level analysis: Consider individual pod performance and distribution patterns
</scaling_decision_framework>
```

## Explanation

### Purpose

`<scaling_decision_framework>` provides the general decision criteria for turning the monitoring data into one of the three actions. Where [block 4](04_applications_domain_knowledge.md) describes how the application behaves, this block states how to decide. It is also the block where users can add their own operational rules to fit their requirements.

### Design rationale and purpose

`<scaling_decision_framework>` can be regarded as an extension of [`<applications_domain_knowledge>`](04_applications_domain_knowledge.md), but it focuses on scaling behavior. We therefore do not go into further detail on this block; users should adjust it to suit their own application scenarios.

---

← [04 `<applications_domain_knowledge>`](04_applications_domain_knowledge.md) · [Back to README](../README.md) · [06 `<analysis_data>`](06_analysis_data.md) →
