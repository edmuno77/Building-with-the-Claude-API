# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This directory (`008-Anthropic-Apps/app_starter`) is a self-contained Python project inside a larger course repository. Run the commands below from here.

## Commands

```bash
# Setup
uv venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate (Git Bash: source .venv/Scripts/activate)
uv pip install -e .

# Run the MCP server (stdio transport)
uv run main.py

# Run all tests
uv run pytest

# Run one test file, or a single test
uv run pytest tests/test_document_path_to_markdown.py
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_docx

# Register the server with Claude Code
claude mcp add documents uv run main.py
```

`uv pip install -e .` resolves versions fresh, while `uv run` syncs the environment to `uv.lock`, so the first `uv run` after setup may replace installed packages.

No linter or formatter is configured.

## Architecture

An MCP server, built on `FastMCP` from the `mcp` package (pinned to 1.8.0), that exposes document-processing tools to AI assistants.

- Tool implementations in `tools/` are plain Python functions with no dependency on the server. `main.py` is the only place that knows about MCP: it imports each function and registers it. A new tool is not exposed until it is added there.
- Document conversion has two layers in `tools/document.py`. `binary_document_to_markdown` (bytes plus file type, via `markitdown`) does the conversion and is **not** registered as a tool. `document_path_to_markdown` is the registered tool: it validates the path and extension (`SUPPORTED_EXTENSIONS`), reads the file and delegates to the first.
- Relative paths given to a tool resolve against the server process's working directory.
- Tests call the functions directly, so they cover neither registration nor the generated tool schema. Sample documents are in `tests/fixtures/`.

## Defining MCP Tools

Define a tool as a Python function and register it in `main.py`:

```python
mcp.tool()(my_function)
```

FastMCP builds what the client sees from the function itself: the name from the function name, the description from the docstring, and the input schema from the type hints and `Field` descriptions.

### Description (docstring)

A tool description should:

- Begin with a one-line summary
- Explain the functionality in detail
- Say when to use the tool, and when not to
- Include usage examples with expected input and output

### Parameters

Give every parameter a type, and describe it with `Field` from pydantic:

```python
from pydantic import Field

def my_tool(
    param1: str = Field(description="Detailed description of this parameter"),
    param2: int = Field(description="Explain what this parameter does"),
) -> ReturnType:
    """One-line summary.

    Detailed explanation of functionality.

    When to use:
    - Scenario A

    When NOT to use:
    - Scenario B

    Examples:
    >>> my_tool("foo", 1)
    "expected output"
    """
```

A `Field` without a `default` makes the parameter required for MCP clients. In a direct Python call (as in tests), omitting it passes the `FieldInfo` object instead of raising, so pass every argument explicitly.

`document_path_to_markdown` in `tools/document.py` is a complete example of this format.

## Code Style

- Always apply appropriate types to function args
