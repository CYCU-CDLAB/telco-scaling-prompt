# `<applications_domain_knowledge>` Block

- **Paper:** Section 3.3.4
- **Template:** [`prompt/prompt_template.txt`, lines 26–43](../prompt/prompt_template.txt#L26-L43)

## Prompt text

```text
<applications_domain_knowledge>
In a containerized Clearwater-Docker telecom application:
- Existing calls in containers CANNOT transfer to new pods after the scale out
- NEW incoming calls WILL be distributed to new pods
- Scale out effectiveness = Observing changes in hardware utilization trends

***Network Traffic Considerations***:
- bono (SIP Edge Proxy): Heavy inbound/outbound SIP traffic
- sprout (Application Server): Core call processing traffic
- homer (HSS): Database queries with moderate traffic
- homestead (Authentication): Authentication requests with light traffic

***Clearwater components WARM-UP PERIOD CRITICAL CONSIDERATION***:
- Clearwater components have throttling during warm-up when starting new pods
- AVOID premature scale-out when utilization is still manageable
- Scale-out when approaching ACTUAL resource limits to prevent system failure
- Balance: STRONGLY prevent unnecessary scaling while ensuring system stability
</applications_domain_knowledge>
```

## Explanation

### Purpose

`<applications_domain_knowledge>` supplies the application-specific knowledge that a general-purpose LLM lacks. We designed this block because, early in the research, we found that the LLM did not understand the detailed characteristics of the application. This could lead the LLM to make scaling decisions that did not match our expectations, which runs counter to our purpose of using an LLM as the decision maker. We therefore added this block to provide a certain amount of background knowledge.

It is the block most closely tied to Clearwater-Docker, so it is also the main block to rewrite when the template is applied to another application. The content below is background knowledge written for Clearwater-Docker. If you are also working on related research, you are welcome to refer to it; if not, you can skip it.

### Design rationale and purpose

The block describes three characteristics of Clearwater-Docker that affect how the monitoring data should be interpreted.

#### 1. Call handling after scaling (lines 27–30)

Calls in Clearwater-Docker are stateful: calls already in progress stay on their original pods, and only new calls are distributed to new pods. Utilization therefore does not drop right after a Scale Out, so the model is told to judge the effect of scaling by the change in utilization trends. For an application that redistributes existing load immediately after scaling, these lines should be rewritten accordingly.

#### 2. Network traffic of each component (lines 32–36)

This part gives a qualitative traffic profile of each core component, so that the model can judge whether a component's network usage is normal for its role. The labels in parentheses are shorthand; in the [Clearwater documentation](https://clearwater.readthedocs.io/en/latest/Clearwater_Architecture.html), Homestead is described as the HSS cache and Homer as the XDMS.

#### 3. Newly started pods (lines 38–42)

Newly started pods take time to reach full load balancing with the existing ones (see Section 4.2.4 of the paper). This part therefore tells the model not to scale out repeatedly too early, especially right after a Scale Out has just been completed, and to scale out only when resources approach their actual limits.

---

← [03 `<primary_objective>`](03_primary_objective.md) · [Back to README](../README.md) · [05 `<scaling_decision_framework>`](05_scaling_decision_framework.md) →
