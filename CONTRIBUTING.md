# Contributing

Thanks for your interest in contributing! Here's how you can help.

## Ways to Contribute

- **Add a notebook** — Cover a new prompt engineering technique (e.g., chain-of-thought, few-shot, role prompting).
- **Improve existing labs** — Better examples, clearer explanations, or additional exercises.
- **Fix bugs** — Typos, broken code cells, or incorrect outputs.
- **Documentation** — Improve the README, add translations, or expand setup guides.

## Guidelines

1. **Fork** the repository and create a feature branch from `main`.
2. **Follow the naming convention** for notebooks: `NN-topic-name.ipynb` (e.g., `07-chain-of-thought.ipynb`).
3. **Keep notebooks self-contained** — each notebook should include the setup cell with `get_completion()`.
4. **Test locally** — ensure all cells run without errors with `ollama serve` and `qwen3:0.6b`.
5. **Submit a pull request** with a clear description of your changes.

## Code Style

- Use clear, descriptive variable names.
- Add markdown cells to explain each concept before the code cell.
- Keep prompts readable with triple-quoted strings.

## Reporting Issues

Open an issue with a clear title and description. Include your OS, Python version, and Ollama version if reporting a bug.
