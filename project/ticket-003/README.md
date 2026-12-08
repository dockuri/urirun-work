# Ticket 003: Add goal.yaml for governed Python release lifecycle (#5)

- **ID**: ticket-003
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Resolve `PYTHON-GOAL-001` (`wellmanifest/python`) in `dockuri/urirun-work` (#5) by adding canonical `goal.yaml` under the `governance` workstream (`project/ticket-003/intent.json`). Synchronizing stale `VERSION` (`0.1.0 -> 0.2.0`) for `PYTHON-DIST-001` is owned by the `integration` workstream and deferred to a follow-up ticket.

## Acceptance criteria

- [x] AC-01: Canonical `goal.yaml` added with `governance.delivery.require_goal_a: true`, `versioning.files`, and `strategies.python` publishing configuration.
- [x] AC-02: `wellman.python_pack_checker.check_python_pack` reports 0 `PYTHON-GOAL-*` findings and governance checks pass (`GOV-PASS`).

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
