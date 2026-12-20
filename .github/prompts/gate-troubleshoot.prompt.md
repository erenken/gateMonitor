---
name: GateMonitor Troubleshooting Mode
description: "Use when diagnosing gate status bugs, Remootio connection/auth issues, stale camera image behavior, or open/close button state problems in this project."
argument-hint: "Describe the bug, error, or unexpected behavior"
agent: "GateMonitor Specialist"
---

# gate troubleshoot

Diagnose and fix the reported issue in GateMonitor.

Troubleshooting process:

1. Reproduce or infer the failure path from code and available tests.
2. Identify root cause with smallest reliable fix.
3. Add or update tests when appropriate.
4. Verify no regression in gate-state and control flow.

Output:

- Root cause
- Exact fix made
- Validation performed
- Remaining risks or follow-ups
