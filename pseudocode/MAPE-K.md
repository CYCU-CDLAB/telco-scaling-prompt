# MAPE-K Pseudocode

This document describes, in pseudocode, the MAPE-K components that drive the prompt-based scaling decisions in the paper. It follows the structure of the implementation but leaves out implementation details such as library calls, logging, file output and error handling.

## Overview

```mermaid
flowchart LR
    subgraph FOG["Each fog cluster"]
        MON["Monitor"] --> PRX["Proxy"]
    end
    subgraph CLOUD["Cloud cluster (master node)"]
        ANA["Analyzer"] --> PLA["Planner"] --> EXE["Executor"]
        ANA <--> VDB[("Vector store")]
        ANA <--> LLM["LLM"]
    end
    PRX --> ANA
    EXE -- "adjust replicas" --> FOG
```

Each fog cluster reports its metrics periodically, and every report triggers one decision cycle in the Analyzer. The decision is passed to the Planner, which chooses the target cluster for scaling actions, and then to the Executor, which changes the replica count. The Monitor observes the effect in the following cycles, which closes the loop.

## Monitor (each fog node)

```text
EVERY monitoring interval DO
    report ← COLLECT()
    IF report ≠ NULL THEN
        send report to the Proxy of this fog cluster
    END IF
END EVERY

FUNCTION COLLECT()
    pod_counts ← {} ; pods ← ∅
    FOR EACH target component c DO
        R ← running pods of c
        pod_counts[c] ← |R|
        pods ← pods ∪ R
    END FOR
    IF pods = ∅ THEN RETURN NULL
    FOR EACH pod p IN pods DO
        cpu[p] ← CPU usage of the application containers of p,
                 in cores and as a percentage of the CPU limit
        mem[p] ← memory usage of the application containers of p, in MB
    END FOR
    net ← NETWORK_RATES(pods)
    RETURN {cluster_id, timestamp, cpu, mem, net, pod_counts}
END FUNCTION

FUNCTION NETWORK_RATES(pods)
    C ← cumulative received and transmitted bytes of each pod in pods
    IF no previous sample exists THEN
        prev ← C
        RETURN {}
    END IF
    Δt ← time elapsed since prev was taken
    FOR EACH pod p IN pods DO
        rx[p] ← max(0, C.received[p] − prev.received[p]) / Δt, in MB/min
        tx[p] ← max(0, C.transmitted[p] − prev.transmitted[p]) / Δt, in MB/min
    END FOR
    prev ← C
    RETURN {rx, tx}
END FUNCTION
```

The Monitor also returns the result of `COLLECT()` on request, which provides the real-time query interface.

## Proxy (each fog cluster)

```text
ON RECEIVE report FROM a Monitor DO
    acknowledge the Monitor immediately
    forward report to the Analyzer asynchronously
END ON
```

The Proxy relays reports from the fog cluster to the Analyzer, so the Monitor does not wait for the decision cycle to finish.

## Analyzer (cloud master node)

```text
STATE  H                         ▷ vector store of past reports and their decisions
       last_out[k][c]            ▷ time of the last Scale Out of component c in cluster k
       last_in[k][c]             ▷ time of the last Scale In of component c in cluster k

ON RECEIVE report FROM a Proxy DO
    IF report lacks cluster_id, timestamp, cpu, mem or pod_counts THEN
        reject report
    ELSE
        DECIDE(report)
    END IF
END ON

PROCEDURE DECIDE(report)
    k ← report.cluster_id

    ▷ Retrieval: the most recent records of the same cluster
    R ← the most recent records in H with cluster_id = k, newest first
    hist ← FORMAT_HISTORY(R)
    sh ← last_out[k] and last_in[k] of every component, as text

    ▷ Prompt construction
    P ← PROMPT_TEMPLATE with its placeholders filled from hist, sh and k
    Q ← JOIN_LINES("USER:", P, "Timestamp: " + report.timestamp, INSTRUCTION, "ASSISTANT:")
                                                       ▷ INSTRUCTION: a short line asking for a scaling recommendation

    ▷ Decision
    y ← LLM(Q)
    d ← content of <decision>…</decision> in y
    t ← content of <target>…</target> in y            ▷ empty if absent

    ▷ Knowledge update and hand-over
    STORE(H, report, d, t)
    IF d ∈ {Scale Out, Scale In} AND t ≠ empty THEN
        send (t, d, k) to the Planner
        IF d = Scale Out THEN last_out[k][t] ← now ELSE last_in[k][t] ← now
    ELSE
        send (none, Maintain, k) to the Planner        ▷ also used when no valid decision is found
    END IF
END PROCEDURE

PROCEDURE STORE(H, report, d, t)
    s ← text summary of report: for every pod its component, the component's pod count
        and the pod's CPU, memory and network values, followed by d and t
    e ← embedding of s
    add (e, s) to H with metadata {cluster_id, timestamp, structured report, d, t}
END PROCEDURE

FUNCTION FORMAT_HISTORY(R)
    FOR EACH record r IN R, numbered i = 1, 2, … DO
        header ← "Historical record i – r.timestamp", plus r's decision and target if present
        FOR EACH component c IN r DO
            list c with its pod count, then every pod of c with its value
        END FOR
    END FOR
    RETURN four texts (CPU, memory, network, pod counts) that fill the four historical placeholders
END FUNCTION
```

## Planner (cloud master node)

```text
ON RECEIVE (c, a, k) FROM the Analyzer DO             ▷ component, action, reporting cluster
    IF a = Maintain THEN
        forward (c, a, k) to the Executor
        RETURN
    END IF
    FOR EACH fog cluster f DO                          ▷ real-time resource metrics
        M[f] ← CPU utilization, memory utilization and current Pod distribution of f
    END FOR
    f* ← SELECT_LOCATION(c, a, k, M)
    s ← configuration scheme of c for cluster f*
    send the plan (c, a, f*, s) to the Executor
END ON

FUNCTION SELECT_LOCATION(c, a, k, M)
    ▷ deployment guidelines for Clearwater-Docker
    candidates ← fog clusters in which action a on component c complies with the guidelines
    RETURN the candidate that is optimal according to the guidelines, given the current metrics M
END FUNCTION
```

## Executor (cloud master node)

```text
ON RECEIVE plan (c, a, f, s) FROM the Planner DO
    IF a ∉ {Scale Out, Scale In, Maintain} THEN reject
    IF a = Maintain THEN RETURN                         ▷ nothing to change
    IF a = Scale Out THEN
        IF c is not deployed in cluster f THEN
            deploy c in cluster f according to the configuration scheme s
        ELSE
            n ← current replica count of c in f
            set the replica count of c in f to n + 1
        END IF
    ELSE                                                ▷ Scale In
        IF c is not deployed in cluster f THEN
            report failure
        ELSE
            n ← current replica count of c in f
            set the replica count of c in f to max(1, n − 1)
        END IF
    END IF
END ON
```
