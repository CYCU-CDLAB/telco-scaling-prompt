# `<valid_examples>` Block

- **Paper:** Section 3.3.8
- **Template:** [`prompt/prompt_template.txt`, lines 83–96](../prompt/prompt_template.txt#L83-L96)

## Prompt text

```text
<valid_examples>
CORRECT Example 1:
<decision>Scale Out</decision>
<target>bono</target>

CORRECT Example 2:
<decision>Maintain</decision>
<target></target>

INCORRECT Example (DO NOT DO THIS):
The CPU usage for bono has increased. Based on analysis...
<decision>Scale Out</decision>
<target>bono</target>
</valid_examples>
```

## Explanation

### Purpose

`<valid_examples>` demonstrates the required format with concrete examples, so that the model can see exactly what an acceptable response looks like. Like [block 7](07_absolute_output_constraints.md), it exists so that the MAPE-K components can obtain the decision accurately.

### Design rationale and purpose

The two correct examples cover both shapes a valid response can take: a scaling decision with a target component (Example 1, lines 84–86) and a Maintain decision with an empty `<target>` (Example 2, lines 88–90). The incorrect example (lines 92–95) contains the correct tags but begins with an explanatory sentence; marking it DO NOT DO THIS makes clear that correct tags alone are not enough. If the components under evaluation change, the component name used in the examples should be updated as well.

---

← [07 `<<<ABSOLUTE_OUTPUT_CONSTRAINTS>>>`](07_absolute_output_constraints.md) · [Back to README](../README.md)
