# Technical AI Safety

Technical notes, paper breakdowns, and code experiments exploring AI alignment, mechanistic interpretability, and model evaluations, with a focus on how they apply to code-generating models.

## Notes

See the [notes index](notes/README.md) for all note sets.

## Experiments

See the [experiments index](experiments/README.md) for planned and completed experiments.

## Repository Structure (Planned)

```text
technical-ai-safety/
├── README.md
├── LICENSE
├── docs/
│   ├── template-notes.md                 # template for a unit's notes.md
│   └── template-experiment.md            # template for an experiment README
├── notes/
│   ├── README.md                         # index of all note sets
│   └── bluedot-technical-ai-safety/
│       ├── README.md                     # course overview, dates, links to related experiments
│       ├── 01-technical-challenge/
│       │   ├── notes.md
│       │   ├── reward-misspecification.md # outer alignment failure, applied to code
│       │   ├── goal-misgeneralization.md  # inner alignment failure, applied to code
│       │   └── saints-sycophants-schemers.md # what a trained model might want, applied to code
│       ├── 02-training-safer-models/
│       │   ├── notes.md
│       │   ├── rlhf-python-pep-assistant.md # RLHF's three stages, applied to a Python coding assistant
│       │   ├── rlhf-diagram.png           # RLHF pipeline: base model to released assistant
│       │   └── aws-ML-14874_image001.jpg  # AWS RLHF overview diagram
│       ├── 03-detecting-danger/
│       │   ├── notes.md
│       │   ├── notes-anthropic-vs-google.md # Anthropic RSP vs Google Frontier Safety Framework, summarized with gpt-oss-20b
│       │   ├── how-a-model-learns-blackmail.md # how each training stage could contribute to blackmail
│       │   └── running-models-locally-with-jan.md # memory, context sizing and safe Hugging Face picks for local models
│       ├── 04-understanding-ai/
│       │   └── notes.md
│       ├── 05-minimising-harm/
│       │   └── notes.md
│       └── 06-start-contributing/
│           ├── notes.md
│           └── one-pager.md
├── experiments/
│   ├── README.md                         # index: status, source, links to external repos
│   └── experiment-1-named/
│       ├── README.md                     # what I ran, what broke, what I changed
│       ├── code.py
│       └── results/
├── pyproject.toml
└── uv.lock
```
