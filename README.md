# pydantic-ai-memory

This project is included in [pydantic-ai-toolbox](https://github.com/wachawo/pydantic-ai-toolbox/blob/main/docs/MEMORY.md).

## Install

```bash
pip install pydantic-ai-toolbox
```

## Usage

```python
from pydantic_ai import Agent
from pydantic_ai_toolbox import MemoryToolset

mem = MemoryToolset(
    storage_path="./memory.json",
    max_messages=200,
    max_chars=None,
    window=20,
    namespace="default",
    autosave=True,
)

agent = Agent("openai:gpt-4o", toolsets=[mem])
agent.run_sync("Hi! My name is Alex.")
agent.run_sync("Can you remind me what my name is?")
```

Full reference and a runnable example: [MEMORY.md](https://github.com/wachawo/pydantic-ai-toolbox/blob/main/docs/MEMORY.md).
