# LangGraph Hello World

A minimal **LangGraph** example that demonstrates the core building blocks
of a stateful graph: a typed **state**, a **node** that transforms the state,
and a **compiled graph** that is executed with `invoke()`.

This is the perfect starting point if you are new to LangGraph and want
to understand how a state flows through a graph.

---

## What this project does

The notebook defines a graph with:

- **One state** (`AgentState`) holding a single `message` field.
- **One node** (`greeting_node`) that wraps the message in a friendly greeting.
- **One entry point** and **one finish point**, both set to the `greeter` node.

When invoked with `{"message": "John"}`, the graph returns:

```python
{"message": "Hey John, how is your day going?"}
