# Ticket 004: Sync VERSION to 0.2.0 (#7)

- **ID**: ticket-004
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Resolve `PYTHON-DIST-001` (`wellmanifest/python`) in `dockuri/urirun-work` (`#7`) under the `integration` workstream by updating `VERSION` from `0.1.0` to `0.2.0` to match `pyproject.toml` and `dist/urirun_work-0.2.0-py3-none-any.whl`.

## Acceptance criteria

- [x] AC-01: `VERSION` synchronized to `0.2.0` matching `pyproject.toml`.
- [x] AC-02: `wellman.python_pack_checker.check_python_pack` reports 0 `PYTHON-DIST-001` and 0 `PYTHON-GOAL-*` findings, and governance checks pass (`GOV-PASS`).

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
