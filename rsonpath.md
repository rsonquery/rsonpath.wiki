Welcome to the `rsonpath` wiki!

These documents are meant mostly for the project's developers. They describe the design principles and the internal architecture of `rsonpath`.

## What is `rsonpath`?

We're building the fastest JSONPath engine in the world. That's the mission statement.

The project consists of two main crates -- `rsonpath` and `rsonpath-lib`. The first is a binary with the CLI interface, the other is the core library. Both are the "main" product, but have slightly differing user experiences in mind.

