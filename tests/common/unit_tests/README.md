# Unit Tests for tests/common/unit_tests

This directory contains unit tests for modules under `tests/common`.

## Running Unit Tests

### Run all unit tests in this directory
```bash
# From repository root
python3 -m pytest --noconftest tests/common/unit_tests/ -v
```

### Run a specific test file
```bash
python3 -m pytest --noconftest tests/common/unit_tests/fixtures/unit_test_conn_graph_facts.py -v
```

### Run a specific test case
```bash
python3 -m pytest --noconftest \
  tests/common/unit_tests/fixtures/unit_test_conn_graph_facts.py::test_get_graph_facts_matches_graph_group_for_trim_and_non_trim_inventory \
  -v
```

## Why `--noconftest`

`tests/conftest.py` pulls in integration-test dependencies (for example, `paramiko`) that are not needed for these isolated unit tests. Using `--noconftest` keeps the run lightweight and avoids unrelated import failures.

If your environment has the full sonic-mgmt test dependencies installed and you intentionally want global fixtures, you can remove `--noconftest`.

### DHCP relay cleanup regression

`unit_test_dhcp_relay_cleanup.py` exercises both DHCP relay cleanup blocks with
independent selected/standby relay modes, single/dual-ToR topologies, and config,
readiness, and socket failures. It extracts the cleanup code via `ast` to avoid
testbed dependencies; physical packet forwarding still requires a dual-ToR run.

```bash
python3 -m pytest --noconftest --confcutdir=tests/common/unit_tests \
  tests/common/unit_tests/unit_test_dhcp_relay_cleanup.py -v
```

The `--confcutdir` option also prevents collection of parent package setup that
imports Linux-only testbed utilities.

## Requirements

- Python 3
- `pytest`
- `unittest.mock` (built into Python standard library)

## BMC cooling-aware startup regression

`unit_test_bmcctld_startup.py` executes the startup assertions and power-loss test
method via AST without importing Linux/testbed dependencies. It covers both
air-cooled startup paths, liquid-cooled boot-relative delay thresholds, missing
or malformed evidence, reboot/health failures, platform API JSON boolean type checking,
and PDU outlet restoration after individual controller exceptions.
PDU resolution uses strict complete-wiring checks: lookup errors abort before
configuration access, and PSU fallback requires confirmed absence of wiring.
Approved SKUs dispatch through `PSU_POWER_CYCLE_HANDLERS`; handler preflight
returns a platform-specific command without cycling, leaving execution and
recovery verification to the shared cycle helper.
The startup test calls the selected handler directly before changing configuration;
the shared cycle helper also resolves an approved handler before issuing its command.
If no approved handler exists, the shared helper logs a warning and returns without
device operations; the startup test continues to skip unsupported unwired SKUs before mutation.
Handlers use `@register_psu_power_cycle(hwsku)` for exact, case-sensitive SKU
registration; duplicate registrations fail rather than replacing an approved handler.
It also exercises BMC-only cold reboot with an explicit nonzero delay, verifies
positive delay-bypass and host-isolation evidence, and checks configuration
restoration on success and failures. Failed or malformed delay snapshots must
abort before configuration changes, cleanup, or reboot.
Physical startup behavior still requires a BMC chassis with a wired PDU or the
allowlisted full-system PSU cycle API.

The PSU command runs synchronously. A disconnect is logged, but shutdown,
SSH recovery, and changed boot IDs on both devices are still required.
A blocked SSH call can delay shutdown observation and miss the shutdown window;
the helper does not provide process-tree cancellation.

```bash
python3 -m pytest --noconftest --confcutdir=tests/common/unit_tests \
  tests/common/unit_tests/unit_test_bmcctld_startup.py -q
```

## PTF daily TACACS provisioning regression

`helpers/unit_test_ptf_tacacs_provisioning.py` loads the topology task YAML and
evaluates its conditions for Docker networking enabled, disabled, and unset.
It covers both `add-topo` and `renumber-topo`, preserves the PTF-only scope and
MAC-change guard, and checks delegation to the PTF management address.
These isolated checks require `PyYAML` and `Jinja2`; they do not start a daemon
or replace a live testbed run.

```bash
python3 -m pytest --noconftest --confcutdir=tests/common/unit_tests \
  tests/common/unit_tests/helpers/unit_test_ptf_tacacs_provisioning.py -q
```
