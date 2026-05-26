# Lab: Disable Services at Boot with `systemctl disable`

- **Series:** linux-ops-mastery — RHCSA Systemd & Services
- **Subjects covered:** `systemctl disable NAME`, `systemctl disable --now NAME`, removal of `.wants/` symlinks under `/etc/systemd/system/`, the difference between `disable` (boot only) and `stop` (runtime only), why `disable` does not protect against dependency-triggered starts, lifecycle review with `is-enabled`/`is-active`, the CIS Benchmark angle of removing unnecessary services
- **Career arcs covered:** RHCSA (every "make this service NOT start at boot" task), RHCE (Ansible `service:` `enabled: no` is `systemctl disable` under the hood), SRE (reducing attack surface and noise), DevOps (golden image hardening), AI/MLOps (disabling bluetooth/cups/avahi on headless compute nodes)
- **Prerequisite:** Lab 96 (you can enable services); root/sudo on a RHEL 9 VM
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 baseline · Task 2 disable a single service · Task 3 verify the symlink is gone · Task 4 `disable --now` combined idiom · Task 5 disable does NOT prevent dependency starts · Task 6 capstone — disable a batch of unnecessary services with an audit log

---

## Objective

Stop services from starting at boot. By the end of this lab you can run `systemctl disable NAME` on any enabled service, verify the `.wants/` symlink is removed, combine `disable` with `--now` to also stop the currently-running process, and recognize the **important gap**: `disable` does not stop a service from being started by another unit's `Wants=` or `Requires=`. For that, you mask it (Lab 98).

You will also know why **disabling is the cornerstone of CIS-style hardening**: every enabled service is one more thing that wakes up on boot, listens on a socket, loads a library. Disabling reduces attack surface, RAM usage, and boot time.

The capstone is the RHCSA-realistic prompt: *"Disable the `cups` and `avahi-daemon` services so they do not start at boot AND are not running right now. Verify each with `is-enabled` and `is-active`, and produce an audit report at `/root/disabled-services.txt`."*

> **Lab safety note:** Disabling random services on a real workstation can break printing, network discovery, or login. This lab targets `cups` (printing) and `avahi-daemon` (mDNS/zeroconf) — both safe to disable on a server, both restored in the cleanup block. Do not disable `dbus`, `polkit`, `systemd-logind`, or `sshd` — they break the system.

---

## Concept: `disable` Removes the Symlink That `enable` Created

When you ran `systemctl enable httpd.service` in Lab 96, systemd created `/etc/systemd/system/multi-user.target.wants/httpd.service` as a symlink to the unit file.

`systemctl disable NAME` does the reverse: it removes that symlink. That is the entire mechanism.

```
   ┌──────────────────────────────────────────────────────────────────┐
   │ Before disable:                                                   │
   │   /etc/systemd/system/multi-user.target.wants/cups.service        │
   │     -> /usr/lib/systemd/system/cups.service                       │
   │                                                                   │
   │ $ sudo systemctl disable cups.service                             │
   │                                                                   │
   │ After:                                                            │
   │   Symlink removed.                                                │
   │                                                                   │
   │ Next boot:                                                        │
   │   multi-user.target.wants/ no longer contains cups.service        │
   │   → cups.service is NOT pulled in by the target                   │
   └──────────────────────────────────────────────────────────────────┘
```

**Caveat:** Another unit's `Wants=cups.service` or `Requires=cups.service` will still pull cups in. `disable` only removes the *target-level* wiring. To block all start paths, you need `mask` (Lab 98).

> **Why this matters:** RHCSA grading reads the symlink absence. CIS Benchmark scanners read the symlink absence. Both reward "is the symlink under `.wants/` gone?" — and `disable` is what removes it.

---

## 📜 Why `disable` Exists As Its Own Command — The Story

In **System V** runlevel days, you used `chkconfig service-name off`, and chkconfig walked every `/etc/rc.d/rcN.d/` directory removing/renaming symlinks. Each runlevel had to be considered separately. It worked, but the rename-with-K-prefix convention (e.g. `S85httpd` → `K15httpd`) was easy to get wrong.

In **systemd** (2010-onward) the model collapsed to one target, one `.wants/` directory, one symlink per service. `systemctl disable` removes the symlink, period. No multi-runlevel sweep, no rename convention.

The `--now` flag was added by systemd v220 (2015) to address a common admin frustration: typing `systemctl disable foo` and then immediately `systemctl stop foo` because the service was still running. `disable --now` does both in one call. Same with `enable --now` (Lab 96).

The non-obvious behavior — `disable` does **not** prevent transitive starts — is preserved deliberately. systemd assumes admins want to surgically remove one piece of boot wiring without breaking other units that legitimately depend on a service. Want to prevent **all** starts? Mask it.

> **The point of the story:** `disable` is "remove the boot wiring" — focused, surgical, and not the same thing as "prevent the service from ever starting." Know the difference before the exam.

---

## 👪 The disable Family — Who Lives There

### Per-unit commands

| Command | Effect |
|---|---|
| `systemctl disable UNIT` | Remove the `.wants/` symlink; service won't auto-start at boot |
| `systemctl disable --now UNIT` | Disable AND stop immediately |
| `systemctl enable UNIT` | Reverse: re-create the symlink (Lab 96) |
| `systemctl mask UNIT` | Stronger — block all starts (Lab 98) |
| `systemctl unmask UNIT` | Reverse of mask |
| `systemctl is-enabled UNIT` | After disable, returns `disabled` (or `static`/`masked`) |

### Bulk operations

| Command | Effect |
|---|---|
| `systemctl list-unit-files --state=enabled --type=service` | What is currently wired for boot |
| `systemctl list-unit-files --state=disabled --type=service` | What is intentionally not wired |
| `for s in cups avahi-daemon; do systemctl disable --now "$s"; done` | Bulk shell loop |

### Filesystem-level verification

| Path | What to expect after `disable` |
|---|---|
| `/etc/systemd/system/multi-user.target.wants/NAME.service` | Symlink **gone** |
| `/usr/lib/systemd/system/NAME.service` | Unit file **still present** (not removed) |
| `/etc/systemd/system/NAME.service` | Override **still present** if it existed |

### Lifecycle states after disable

| `is-enabled` result | Meaning |
|---|---|
| `disabled` | Symlink gone; service will NOT auto-start at boot (default after disable) |
| `static` | Unit cannot be enabled/disabled directly — pulled in by others |
| `masked` | Service is blocked (Lab 98) |
| `alias` | Unit is an alias of another |

> **The point of the family tree:** `disable` is the symlink remover; `mask` is the absolute blocker. Disabled services can still be started manually or by dependencies; masked services cannot start at all.

---

## 🔬 The Anatomy of `systemctl disable` — In One Diagram

```
$ sudo systemctl disable cups.service
       │           │       │
       │           │       └─ Unit name
       │           └─ Subcommand: remove the .wants/ symlink
       └─ Root required — /etc/systemd/system/ is root-only

What systemd actually does:
  1. Parse the [Install] section of cups.service.
  2. For each `WantedBy=TARGET`:
        unlink /etc/systemd/system/TARGET.wants/cups.service
  3. For each `Alias=ALIAS`:
        unlink /etc/systemd/system/ALIAS
  4. Print:
        Removed /etc/systemd/system/multi-user.target.wants/cups.service.

What happens NOW: nothing — the running cups process keeps running.
What happens NEXT BOOT: cups is NOT pulled in by multi-user.target.

To do both, use:  systemctl disable --now cups.service
```

> **Reading rule:** `disable` only removes the boot wiring. The currently-running service keeps running until you `stop` it (or use `disable --now`).

---

## 📚 Disable Reference Table

| Task | Command | Notes |
|---|---|---|
| Disable a service at boot | `sudo systemctl disable cups` | Removes `.wants/` symlink |
| Disable AND stop now | `sudo systemctl disable --now cups` | The two-action idiom |
| Verify disabled | `systemctl is-enabled cups` | `disabled` is the success token |
| Confirm symlink gone | `ls -l /etc/systemd/system/multi-user.target.wants/cups.service` | Should report `No such file` |
| List all disabled services | `systemctl list-unit-files --state=disabled --type=service` | Inventory view |
| Disable multiple in one call | `sudo systemctl disable --now cups avahi-daemon` | Space-separated |
| Disable AND mask (strongest) | `sudo systemctl mask --now cups` | See Lab 98 |
| Revert to distro preset | `sudo systemctl preset cups` | Back to vendor recommendation |
| Re-enable | `sudo systemctl enable cups` | Lab 96 |
| Check what still wants this unit | `systemctl list-dependencies --reverse cups` | Find transitive pullers |

> **Rule one of `disable`:** It does NOT prevent the service from being started by `Wants=` or `Requires=` in another unit. For that, mask (Lab 98).

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "Make sure this service does NOT start at boot" is a standard EX200 prompt. The answer is `systemctl disable --now NAME`. |
| **RHCE candidate** | Ansible `service: enabled=no state=stopped` is the equivalent. |
| **SRE / Platform** | Hardening: every disabled service is one less attack vector, one less RAM consumer, one less boot dependency to fail. |
| **DevOps** | Image build: disable `cups`, `avahi`, `bluetooth` on every server image. CIS Benchmarks demand it. |
| **AI / MLOps** | GPU compute nodes: disable everything that touches the GUI stack (gdm, cups, avahi) before launching training. |

---

## 🔧 The 6 Tasks

> Six exam-realistic phases that build the **read → disable → verify → combine → harden** habit.

---

### Task 1 — Baseline cups and avahi

**Purpose:** Snapshot the state of two services that ship enabled on many distros, so you can prove your disable changed them.

```bash
sudo dnf install -y cups avahi 2>/dev/null || true

sudo systemctl enable --now cups.service avahi-daemon.service 2>/dev/null || true

systemctl is-enabled cups.service
systemctl is-active cups.service
systemctl is-enabled avahi-daemon.service
systemctl is-active avahi-daemon.service
```

**Human-Readable Breakdown:** Install cups and avahi if absent. Enable + start both so we have something to disable. Snapshot `is-enabled` and `is-active` for both.

**Reading it left to right:** `dnf install -y ... || true` allows the line to succeed even if the packages are already installed. `enable --now` ensures both are running and wired for boot. The four `systemctl is-*` lines give a 4-token baseline.

**The story:** Every change must be measured before and after. If you skip the baseline, you cannot prove your work. `is-enabled` and `is-active` are the most concise baseline you can capture.

**Expected output:**

```text
enabled
active
enabled
active
```

**Switches**

| Token | Meaning |
|---|---|
| `dnf install -y` | Install (idempotent with `|| true`) |
| `is-enabled` | Boot wiring state |
| `is-active` | Runtime state |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Unit cups.service could not be found` | Package not installed — re-run `dnf install -y cups` |
| `is-enabled` returns `static` | Unit cannot be directly enabled; pick a different service |
| `avahi-daemon.socket` is enabled, not the service | Avahi uses socket activation; OK to leave the socket — that is intended |

---

### Task 2 — Disable cups (boot only)

**Purpose:** Run `systemctl disable cups.service` and verify it removed the `.wants/` symlink — but the running process is still running.

```bash
sudo systemctl disable cups.service

systemctl is-enabled cups.service
systemctl is-active cups.service
```

**Human-Readable Breakdown:** Run `disable`. Verify `is-enabled` reports `disabled`. Note that `is-active` still reports `active` — the running cups process was not touched.

**Reading it left to right:** `disable` removes the symlink from `multi-user.target.wants/`. systemd reports "Removed ..." with the symlink path. `is-active` returns `active` because the running process is independent of the symlink.

**The story:** This is the critical insight: `disable` is boot wiring, not runtime control. RHCSA prompts that say "do not start at boot AND stop the running process" want `disable --now`. Plain `disable` is the boot-only variant.

**Expected output:**

```text
Removed "/etc/systemd/system/multi-user.target.wants/cups.service".
disabled
active
```

**Switches**

| Token | Meaning |
|---|---|
| `disable UNIT` | Remove boot wiring only |
| `is-enabled` | After disable: `disabled` |
| `is-active` | Independent — still `active` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| No "Removed" line printed | Service was already disabled |
| `is-enabled` returns `static` | Unit has no `[Install]` section — cannot be disabled |
| `Permission denied` | Forgot `sudo` |

---

### Task 3 — Verify the symlink is gone

**Purpose:** Confirm at the filesystem level that the `.wants/` symlink for cups no longer exists. This is the same level of proof a grader uses.

```bash
ls -l /etc/systemd/system/multi-user.target.wants/cups.service 2>&1 || echo "(symlink gone — disable succeeded)"

ls /etc/systemd/system/multi-user.target.wants/ | grep -c cups || echo "0 cups symlinks remain"

ls /usr/lib/systemd/system/cups.service
```

**Human-Readable Breakdown:** First command: list the specific symlink — it should error with `No such file or directory`. Second command: count cups entries in the `.wants/` directory — should be 0. Third command: prove the unit file itself is untouched under `/usr/lib/`.

**Reading it left to right:** `ls -l FILE 2>&1 || echo ...` runs `ls`, redirects stderr into stdout, and prints the fallback if `ls` exits non-zero. `grep -c cups || echo ...` prints `0` if no match, or the count if any.

**The story:** The grader does not trust `is-enabled` alone — they check the symlink. You should too. After every disable, confirm with `ls`. It takes 2 seconds and removes all doubt.

**Expected output:**

```text
ls: cannot access '/etc/systemd/system/multi-user.target.wants/cups.service': No such file or directory
(symlink gone — disable succeeded)
0 cups symlinks remain
/usr/lib/systemd/system/cups.service
```

**Switches**

| Token | Meaning |
|---|---|
| `2>&1` | Merge stderr into stdout |
| `\|\| echo ...` | Fallback when previous command fails |
| `grep -c PATTERN` | Count matching lines |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Symlink still present | Disable did not run — re-run with `sudo` |
| Unit file under `/usr/lib/` missing | Package was uninstalled, not disabled — different operation |
| `grep -c` reports > 0 | Multiple `.wants/` symlinks (e.g. socket + service) — disable both |

---

### Task 4 — `disable --now` combined idiom

**Purpose:** Use `--now` to disable AND stop in one command, which is what most exam prompts actually want.

```bash
sudo systemctl enable --now cups.service
systemctl is-enabled cups.service
systemctl is-active cups.service

sudo systemctl disable --now cups.service
systemctl is-enabled cups.service
systemctl is-active cups.service
```

**Human-Readable Breakdown:** Re-enable+start cups so we have something to disable+stop. Run `disable --now`. Verify both `is-enabled` and `is-active` flip to `disabled` and `inactive`.

**Reading it left to right:** `enable --now` is enable + start. `disable --now` is disable + stop. The `--now` flag attaches a runtime action to the boot-wiring action. Both are idempotent — running them twice is harmless.

**The story:** Memorize: `systemctl disable --now NAME`. This is the second-most-tested command on RHCSA EX200, paired with `enable --now`. Practice the pair until they are reflex.

**Expected output:**

```text
Created symlink /etc/systemd/system/multi-user.target.wants/cups.service → /usr/lib/systemd/system/cups.service.
enabled
active
Removed "/etc/systemd/system/multi-user.target.wants/cups.service".
disabled
inactive
```

**Switches**

| Token | Meaning |
|---|---|
| `disable --now` | Disable + stop |
| `enable --now` | Enable + start |
| `--now` | Attach runtime action to boot-wiring action |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `is-active` still `active` | `--now` was not passed; re-run with `--now` |
| `is-enabled` returns `static` | Cannot be disabled; consider mask (Lab 98) |
| Service restarted by socket | If `cups.socket` is enabled, the socket reactivates the service — disable both |

---

### Task 5 — Disable does NOT prevent dependency starts

**Purpose:** Prove the common gotcha — a disabled service can still be pulled in by another unit's `Wants=`. This is why `mask` (Lab 98) exists.

```bash
sudo systemctl disable --now avahi-daemon.service
systemctl is-enabled avahi-daemon.service
systemctl is-active avahi-daemon.service

systemctl list-dependencies --reverse avahi-daemon.service | head -n 20

sudo systemctl start avahi-daemon.service
systemctl is-enabled avahi-daemon.service
systemctl is-active avahi-daemon.service
```

**Human-Readable Breakdown:** Disable avahi-daemon. Verify it is `disabled` and `inactive`. Then run `list-dependencies --reverse` to see what units could still pull it in. Manually start it to prove disable alone does not prevent manual or transitive starts. Note `is-enabled` is still `disabled`.

**Reading it left to right:** `list-dependencies --reverse UNIT` walks "what depends on this?" instead of "what does this depend on?" Manual `start` works because the unit file still exists.

**The story:** `disable` says "do not auto-start at boot." It does **not** say "never start." For "never start," you mask (Lab 98). On the exam, read the wording carefully: "do not start at boot" → `disable`; "ensure this service can never run" → `mask`.

**Expected output:**

```text
Removed "/etc/systemd/system/multi-user.target.wants/avahi-daemon.service".
disabled
inactive
avahi-daemon.service
○ avahi-daemon.socket
disabled
active
```

**Switches**

| Token | Meaning |
|---|---|
| `list-dependencies --reverse` | What pulls this unit in? |
| Manual `start` | Works even when disabled |
| `mask` | Stronger — prevents all starts (Lab 98) |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Service still starts on boot after disable | A socket or other unit is wanting it — `list-dependencies --reverse` finds it |
| Manual `start` failed | Service may be `masked`; `unmask` first |
| `list-dependencies --reverse` empty | Unit is not wanted by anything (besides target.wants); disable is enough |

---

### Task 6 — Capstone: harden the box

**Task statement:** *"Disable the `cups` and `avahi-daemon` services so they do not start at boot AND are not running right now. Verify each with `is-enabled` and `is-active`, and produce an audit report at `/root/disabled-services.txt`."*

**Purpose:** Execute the full "harden multiple services + audit" spine end-to-end.

```bash
sudo -i

REPORT=/root/disabled-services.txt
UNITS=(cups.service avahi-daemon.service)

{
    echo "=== Service Disable Drill — $(date) ==="
    echo

    for U in "${UNITS[@]}"; do
        echo "--- $U ---"
        echo "BEFORE: is-enabled=$(systemctl is-enabled "$U" 2>/dev/null || echo 'unknown') is-active=$(systemctl is-active "$U" 2>/dev/null || echo 'unknown')"

        systemctl enable --now "$U" 2>/dev/null
        echo "PREPARED: is-enabled=$(systemctl is-enabled "$U") is-active=$(systemctl is-active "$U")"

        systemctl disable --now "$U" 2>&1

        echo "AFTER: is-enabled=$(systemctl is-enabled "$U") is-active=$(systemctl is-active "$U")"

        echo "SYMLINK CHECK:"
        ls -l /etc/systemd/system/multi-user.target.wants/"$U" 2>&1 || true

        echo
    done

    echo "--- Final inventory of enabled services ---"
    systemctl list-unit-files --type=service --state=enabled --no-pager --no-legend | wc -l
} > "$REPORT" 2>&1

cat "$REPORT"
```

**Human-Readable Breakdown:** Become root. Loop over each service. For each: capture BEFORE state, ensure PREPARED state is enabled+active (so the disable has something to undo), perform `disable --now`, capture AFTER state, verify the symlink is gone. Final section is a count of remaining enabled services.

**Layer stack you built:**

```text
/root/disabled-services.txt
  ├── header with date
  ├── cups.service:
  │     ├── BEFORE      (state snapshot)
  │     ├── PREPARED    (enable+start guaranteed)
  │     ├── disable --now confirmation
  │     ├── AFTER       (disabled + inactive)
  │     └── SYMLINK CHECK (No such file → success)
  ├── avahi-daemon.service:
  │     └── same five-step pattern
  └── Final inventory: count of remaining enabled services
```

**The story:** This is the **canonical hardening drill**. Loop over a list of services, disable each, verify the symlink is gone, log the result. The list is the only thing that changes per audit.

**Expected verification output:**

```text
=== Service Disable Drill — Tue May 26 15:40:00 EDT 2026 ===

--- cups.service ---
BEFORE: is-enabled=disabled is-active=inactive
PREPARED: is-enabled=enabled is-active=active
Removed "/etc/systemd/system/multi-user.target.wants/cups.service".
AFTER: is-enabled=disabled is-active=inactive
SYMLINK CHECK:
ls: cannot access '/etc/systemd/system/multi-user.target.wants/cups.service': No such file or directory

--- avahi-daemon.service ---
BEFORE: is-enabled=disabled is-active=inactive
PREPARED: is-enabled=enabled is-active=active
Removed "/etc/systemd/system/multi-user.target.wants/avahi-daemon.service".
AFTER: is-enabled=disabled is-active=inactive
SYMLINK CHECK:
ls: cannot access '/etc/systemd/system/multi-user.target.wants/avahi-daemon.service': No such file or directory

--- Final inventory of enabled services ---
38
```

**Cleanup**

```bash
systemctl preset cups.service avahi-daemon.service 2>/dev/null || true
rm -f /root/disabled-services.txt
exit
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Report empty | Brace-group redirect failed — check braces |
| `AFTER` shows `active` | Unit was restarted by a socket/dependency — see Task 5 |
| Final count is 0 | You disabled too much — restore with `systemctl preset-all` (carefully) |
| `is-enabled` shows `static` | Unit cannot be disabled directly; mask instead (Lab 98) |

---

## 🔍 Disable Decision Guide

```
"I want to make sure a service does not auto-start."
  │
  ├── "Do not start at boot (but OK to start manually)"
  │       └── ✅ sudo systemctl disable <unit>
  │
  ├── "Do not start at boot AND stop it right now"
  │       └── ✅ sudo systemctl disable --now <unit>
  │
  ├── "Prevent it from EVER being started, even by dependencies"
  │       └── ✅ sudo systemctl mask <unit>       (Lab 98)
  │
  ├── "Disable a bunch at once"
  │       └── ✅ sudo systemctl disable --now cups avahi-daemon bluetooth
  │
  ├── "Verify"
  │       └── ✅ systemctl is-enabled <unit>
  │           ✅ ls /etc/systemd/system/multi-user.target.wants/<unit>
  │
  └── "Revert to distro recommendation"
          └── ✅ sudo systemctl preset <unit>
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Install + enable cups and avahi to have a baseline
- [ ] 02 Disable cups; verify `is-enabled` and `is-active`
- [ ] 03 Confirm the `.wants/` symlink is gone
- [ ] 04 Use `disable --now` to disable AND stop in one call
- [ ] 05 Prove `disable` alone does not prevent dependency-driven starts
- [ ] 06 Capstone — loop-based hardening with audit log to `/root/disabled-services.txt`

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Used `disable` but forgot `stop` | Service still running until reboot | Use `disable --now` |
| Disabled `dbus` or `polkit` | System login broken | Never disable core systemd glue; revert with `enable --now` |
| Trusted `is-enabled=disabled` and skipped symlink check | Hidden socket/timer still pulling service | `ls -l .wants/` directly |
| Confused `disable` with `mask` | Service still starts via dependency | Use `mask` (Lab 98) for absolute block |
| Disabled a `static` unit | Error: cannot be disabled | Static units don't need disabling |
| Forgot `sudo` | `Permission denied` | All disable ops are root-only |
| Disabled a socket-activated service | Service starts on first connection anyway | Disable the `.socket` unit too |
| Ran `disable --now` on `sshd` over SSH | Lost connection | Use console, or pick a non-essential service |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- `systemctl disable --now NAME` is the high-yield exam command for "do not start at boot AND stop now." Always verify with `is-enabled` afterward.

**RHCE candidate**
- Ansible: `service: name=cups state=stopped enabled=no`. Idempotent because the module reads symlink state before writing.

**SRE / Platform interview**
- "How do you reduce attack surface on a server image?" → enumerate enabled services with `systemctl list-unit-files --state=enabled`, disable the unnecessary ones, confirm each removed `.wants/` link. Reference CIS Benchmark.

**DevOps**
- Image build `%post`: `for s in cups avahi-daemon bluetooth; do systemctl disable --now "$s"; done`. One-liner reduces base image attack surface.

**AI / MLOps**
- GPU training nodes: disable `gdm`, `cups`, `avahi-daemon` so the system never touches the framebuffer except to serve text login + GPU compute.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 94 — Check Service Status | Verify the post-disable state |
| Lab 95 — Start and Stop Services | `--now` flag pairs with disable |
| Lab 96 — Enable Services at Boot | The reverse operation |
| Lab 98 — Mask System Services | The stronger block when disable is insufficient |
| Lab 99 — Create and Manage systemd Unit Files | Your own units use the same disable path |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
