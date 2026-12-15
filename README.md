# linux_tool_script

This is my fork of [hugh712/hugh_script](https://github.com/hugh712/hugh_script), a shared set of Linux test and log-collection scripts. Most of the code here was written by Hugh Chao and other contributors. This page lists the parts I wrote.

## Scripts I wrote

All three are in [`stress/`](stress/) and must be run as root on the machine under test.

| Script | What it does | Upstream status |
|---|---|---|
| [`setup-network-reboot-stress.sh`](stress/setup-network-reboot-stress.sh) | Reboot endurance test for networking. It sets up a state file, a network check script, and a systemd service. After each boot the service waits for DNS (`nslookup`) to work, logs the result, and reboots again until the requested number of cycles is done. | Merged into hugh712/hugh_script in [PR #13](https://github.com/hugh712/hugh_script/pull/13) |
| [`rtcwake_suspend_30_times.sh`](stress/rtcwake_suspend_30_times.sh) | Suspends with `rtcwake` for 30 seconds, resumes, and repeats 30 times. After each cycle it logs `/sys/power/suspend_stats/total_hw_sleep` and Intel `pmc_core` package C-state counters, so you can see whether the system actually reached hardware sleep. | An earlier version was merged in [PR #13](https://github.com/hugh712/hugh_script/pull/13); this fork has later updates |
| [`stress_s2idle.sh`](stress/stress_s2idle.sh) | s2idle stress test that detects Intel or AMD and logs the matching residency data each cycle: `total_hw_sleep` and `last_hw_sleep` on both; on Intel, `pmc_core` SLP_S0 residency, package C-states, and substate residencies; on AMD, `amd_pmc` s0ix stats, the wakeup IRQ, low-power idle residencies, and the SMU firmware version. | Only in this fork |

## Why residency counters

A suspend that returns without errors does not prove the platform reached its low-power state. If the hardware-sleep or SLP_S0 residency counter does not go up after a cycle, the system stayed awake, even though `systemctl suspend` looked successful. These scripts log the counters every cycle so a failing cycle is easy to spot and compare across kernel or firmware versions.

## Usage

```bash
# Reboot + network check, 50 cycles (log: /var/log/network_reboot_stress.log)
sudo ./stress/setup-network-reboot-stress.sh 50

# Suspend/resume 30 times (log: hw_sleep.log in the current directory)
sudo ./stress/rtcwake_suspend_30_times.sh

# s2idle stress with Intel/AMD residency logging (optional log file name)
sudo ./stress/stress_s2idle.sh my_s2idle.log
```

For the rest of the tools in this repo (log collection, the reboot/shutdown stress framework in `stress/setup-stress.sh`, and so on), see the original repository.
