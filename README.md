# LLMOps Assignment 1: PromptOps

A small issue-analysis application using the instructor-selected sshleifer/tiny-gpt2 causal language model.

## Setup and validation

Use Python 3.11 and a virtual environment, then run:

```bash
make install
make lint
make test
make check
make run
python -c 'from src.app import analyze_issue; print(analyze_issue("The application returns HTTP 503 errors under heavy traffic.", "v2"))'
```

Use v1, v2 or v3 to select a prompt style. Invalid versions and empty issues raise ValueError. Model/tokenizer loading is lazy and cached. Unit tests mock inference; GitHub Actions also runs all three styles with the actual model and saves prompt-results.json as an artifact.

Dependencies are pinned so the legacy tiny-gpt2 checkpoint remains compatible with the training stack used in the other labs.

## Prompt Evaluation

- **V1 (direct instruction):** A concise request to analyze the issue and suggest a fix. It leaves the response format and diagnostic depth unspecified.
- **V2 (role and context):** Adds a senior software engineer role and explicitly asks for likely causes, checks and a safe fix.
- **V3 (structured response):** Requests Summary, Likely Causes, Investigation Steps and Recommended Fix. Its requested format is easiest for a human to scan and compare.

[Real-model comparison and validation](https://github.com/Avril131/llmops-lab03/actions/runs/50167251692)

The real-model comparison completed successfully for all three styles. The tiny model is a pipeline demonstration, not a reliable instruction-following incident analyst. A requested role or format does not guarantee that its output follows the instructions. V3 has the clearest requested structure, but this experiment does not establish superior diagnostic accuracy. Review the saved raw outputs instead of treating the prompt text itself as evidence of model quality.

A stronger evaluation would use multiple held-out issues and score factual correctness, actionability, formatting and unsafe recommendations, while holding model and generation settings fixed.

## AI assistance

ChatGPT/Codex assisted with implementation and debugging. Ruff and all seven unit tests pass, and real-model generation is checked in GitHub Actions.
