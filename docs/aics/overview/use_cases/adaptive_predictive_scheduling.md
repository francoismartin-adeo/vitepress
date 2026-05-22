# Adaptive Predictive Scheduling

Adaptive Predictive Scheduling is an algorithm that allows us to smooth out the usage of Google AI call tokens. It uses our token-per-second limit to assign a 1-second slot to each job. Each slot can contain multiple jobs

## Job flow

```mermaid
---
config:
  theme: 'light'
---

stateDiagram-v2
    state "Request validation" as validation
    state "Job data processing" as calcul
    state "Job cost processing" as calcul_cout
    state "Delay processing based on tokenCount" as delay_processing
    state "Sleep delay" as wait
    state "Job processing" as play
    state is_delay_done <<Choice>>

    state "Delay = 0" as zero_delay
    state if_oversize <<choice>>
    state exceed_slot_size <<choice>>
    state "Slot iteration" as slot_iteration
    state "Delay += 1" as delay_plus_one
    state "Return Delay" as return_delay
    state "Retrieve delay's slot current token usage: tokenUsage" as token_usage

    [*] --> validation
    validation --> calcul
    calcul --> calcul_cout
    calcul_cout --> delay_processing: tokenCount
    delay_processing --> is_delay_done: delay == 0
    is_delay_done --> wait: no
    is_delay_done --> play: yes
    wait --> play
    play --> [*]

    state delay_processing {
        [*] --> zero_delay : tokenCount
        zero_delay --> if_oversize: tokenCount >= MAX_TOKEN_PER_SECONDS
        if_oversize --> return_delay: true
        if_oversize --> slot_iteration: false
        slot_iteration --> return_delay
        return_delay --> [*]
    }

    state slot_iteration {
        [*] --> token_usage
        token_usage --> exceed_slot_size: tokenCount + tokenUsage > MAX_TOKEN_PER_SECONDS
        exceed_slot_size --> delay_plus_one : true
        exceed_slot_size --> [*] : false
        delay_plus_one --> token_usage
    }

    
```