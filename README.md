# ADL Demo: Architecture as Code guardrails for AI agents

This repository demonstrates how an Architecture Definition Language (ADL) prevents AI agents from violating architectural constraints.

## Branches

- `without-adl` – No ADL file. The agent is free to create direct dependencies.
- `with-adl` – Contains `architecture.adl` with a constraint: `OrderService must not call InventoryService directly`.

## How to run the demo

1. Open the desired branch in VS Code.
2. Open the `prompt.txt` file and copy its content.
3. Paste the prompt into your AI agent (Claude 4.5, GitHub Copilot Chat, etc.).
4. Observe the generated `order_service.py`.

## Expected results

- **Without ADL**: The agent generates code that directly imports `inventory_service` (violation).
- **With ADL**: The agent avoids direct import, using an abstraction (e.g., event bus, message queue).

## Why this matters

ADL provides **deterministic guardrails** for non‑deterministic AI code generation. It turns architectural rules from suggestions into enforceable boundaries.