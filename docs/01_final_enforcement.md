# `<<<FINAL_ENFORCEMENT>>>` Block

- **Paper:** Section 3.3.1
- **Template:** [`prompt/prompt_template.txt`, lines 1–13](../prompt/prompt_template.txt#L1-L13)

## Prompt text

```text
<<<FINAL_ENFORCEMENT>>>
***CRITICAL REMINDER***:
1. Analyze the data silently (do not write analysis)
2. PRIORITY ORDER: Avoiding unnecessary scaling > System stability > Resource efficiency
3. Scale Out ONLY when approaching ACTUAL resource exhaustion
4. Scale In when resources consistently and significantly underutilized over time
5. Maintain when utilization patterns are manageable with current capacity
6. Output ONLY the two XML tags - nothing else

YOUR ENTIRE RESPONSE MUST BE EXACTLY:
<decision>[your choice]</decision>
<target>[component or empty]</target>
<<<FINAL_ENFORCEMENT>>>
```

## Explanation

### Purpose

`<<<FINAL_ENFORCEMENT>>>` opens the prompt. It lists the constraints that the model must not violate before any role, domain knowledge or monitoring data is given, so these constraints are the first thing the model reads. They express the operational boundaries that the service provider sets for every scaling decision: the model does not write out its reasoning, follows a conservative priority order that guards against redundant scaling, and answers in a fixed two-tag format that downstream components can parse.

### Design rationale and purpose

Six numbered rules follow the `***CRITICAL REMINDER***` heading.

- **Rules 1 and 6 — silent analysis and tag-only output (lines 3 and 8).** Both rules exist so that the MAPE-K components can obtain the decision accurately. The model analyzes the data without writing out its analysis and replies with nothing but the two XML tags, so the decision can be read directly from the response without separating it from explanatory text.
- **Rule 2 — priority order (line 4).** The order is designed around the characteristics of Clearwater-Docker: newly scaled instances take time to reach full load balancing with the existing ones. This behavior is explained in the experimental section of the paper (Section 4.2.4). Users can adjust the order flexibly to suit the characteristics of their own applications.
- **Rules 3–5 — one condition per action (lines 5–7).** These conditions are likewise shaped by the application's characteristics, so they are not discussed further here. Note the qualifiers *ONLY*, *ACTUAL*, *consistently and significantly* and *over time*: they are used to keep the model from overreacting to short-lived fluctuations.

### Required response (lines 10–12)

The block closes with the exact shape of the response: a `<decision>` tag holding the chosen action and a `<target>` tag holding the component to scale, left empty when no component is scaled (see Example 2 in [block 8](08_valid_examples.md)). These two tags form the structured decision that the Analyzer forwards to the Planner.

---

[Back to README](../README.md) · [02 `<system_role>`](02_system_role.md) →
