# Chip Software AI Knowledge Base

## Goal

Build a personal AI-assisted workflow for reading, understanding, running, and summarizing public chip software projects.

## Current Focus

- Kernel module and device driver basics
- KMD/UMD architecture concepts
- Operator libraries and inference runtime basics
- AI-assisted code reading, build debugging, and note-taking

## First Project Set

| Priority | Project | Area | Local Run Target | Status |
|---|---|---|---|---|
| P0 | sysprog21/lkmpg | Kernel module learning | Read first, optional VM run | Pending |
| P0 | d0u9/Linux-Device-Driver | Driver examples | Read first, optional VM run | Pending |
| P0 | ggml-org/ggml | Tensor/operator runtime | Build examples locally | Pending |
| P0 | ggml-org/llama.cpp | Local inference | Build and run small model | Pending |
| P1 | microsoft/onnxruntime | Inference runtime | Read architecture, optional build later | Pending |

## Weekly Rhythm

1. Pick one project or subsystem.
2. Read README and build files.
3. Ask AI to produce a code map.
4. Verify AI output against files.
5. Run the smallest local experiment if feasible.
6. Write notes, open questions, and next reading path.

## Key Files

- `01-project-index/initial-projects.md`
- `06-ai-workflows/prompt-library.md`
- `06-ai-workflows/project-reading-template.md`
- `07-experiment-logs/experiment-log-template.md`
- `08-glossary/chip-software-glossary.md`
