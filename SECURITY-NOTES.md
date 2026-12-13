# Workflow execution security

## Containment applied

The `Execute Local Program` node in `n8n_autonomous_executor.json` and the `Execute Script` node in `n8n_pro_engineering_agent.json` no longer invoke a shell or load `child_process`. They now return a structured blocked result, preserving the existing downstream logging/notification path. No other workflow definition or node was modified.

## Operational impact

AI-generated or Telegram-supplied free-form commands are intentionally not executed. To restore automation safely, implement a separate dispatcher with a finite operation allowlist, fixed executable paths, validated typed parameters, least-privilege OS identity, isolated filesystem/network access, timeouts, audit logging, and explicit approval for destructive or privileged actions. Never pass model output to a shell.

## Validation boundary

The JSON definitions were parsed and checked for removal of the two shell-execution mechanisms. They were not imported into a live n8n instance in this change, so runtime behavior must still be validated in a staging instance before deployment.
