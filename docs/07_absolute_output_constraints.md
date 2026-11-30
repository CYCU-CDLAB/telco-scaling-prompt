# `<<<ABSOLUTE_OUTPUT_CONSTRAINTS>>>` Block

- **Paper:** Section 3.3.7
- **Template:** [`prompt/prompt_template.txt`, lines 66–81](../prompt/prompt_template.txt#L66-L81)

## Prompt text

```text
<<<ABSOLUTE_OUTPUT_CONSTRAINTS>>>
***FORBIDDEN ACTIONS***:
- DO NOT provide explanations, reasoning, or analysis
- DO NOT include any text outside the required tags
- DO NOT add commentary or justification
- DO NOT use phrases like "because", "since", "however", "given that"
- DO NOT include timestamps, percentages, or data references
***FORBIDDEN ACTIONS***

***MANDATORY OUTPUT FORMAT***:
RESPOND WITH EXACTLY AND ONLY THESE TWO LINES:
<decision>Scale Out|Scale In|Maintain</decision>
<target>component_name_if_scaling_needed</target>

NO OTHER TEXT ALLOWED BEFORE, AFTER, OR BETWEEN THESE TAGS.
<<<ABSOLUTE_OUTPUT_CONSTRAINTS>>>
```

## Explanation

### Purpose

`<<<ABSOLUTE_OUTPUT_CONSTRAINTS>>>` fixes the format of the response so that the MAPE-K components can parse the decision reliably. It restates the output rules of [block 1](01_final_enforcement.md) in stricter, more explicit terms near the end of the prompt.

In other words, this block echoes the [`<<<FINAL_ENFORCEMENT>>>`](01_final_enforcement.md) block: it exists so that the parser can obtain the decision accurately.

### Design rationale and purpose

#### 1. Forbidden actions (lines 67–73)

The list names the kinds of text that must not appear in the response: explanations, commentary, connective phrases such as "because" or "however", and references to timestamps, percentages or data. Naming them explicitly is meant to keep any explanation out of the response, since such text would get in the way of parsing.

#### 2. Mandatory output format (lines 75–80)

The response must consist of exactly two lines: `<decision>`, holding one of the values separated by vertical bars (Scale Out, Scale In or Maintain), and `<target>`, holding the component name when scaling is needed. Line 80 additionally forbids any text before, after or between the two tags. Users who change this format should update blocks [1](01_final_enforcement.md), 7 and [8](08_valid_examples.md) together, along with the code that parses the response.

---

← [06 `<analysis_data>`](06_analysis_data.md) · [Back to README](../README.md) · [08 `<valid_examples>`](08_valid_examples.md) →
