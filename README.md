# clarify-intent

A Claude skill that detects ambiguous user instructions (with or without an attached file) and asks what the user actually means before executing, so the output isn't based on guesses or hallucination.

## How it works

1. Detect whether the user's instruction is ambiguous (too generic/unspecific).
2. If ambiguous, ask 5-7 short clarifying questions (purpose, focus, output, scope, etc.).
3. Once answered, execute the task immediately without asking for confirmation again.
4. If the instruction is already specific and clear, this skill stays inactive — the task runs directly.

## Installation

Copy the `clarify-intent/` folder into your Claude skills directory, or import the `.skill` file through Claude.ai / Claude Code.

## License

MIT
