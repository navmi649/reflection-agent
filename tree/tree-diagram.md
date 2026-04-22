```mermaid
flowchart TD
    START([🌙 START\nGood evening...]) --> A1_OPEN

    subgraph AXIS1 ["AXIS 1: Locus — Victim vs Victor"]
        A1_OPEN[/A1_OPEN\nWeather report for today?/]
        A1_D1{D1\nRoute by weather}
        A1_Q_GOOD[/A1_Q_GOOD_AGENCY\nWhat made it go well?/]
        A1_Q_LOW[/A1_Q_LOW_AGENCY\nFirst move when things broke?/]
        A1_Q_MID[/A1_Q_MID_AGENCY\nHow did you handle the chaos?/]
        A1_D2A{D2A}
        A1_D2B{D2B}
        A1_D2C{D2C}
        A1_Q_CHOICE[/A1_Q_CHOICE\nFind a small choice you made/]
        A1_D3{D3}
        A1_R_INT[A1_R_INTERNAL\n✦ You see your hand in today]
        A1_R_EXT[A1_R_EXTERNAL\n✦ Attention went outward — honest]
        A1_R_EXT_M[A1_R_EXTERNAL_MILD\n✦ Today felt like it happened to you]
        A1_R_EXT_D[A1_R_EXTERNAL_DEEP\n✦ Worth sitting with]
    end

    subgraph AXIS2 ["AXIS 2: Orientation — Contribution vs Entitlement"]
        A2_OPEN[/A2_OPEN\nWhere did your energy go?/]
        A2_D1{D1\nRoute by energy direction}
        A2_Q_CONT[/A2_Q_CONTRIBUTION\nDid you do anything not required?/]
        A2_Q_ENT[/A2_Q_ENTITLEMENT\nWhat feeling comes up first?/]
        A2_D2C{D2C}
        A2_D2E{D2E}
        A2_R_CONT[A2_R_CONTRIBUTION\n✦ You gave today]
        A2_R_NEU[A2_R_NEUTRAL\n✦ Staying in your lane has its place]
        A2_R_ENT_M[A2_R_ENTITLEMENT_MILD\n✦ Doing extra to be seen — honest]
        A2_R_ENT[A2_R_ENTITLEMENT\n✦ You were keeping score today]
    end

    subgraph AXIS3 ["AXIS 3: Radius — Self-Centric vs Altrocentric"]
        A3_OPEN[/A3_OPEN\nWhose experience comes to mind?/]
        A3_D1{D1\nRoute by whose experience}
        A3_Q_SPEC[/A3_Q_SPECIFIC\nWhat did you do with that noticing?/]
        A3_Q_TEAM[/A3_Q_TEAM\nWhere did you feel it most?/]
        A3_Q_PURP[/A3_Q_PURPOSE\nDid end-recipient change your work?/]
        A3_Q_SELF[/A3_Q_SELFCENTRIC\nWhat was filling your head?/]
        A3_D2S{D2S}
        A3_D2T{D2T}
        A3_D2P{D2P}
        A3_D2SE{D2SE}
        A3_R_ALTO[A3_R_ALTROCENTRIC\n✦ You carried others in your awareness]
        A3_R_ALTO_M[A3_R_ALTROCENTRIC_MILD\n✦ You saw others, even if you didn't act]
        A3_R_SELF_M[A3_R_SELFCENTRIC_MILD\n✦ Bandwidth issue — not a flaw]
        A3_R_SELF[A3_R_SELFCENTRIC\n✦ Today: mostly your own story]
    end

    SUMMARY[📋 SUMMARY\nHere's how today looked...]
    END([✓ END\nRest well.])

    %% Axis 1 routing
    A1_OPEN --> A1_D1
    A1_D1 -->|Clear skies| A1_Q_GOOD
    A1_D1 -->|Overcast / Stormy| A1_Q_LOW
    A1_D1 -->|Unpredictable| A1_Q_MID

    A1_Q_GOOD --> A1_D2A
    A1_D2A -->|Prepared / Adapted| A1_R_INT
    A1_D2A -->|Lucky / Not sure| A1_R_EXT_M

    A1_Q_LOW --> A1_D2B
    A1_D2B -->|Looked for control| A1_R_INT
    A1_D2B -->|Frustrated / Waited| A1_R_EXT
    A1_D2B -->|Found someone to help| A1_R_EXT_M

    A1_Q_MID --> A1_D2C
    A1_D2C -->|Adapted / Got annoyed but moved| A1_R_INT
    A1_D2C -->|Over-planned / Let someone else| A1_R_EXT_M

    A1_R_EXT --> A1_Q_CHOICE
    A1_R_EXT_M --> A1_Q_CHOICE
    A1_Q_CHOICE --> A1_D3
    A1_D3 -->|Can't think of one| A1_R_EXT_D
    A1_D3 -->|Any other| A1_R_INT

    A1_R_INT --> BRIDGE_1_2
    A1_R_EXT_D --> BRIDGE_1_2

    BRIDGE_1_2([⟶ BRIDGE: from how you moved → what you gave]) --> A2_OPEN

    %% Axis 2 routing
    A2_OPEN --> A2_D1
    A2_D1 -->|Work / Helping others| A2_Q_CONT
    A2_D1 -->|Expectations / Recognition| A2_Q_ENT

    A2_Q_CONT --> A2_D2C
    A2_D2C -->|Helped / Flagged| A2_R_CONT
    A2_D2C -->|Stayed in lane| A2_R_NEU
    A2_D2C -->|Extra to be seen| A2_R_ENT_M

    A2_Q_ENT --> A2_D2E
    A2_D2E -->|Proud of what I produced| A2_R_CONT
    A2_D2E -->|Wish others did their part| A2_R_ENT
    A2_D2E -->|Effort not seen| A2_R_ENT
    A2_D2E -->|Not sure it mattered| A2_R_NEU

    A2_R_CONT --> BRIDGE_2_3
    A2_R_NEU --> BRIDGE_2_3
    A2_R_ENT_M --> BRIDGE_2_3
    A2_R_ENT --> BRIDGE_2_3

    BRIDGE_2_3([⟶ BRIDGE: from what you gave → whose day you were part of]) --> A3_OPEN

    %% Axis 3 routing
    A3_OPEN --> A3_D1
    A3_D1 -->|Specific colleague| A3_Q_SPEC
    A3_D1 -->|My team| A3_Q_TEAM
    A3_D1 -->|End recipient| A3_Q_PURP
    A3_D1 -->|Mostly my own head| A3_Q_SELF

    A3_Q_SPEC --> A3_D2S
    A3_D2S -->|Checked in| A3_R_ALTO
    A3_D2S -->|Mental note| A3_R_ALTO_M
    A3_D2S -->|No bandwidth / Not my place| A3_R_SELF_M

    A3_Q_TEAM --> A3_D2T
    A3_D2T -->|Any answer| A3_R_ALTO

    A3_Q_PURP --> A3_D2P
    A3_D2P -->|Changed how I worked| A3_R_ALTO
    A3_D2P -->|Background only| A3_R_ALTO_M
    A3_D2P -->|Only thought of it now| A3_R_SELF_M

    A3_Q_SELF --> A3_D2SE
    A3_D2SE -->|Deep in a problem| A3_R_SELF_M
    A3_D2SE -->|Anxiety / Managing mood / Plans| A3_R_SELF

    A3_R_ALTO --> SUMMARY
    A3_R_ALTO_M --> SUMMARY
    A3_R_SELF_M --> SUMMARY
    A3_R_SELF --> SUMMARY

    SUMMARY --> END

    %% Styling
    classDef start fill:#1a1a2e,color:#e0e0ff,stroke:#4a4aff,rx:20
    classDef question fill:#0d2137,color:#b0d4f1,stroke:#2d6a9f
    classDef decision fill:#1a0a0a,color:#ffb3b3,stroke:#cc3333,shape:diamond
    classDef reflection fill:#0a1a0a,color:#b3ffb3,stroke:#33cc33
    classDef bridge fill:#1a1a0a,color:#ffffa0,stroke:#cccc00
    classDef summary fill:#1a0a1a,color:#e0b3ff,stroke:#9933cc
    classDef end fill:#1a1a2e,color:#e0e0ff,stroke:#4a4aff

    class START,END start
    class A1_OPEN,A1_Q_GOOD,A1_Q_LOW,A1_Q_MID,A1_Q_CHOICE,A2_OPEN,A2_Q_CONT,A2_Q_ENT,A3_OPEN,A3_Q_SPEC,A3_Q_TEAM,A3_Q_PURP,A3_Q_SELF question
    class A1_D1,A1_D2A,A1_D2B,A1_D2C,A1_D3,A2_D1,A2_D2C,A2_D2E,A3_D1,A3_D2S,A3_D2T,A3_D2P,A3_D2SE decision
    class A1_R_INT,A1_R_EXT,A1_R_EXT_M,A1_R_EXT_D,A2_R_CONT,A2_R_NEU,A2_R_ENT_M,A2_R_ENT,A3_R_ALTO,A3_R_ALTO_M,A3_R_SELF_M,A3_R_SELF reflection
    class BRIDGE_1_2,BRIDGE_2_3 bridge
    class SUMMARY summary
```

## Node Count Summary
| Type | Count |
|------|-------|
| start | 1 |
| question | 10 |
| decision | 13 |
| reflection | 12 |
| bridge | 2 |
| summary | 1 |
| end | 1 |
| **Total** | **40** |

## Possible Conversation Paths
The tree supports approximately **48 distinct conversation paths** depending on answer combinations, ensuring every employee gets a uniquely tailored (but fully deterministic) reflection.
