# RULES.md -- T27 OS Development Loop, Apple HIG & Constitutional Invariants

This document defines the Karpathy-Loop-Graph development workflow, Apple HIG native UI contract, constitutional invariants, and verified failure traps for T27 OS. Keep this file strict 7-bit ASCII English (`0x0A` and `0x20..0x7E` only) with zero personal paths, hostnames, usernames, emails, tokens, or secrets (use `<repo>`, `<worktree>`, `$HOME/.t27os/bin/...`, and `<t27b>`).

## 1. Karpathy-Loop-Graph Protocol

- **Check-first**: Before editing any `.t27` spec or prose rule, run a fast executable check capable of failing on the target unit (`$HOME/.t27os/bin/t27c check <spec>`, `<t27b> test <spec>`, UI/accessibility state check, plus ASCII, secret-hygiene, and own-language checks).
- **Split & Parallel (Single-Flight Native Builds)**: Split work into independent lightweight `.t27` spec units (contracts, host/IPC logic, UI geometry, isolated spec tests). Serialize heavy `.app` builds (`make t27os`, `cargo build --release -p t27b`, multi-object Mach-O link + `codesign`) and live QA runs **strictly one at a time**, never overlapping with active sibling worktree builds or elevated macOS VM memory pressure (`kern.memorystatus_vm_pressure_level >= 2`). Never touch sibling worktrees.
- **Targeted retry**: When a check fails, fix and re-run **only the failing spec unit** (`<t27b> test specs/t27os/<unit>.t27`) without rewriting neighboring modules; run broader checks only after the failing unit passes.
- **Self-updating `RULES.md`**: Record every newly discovered real bug or failure trap (`t27b` codegen/linker, Keychain/PTY, Apple HIG/layout/navigation, media state truthfulness, CI gates) as a concise, anonymized ASCII rule in `RULES.md` in the same branch.
- **Irreversible gates (`needs you`)**: Pause for explicit owner confirmation before any release publication, push/merge to upstream or foreign branches, outbound messages (repository maintainers / external channels), or host-intrusive actions (Section 5).

## 2. Apple HIG & Native UI Rules (t27os-design)

- **Apple-Native Mandate (2026-11-27)**: Build UI strictly the Apple way; ad-hoc crooked layouts are forbidden.
- **Mandatory Official References Before Layout**: Consult [macOS HIG](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos), [iOS HIG](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios), [Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars), [Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars), and [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility), plus [Apple Design Resources](https://developer.apple.com/design/resources/) and [SF Symbols](https://developer.apple.com/sf-symbols/). Treat these links as design references, never as proof that the current app already conforms.
- **Reference App Anchor**: Before mocking up or coding a screen, select the matching Apple reference app and HIG sections and record the exact screen and behavior. For chat/messaging and calls, anchor on **Messages** and **FaceTime**.
- **Native Platform Elements from `.t27`**: Implement platform-native UI from `.t27`: system typography, semantic adaptive colors, SF Symbols, and appropriate system materials (windowed matte transparent glass via `surface_alpha` / `BLEND_CLEAR`, full-screen opaque `#000000`; restrained navigation panels, custom backgrounds, and toolbar tinting so chrome never distracts from content; content and primary actions outweigh decoration; preserve approved T27 identity where compatible with Apple HIG).
- **Platform-Idiomatic Navigation**:
  - **Mac**: Split-view layout with sidebar list and detail content pane.
  - **iPhone**: List `->` conversation push transition with a clear Back control -- never a shrunk copy of the desktop window.
- **Conversation & Call State Truthfulness**:
  - Conversation view clearly identifies the active recipient.
  - Call view clearly displays microphone and camera states, mute/unmute and camera toggle actions, and the hang-up/end action.
  - Every icon control carries an accessible label.
  - Displayed UI state **must** match the real underlying CoreAudio/video capture and call socket state (including verifying microphone off after hang-up).
- **Context & Capability Preservation**: Preserve working features/controls, conversation history, selected contact, and navigation context. A new layout must never hide existing capabilities without an accessible path to them and must never switch the active recipient silently.
- **Live Running-App Acceptance Gate (QA)**: Verify every changed screen and affected scenario in the actually running app across narrow and wide layouts, Light and Dark appearances (where supported), keyboard focus and navigation, accessible names and VoiceOver, long Russian UI labels at runtime (zero overlaps, zero clipped actions, zero recipient jumps), and empty/active/ended states. Save concrete evidence (screenshots/logs) and explicitly list anything unverified. A mockup, compiled binary, or editing `RULES.md` never proves UI acceptance, and editing documentation never triggers a build, release, or app operation.

## 3. Project Invariants & Past Failure Traps

- **Only-t27 & Laws `L0`-`L7`**: All logic lives in `.t27` specs (`specs/policy/own_language.t27`); never hand-edit `gen/` (`L2`); prose (`.md`, `.txt`) and data (`.json`) are `ALLOW`; new foreign code files are `DENY`; edits to existing foreign files must shrink foreign lines within 40/file and 80/PR caps; every `.t27` spec needs `test`/`invariant`/`bench` (`L4`) with 0 vacuous passes; every PR needs `Closes #N` (`L1`) and 4-heading issue shape (`specs/policy/issue_shape.t27`); check `specs/policy/vf_write_gate.t27` (`vf_guard` role eligibility) before landing `.t27` paths.
- **`t27c` vs `t27b` & Multi-Object Mach-O Traps**: `@extern` host specs (`glass_window.t27`, `local_comms_ui.t27`, `pty_server.t27`) require an `@extern`-capable `t27b` and `nm -u <obj>.o` symbol verification (empty = trapping stubs); `t27b` splices imported modules into one flat namespace, so prefix module-private helpers (`ky_`, `pf_`, `gha_`, `kb_`, `qb_`, `bn_`, `lu_`, `dn_`, `mn_`) and localize secondary object exports with `nmedit -s`; fast `t27b test` skips full typechecking of unreferenced non-test functions unless `t27b build` or `t27c check` runs; `t27b` rejects `;` comment lines in native modules, trailing `;` on `struct { ... }`, apostrophes inside array literals, bare builtin rewrites (`bare_target` in `specs/tri/t27b/libm_plan.t27`: `abs`, `sqrt`, `floor`, `ceil`, `round`, `min`, `max`, `exp`, `log`, `sin`, `cos`, `tanh`), and unprefixed `-lSystem` `libm` symbol collisions (`trunc`, `pow`, `hypot`, `erf`, `jn`, `yn`).
- **`gen-c` Strings, Sealed Imports & 64-Key / 32-Pane Layout**: Never use `.len` or `==` on `str` in `gen-c` specs; re-seal edited imports (`t27c seal <spec> --save` from a master-built `t27c`) so consumers see updated snapshots without leaking local paths; keep `MAX_KEYS = 64` (`704` slots across `11` providers, `KY_NONE = 65535`, `setkey_ext_pack` for slots `16..63` because `p * 64 + k` hits `255` at `(3, 63)`) and `MAX_PANES = 32` non-overlapping with `G_LISTEN` in `pty_logic.t27` / `pty_server.t27`; skip empty Keychain slots on cold start.
- **Transactional Send, Keychain & SMB Codesigning**: Clear chat/dock input drafts **only** on exact empty `RE_OK` from the target pane and preserve UTF-8 byte boundaries when slicing drafts; store provider keys only in macOS Keychain service `ai.t27.os` via `/usr/bin/security -i` stdin and pass HTTP auth headers via `NSMutableURLRequest` (`keys_probe.t27`, `profile_host.t27`) or `curl -K -` stdin for CLI probes (never CLI `argv`); strip `CLAUDECODE` / `CLAUDE_CODE_*` (`env_stripped`) on PTY spawn; never run `xattr -cr` or `codesign` in-place on an SMB share or over an active dyld inode -- stage into a fresh sibling directory or local APFS folder (`ditto --norsrc`) and verify `codesign --verify --deep --strict`.
- **Fresh UI Base & Worktree / Memory Discipline**: Verify `HEAD` vs `origin/master` before native UI verification builds (`STALE_UI_BASE`, `#13879`); merge `master` before pushing `glass_window.t27` and reseal `specs/t27os/homes.t27`; keep >= 5.4 GiB free disk and never run concurrent `.app` builds or corpus sweeps under elevated VM pressure.

## 4. Executable Check Commands

Run these lightweight checks inside `<worktree>` before and after spec/rule edits:

```bash
# 1. Strict 7-bit ASCII check on RULES.md (0x0A and 0x20..0x7E only, trailing LF)
python3 -c 'import pathlib; b=pathlib.Path("RULES.md").read_bytes(); assert b.endswith(b"\n") and all(x==10 or 32<=x<=126 for x in b)'

# 2. Hygiene scan (no local paths, usernames, emails, tokens, or 64-char hex hashes)
! grep -En '(/[U]sers/|/[V]olumes/|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}|ghp_[A-Za-z0-9]+|sk-[A-Za-z0-9_-]{12,}|\b[0-9a-fA-F]{64}\b)' RULES.md

# 3. Single-unit frontend check and native unit test
"$HOME/.t27os/bin/t27c" check specs/t27os/<unit>.t27
"<t27b>" test specs/t27os/<unit>.t27
```

Run heavy native builds and live QA strictly one at a time when the host is idle (`kern.memorystatus_vm_pressure_level < 2` and no sibling `.app` build running):

```bash
# Dry-run build plan first, then single-flight native app build + live QA
make -n t27os
T27OS_T27B="<t27b>" make t27os
```

## 5. Irreversible Gates (needs you)

Stop and obtain explicit owner confirmation before executing any of the following:

- Publishing releases or tags (`tri t27os publish --yes`, GitHub releases, updating `t27os-latest`).
- Pushing or merging to upstream or into another branch (`git push`, opening/merging PRs, enabling `--auto` merge during visual review, editing `tools/policy/foreign-exceptions.txt`).
- Sending outbound messages to repository maintainers or any external channel (Telegram, email, GitHub PR/issue comments).
- Replacing `/Applications/T27OS.app` or `$HOME/Applications/T27OS.app`, restarting live `launchd` service `ai.t27.os.pty`, or killing live user PTY panes.
- Adding or deleting real macOS Keychain secrets (`ai.t27.os`), billing/payments, or loading FPGA bitstreams (`openFPGALoader`).
