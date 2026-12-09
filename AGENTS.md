# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md



## Repository-specific

### Purpose

This formula installs and configures the Splunk Universal Forwarder. The `splunkforwarder` state includes `splunkforwarder.windows` when the `os_family` grain is `Windows`, and `splunkforwarder.elx` for every other OS. On Linux, `splunkforwarder.elx` opens outbound firewall ports (`client_out_ports`) with `firewall-cmd`, installs the RPM from `package_url`, manages the splunk user, writes `deploymentclient.conf` and `log-local.cfg`, optionally writes `inputs.conf` from `inputs:sections`, enables boot-start, and starts the service. On Windows, `splunkforwarder.windows` installs the winrepo package named by `package`, writes the same config files, and restarts the service. Settings come from the `splunkforwarder:lookup` pillar key. The required keys are `deploymentclient` (`client_name`, `target_uri`) on both OSes and `package_url` on Linux. CI tests the `splunkforwarder` state on AlmaLinux 8 and 9 (pillar `tests/pillar/test-linux-main`) and on `windows-2019` and `windows-2022` (pillar `tests/pillar/test-windows-main`).

### Formula-specific files

- `splunkforwarder/elx/map.jinja` and `splunkforwarder/windows/map.jinja`: each OS has its own map. It sets defaults and merges the `splunkforwarder:lookup` pillar over them with `salt.pillar.get(..., merge=True)`. The Windows map reads `ProgramFilesDir` from the registry to build its paths.

### Deviations from the salt-formula profile

- There is no `splunkforwarder/map.jinja`, `libmapstack.jinja`, or `parameters/` directory, so the Parameters rules of the profile do not apply. Defaults live in the two `map.jinja` files above. Only the `splunkforwarder:lookup` pillar key is merged. The `splunkforwarder` pillar key and the minion `id` are not read.
