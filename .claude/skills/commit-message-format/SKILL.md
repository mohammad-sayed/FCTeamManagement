---
name: commit-message-format
description: Use when writing, drafting or reviewing a git commit message, so it follows the title / Reasoning / Resolution format.
---

# Commit Message Format

Use the following format, keeping a blank line between the title and each included section:

```text
<title>

**Reasoning**
<Explain the cause behind the change or provide background on the issue it resolves.>

**Resolution**
<Explain how the problem is resolved without listing implementation details.>
```

- The title is mandatory and should be short and imperative.
- Reasoning is optional; include it when useful context explains why the change is needed.
- Resolution is optional; include it when useful to describe the outcome or approach.
- Omit optional sections when they add no useful information, and replace the placeholders with actual content.

## Example

```text
Show captain change on the squad screen

**Reasoning**
Players who opened an older notification still saw the previous captain, so they asked the coach again.

**Resolution**
The squad screen now always reflects the latest published decision and highlights what changed since the player last viewed it.
```

If the environment requires extra trailer lines (for example a Co-Authored-By line), add them after the last section, separated by a blank line.
