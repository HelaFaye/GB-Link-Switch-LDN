# Agent Instructions

## Working method
- Read this file, the README, contribution/build instructions, and relevant source before editing. Trace the actual call path and data flow; do not infer behavior from filenames or old notes alone.
- Check the current branch, worktree status, diff, remotes, and submodules before changing anything. Preserve existing user edits and uncommitted work; never reset, clean, force-push, or overwrite it to make a task easier.
- Make small, reviewable changes. Prefer short sequential shell commands whose failures remain visible; do not use `set -e`, `exec`, or `exit` to bundle multi-step work.
- Distinguish implemented behavior from plans, guesses, simulation output, and unverified hardware behavior.

## Plans, progress, and handoffs
- For substantial or multi-step work, keep the repository's plan, progress log, and engineering handoff current. Read them before work, update them as decisions or evidence change, and update relevant documents at the end of each work session.
- Record what changed, why, exact verification performed (commands and CI run links when available), results, remaining gaps, and next actionable steps. Do not mark work complete merely because code was written.
- Reuse the existing documentation structure. Create a new plan/progress/handoff document only when the work warrants a durable record; avoid duplicate or stale status documents.

## Verification and claims
- Before claiming success, inspect the diff and run the narrowest relevant tests, then broader build/integration checks affected by the change. Check formatting, generated outputs, and CI results where applicable.
- Add deterministic regression tests for bugs. Prefer fixtures and mocks; do not turn a test into a destructive or live-device operation.
- State exactly what passed, what failed, what was skipped, and what remains unverified. A host test, mock, emulator, or design-rule check is not proof of physical-device behavior.

## Automation and upstream work
- Put repeatable, deterministic checks in CI when practical, extending existing workflows rather than adding redundant jobs.
- When a change fixes an upstream defect or dependency issue, inspect the source project's current implementation and contribution rules. Keep local changes separable, preserve attribution and license notices, and send a focused upstream fix/backport when useful. Do not blindly merge upstream or overwrite project-specific work.

## Project-specific guidance
This project bridges Pokémon FireRed/LeafGreen and related GBA clients to Nintendo Switch local wireless and Celio sessions through browser, host, emulator, and ESP adapter paths.

- Read `docs/SERIAL_PROTOCOL.md`, `project.json`, the `emulator/`, `firmware/`, `esp-adapter/`, `host/`, and `web/` implementations before changing a shared packet or session contract.
- Keep the GBA game protocol, emulator implementation, ESP adapter firmware, browser client, host bridge, and Switch-facing transport consistent. Add cross-component regression tests for framing, state transitions, reconnects, trades/battles, and malformed messages.
- Use the most accurate emulator available for the target being tested: mGBA for GBA behavior where supported, plus the repo's own emulator path for its integration contract. Switch local-wireless behavior and ESP electrical/RF behavior require appropriate real hardware unless a validated emulator explicitly covers the required protocol.
- For ESP32-S3/C5 adapter firmware, use `qemu_esp32` for real-firmware boot and modeled peripheral/integration checks. Do not claim radio range, latency, RF compatibility, console interoperability, or electrical correctness from QEMU alone.
- Keep all protocol versions and firmware/client compatibility explicit. When a fix belongs in GBLink firmware, Celio-Server, or an upstream emulator/library, make a focused backport or upstream contribution and record the source commit.

## Fork maintenance
- This repository is a fork. Check the parent project's current code, release notes, and contribution guidance before changing inherited behavior. Keep local changes distinguishable from upstream changes, preserve notices, and prepare focused upstream contributions for fixes that benefit the parent project.

## Regular upstream review

- This repository contains forked or adapted upstream code. At the start of work that touches inherited code, check the parent project's current development branch, recent commits, tags/releases, changelog, and contribution guidance.
- Review upstream currency at least monthly while the fork is active, and again before releases or major integrations. Record the date and exact upstream ref reviewed, relevant changes, and whether each was adopted, deferred, or rejected with a reason.
- Compare before syncing. Prefer focused backports or cherry-picks; do not blindly merge upstream or discard local adaptations. Verify API/build compatibility and run the affected tests after each adopted change.
- Send generally useful fixes to the owning upstream project when appropriate, preserving licensing and attribution. Link relevant upstream issues, pull requests, and source commits in the handoff.
