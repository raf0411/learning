# Multi-service loop (2026-12-01)

> **Status: not pursued.** The learner doesn't need multiple services per run.
> It's documented as README limitation 9 instead. Kept for reference only.

**Goal:** make this work:

```text
bin/sysprobe.sh samples/good.log docker tailscaled ssh cloudflared
```

At the moment everything after `docker` is **silently ignored**, because the
script only reads `$2`.

**The plan:** turn the service logic into a **function** that reports *one*
service, then call it in a **loop** for every service argument.

Write your answers in the `TODO` blocks. Don't worry about perfect syntax; I'll
review before anything runs. Hints are at the bottom if you get stuck. Try
first.

---

## Two new pieces of syntax

| Syntax | Meaning | For `sysprobe.sh good.log docker ssh` |
| --- | --- | --- |
| `"$#"` | how many arguments were given | `3` |
| `"${@:2}"` | every argument **from the 2nd onward**, each kept as its own word | `docker` `ssh` |

You already know `for x in "$@"; do … done` from Phase 11. `"${@:2}"` works
the same way, minus the log file.

---

## Current code (homelab version)

### Part that works out the service (lines 62–80)

```bash
service="$2"
if [ -z "$service" ]; then
    service_line="Service: not requested"
elif ! command -v systemctl > /dev/null; then
    service_line="Service: unavailable"
else
    state=$(systemctl is-active "$service")
    svc_status=$?
    if [ "$svc_status" -eq 4 ]; then
        service_line="Service: $service not found"
    else
        service_line="Service: $service $state"
        if command -v journalctl > /dev/null; then
            journal_lines=$(journalctl -u "$service" -n 3 --no-pager)
        else
            journal_lines="unavailable"
        fi
    fi
fi
```

### Part that prints it, inside the `{ … } | tee` block (lines 100–103)

```bash
printf '== Service ==\n'
printf '%s\n' "$service_line"

if [ -n "$journal_lines" ]; then printf 'Recent journal:\n%s\n' "$journal_lines"; fi
```

**Why this can't just be wrapped in a loop:** `service_line` holds *one*
value. In a loop, each service would overwrite the previous one, and only the
last would be printed. So the new function should **print** its lines directly
instead of storing them in variables.

---

## Part 1: the function (replaces lines 62–80)

Name it `service_report`. It gets **one** service name as its first argument
(inside a function, `$1` means the *function's* first argument, not the
script's). It prints:

| Situation | Prints |
| --- | --- |
| no `systemctl` on the machine | `Service: unavailable` |
| `systemctl is-active` exits 4 | `Service: NAME not found` |
| otherwise | `Service: NAME STATE`, then `Recent journal:` and the last 3 journal lines (or `unavailable` if there's no `journalctl`) |

The "not requested" case is **not** in here, because the loop handles that.
Most of the existing lines can be reused. The main change is replacing
"set a variable" with "`printf` it now".

```bash
TODO: write service_report here
```

---

## Part 2: the loop (replaces lines 100–103)

Print the `== Service ==` header. Then:

- if there are **no** service arguments (`"$#"` is less than 2), print
  `Service: not requested`;
- otherwise, call `service_report` once for each argument in `"${@:2}"`.

```bash
TODO: write the Service section here
```

---

## Part 3: test case 17

Use two made-up names, so the test works on any machine:

```text
bin/sysprobe.sh samples/good.log nosvc1 nosvc2
```

**PASS** if the output contains **exactly 2** lines matching
`^Service: .* not found$`. You've used `grep -c` (count matching lines) before.
Save the count in a variable, then compare it with `-eq`.

**Prediction first:** with the *current* code (before your change), what number
would `grep -c` give, and would case 17 PASS or FAIL?

```text
TODO: prediction
```

```bash
TODO: write case 17 here
```

---

## Hints (only if stuck)

<details>
<summary>Hint 1: function shape</summary>

```bash
name() {
    # $1 here is the function's own first argument
    ...
}
```

Use `return` to leave the function early (like `exit`, but only leaves the
function, not the script).

</details>

<details>
<summary>Hint 2: printing a journal under a header</summary>

The old line already does it:
`printf 'Recent journal:\n%s\n' "$journal_lines"`. You can put
`"$(journalctl …)"` directly where `"$journal_lines"` was.

</details>

<details>
<summary>Hint 3: loop shape</summary>

```bash
for service in "${@:2}"; do
    ...
done
```

</details>
