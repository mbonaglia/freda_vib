# Unattended vibration runs (VIB-001)

Scripts used on 11-16 Dec 2026 to record the FREDA accelerometers and camera telemetry unattended,
switch the AVR and step the pulse tube (PT) frequency. They run on the lab Windows PC with the
`freda-lab` package (`fredalab`, its venv in `C:\Users\marco\git\freda-lab\.venv`) and
`record_freda.py` from this repo. Paths are those of that PC: adjust before reuse.

| File | What it does |
|---|---|
| `plan.py` | Run plan (`run_plan.json`) and AVR schedule in absolute UTC: every script can be restarted and resyncs. |
| `run_plan.example.json` | Plan template: run dir, end time, single-axis sensor axis, AVR blocks, idle AVR state, PT window. |
| `preflight.py` | GO/NO-GO checks before a run: camera Operational, PT 80 K, lock free, WebDAQ job acquiring and rotated by vibspec, disk space. |
| `supervisor.py` | Keeps recorder, telemetry logger and AVR cycles alive until the plan ends; writes `status.json`. |
| `install_tasks.ps1` | Registers the supervisor in Task Scheduler (at log-on and every 5 min), so a reboot only costs minutes. |
| `avr_cycles.py` | Switches the AVR (`exec ptvib start|stop` through the CCF, inside the fredalab lock) as the plan says; re-reads the plan every minute. |
| `watchdog.py` | Checks run health (data growing, WebDAQ rotation, camera, PT, AVR vs plan) and exits non-zero on a problem. |
| `cam_probe.py` | Runs on the workstation: one short extra connection to the C-RED One CLI to send one command (`set ptfrequ N`). |
| `pt_sweep.py` | PT frequency sweep: list of frequencies, AVR off/on at each, back to 47 Hz at the end or on any problem. |
| `pt_night2.py` | Holds a non-default PT frequency overnight, reached in 1 Hz steps (each held until PT is within 80 +- 0.03 K for 3 min); returns to 47 Hz on PT > 80 +- 0.1 K or power > 60 W for > 60 s, or camera not Operational. |

Safety rules followed:

- PT frequency only within the ESO-approved 42-52 Hz, never `save` (the camera boots at its saved 47 Hz).
- Change the frequency in steps of 1-2 Hz: a single 47 -> 42 Hz jump drove the PT controller to
  80.16 K and the PT power to 66 W within 2 min (15 Dec 2026).
- Never `exec redovacuum`, never getter regeneration, no CCF restarts.
- The WebDAQ is only read; vibspec (on the lab PC) must be running to rotate the job, or the WebDAQ
  disk fills (it did on 16 Dec 2026, ~2 h after vibspec stopped).
