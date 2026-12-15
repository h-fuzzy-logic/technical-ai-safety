## From Internet Text to Released Assistant: How an LLM Is Built 

```mermaid 
flowchart TD
    D1["Internet-scale text"]:::input --> P1
    P1(["Pretraining<br/><small>Predict the next token</small>"]):::process --> M1
    D2["Prompt + response pairs"]:::input --> P2
    M1["Base model<br/><small>e.g. gemma-2b, OLMo 2</small>"]:::model -->|keeps LM head| P2
    M1 -.-> Q1["Model that only continues text <br/> <small>(may be available on HuggingFace)<br/></small>"]:::copy
    M1 -.->|copy, scalar head| PRM

    P2(["Instruction tuning (SFT)<br/><small>Learn the assistant format</small>"]):::process --> M2
    M2["SFT model<br/><small>Usually kept internal</small>"]:::model --> P3

    D3["Human comparisons"]:::input --> PRM
    PRM(["Reward model training<br/><small>Learn to score responses</small>"]):::process --> RM
    RM["Reward model<br/><small>Predicts preferences, PPO only</small>"]:::helper --> P3
    P3(["RLHF (PPO or DPO)<br/><small>Optimize for human preferences</small>"]):::process --> M3
    M3["Post-trained model<br/><small>Release candidate</small>"]:::model --> P4

    P4(["Safety and release prep<br/><small>Test, red-team, refine</small>"]):::process --> M4
    P4 -.->|findings| P3
    M4["Released model<br/><small>e.g. gemma-2b-it, Gemini, GPT, Claude Opus 5.5</small>"]:::released
    M4 -.-> Q2["Model that follows instructions, chats. <br/> <small>(may be available on HuggingFace)<br/></small>"]:::copy

    classDef process fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef model fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef helper fill:#E1F5EE,stroke:#0F6E56,color:#085041
    classDef released fill:#F1EFE8,stroke:#2C2C2A,color:#2C2C2A,stroke-width:3px
    classDef copy fill:#FFFFFF,stroke:#888780,color:#444441,stroke-dasharray:4 3
    classDef input fill:none,stroke:none,color:#5F5E5A
```

### Legend
```mermaid
flowchart LR
    L1(["Process"]):::process ~~~ L2["Model"]:::model ~~~ L3["Released model"]:::released ~~~ L6["Helper model (training only)"]:::helper ~~~ L4["Third-party copy"]:::copy ~~~ L5["Training data"]:::input

    E1[" "]:::input -->|feeds into| E2[" "]:::input
    E3[" "]:::input -.->|copy or feedback loop| E4[" "]:::input

    classDef process fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef model fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef helper fill:#E1F5EE,stroke:#0F6E56,color:#085041
    classDef released fill:#F1EFE8,stroke:#2C2C2A,color:#2C2C2A,stroke-width:3px
    classDef copy fill:#FFFFFF,stroke:#888780,color:#444441,stroke-dasharray:4 3
    classDef input fill:none,stroke:none,color:#5F5E5A
```

#### Alternate titles for the diagram
- The LLM Training Pipeline, from Pretraining to Release 
- One Base Model, Two Branches: How Assistants and Reward Models Are Made 
- What Happens Between gemma-2b and gemma-2b-it 
- Pretraining, Post-Training, and Release: The Life of an LLM 