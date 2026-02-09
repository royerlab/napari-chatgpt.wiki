# Extending Omega with Custom Tools

External Python packages can register new tools for Omega using Python entry points. This allows the community to extend Omega's capabilities without modifying the napari-chatgpt codebase.

---

## Creating a custom tool

### 1. Define your tool class

Your tool must subclass `BaseOmegaTool` from napari-chatgpt:

```python
# my_package/tools.py
from napari_chatgpt.omega_agent.tools.base_omega_tool import BaseOmegaTool


class MyCustomTool(BaseOmegaTool):
    name: str = "MyCustomTool"
    description: str = (
        "Describe what this tool does. This description is shown to the LLM "
        "so it can decide when to use your tool."
    )

    def _run(self, input: str) -> str:
        """Execute the tool with the given input string."""
        # Your tool logic here.
        # You have access to self.viewer (napari Viewer) and
        # self.napari_bridge (for thread-safe viewer operations).
        return "Result of the tool execution"
```

### 2. Register via entry points

In your package's `pyproject.toml`, declare the entry point:

```toml
[project.entry-points."napari_chatgpt.tools"]
my_tool = "my_package.tools:MyCustomTool"
```

The entry point group must be `"napari_chatgpt.tools"`. The name (`my_tool`) can be anything unique.

### 3. Install and use

Install your package in the same environment as napari-chatgpt:

```bash
pip install my-package
```

Omega automatically discovers and loads all registered tools on startup. Your tool will appear in Omega's toolset and the LLM will use it when appropriate based on the tool's `description`.

---

## How discovery works

On startup, Omega calls `importlib.metadata.entry_points(group="napari_chatgpt.tools")` to find all registered tools. For each entry point:

1. The class is loaded via `ep.load()`
2. It is validated as a subclass of `BaseOmegaTool`
3. It is instantiated with the standard tool context (viewer, napari bridge, etc.)
4. It is appended to the agent's tool list

Classes that are not subclasses of `BaseOmegaTool` are skipped with a warning. Errors during loading are logged but do not prevent other tools from loading.

---

## Tool context

When your tool is instantiated, it receives keyword arguments from the tool context:

| Key | Type | Description |
|-----|------|-------------|
| `viewer` | `napari.Viewer` | The napari viewer instance |
| `napari_bridge` | `NapariBridge` | Thread-safe bridge for executing code on the Qt thread |

You can use `self.napari_bridge._execute_in_napari_context(fn)` to safely run code that modifies the viewer from a background thread.

---

## Example: napari-assistant integration

A tool that lists available image processing functions:

```python
from napari_chatgpt.omega_agent.tools.base_omega_tool import BaseOmegaTool


class AssistantFunctionSearchTool(BaseOmegaTool):
    name: str = "AssistantFunctionSearch"
    description: str = (
        "Search for image processing functions available in the "
        "napari-assistant ecosystem by keyword."
    )

    def _run(self, query: str) -> str:
        # Search napari-assistant functions by keyword
        from napari_assistant import get_functions
        matches = [f for f in get_functions() if query.lower() in f.__doc__.lower()]
        if not matches:
            return f"No functions found matching '{query}'"
        return "\n".join(f"- {f.__name__}: {f.__doc__[:80]}" for f in matches)
```

---

## See also

- [[Tools|OmegaTools]] -- Built-in tools
- [Issue #5](https://github.com/royerlab/napari-chatgpt/issues/5) -- Original extensibility discussion
