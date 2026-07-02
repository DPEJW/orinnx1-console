# orinnx1-console

Single-file HTML node console for the Orin NX dev box (`orinnx1`, 192.168.1.180) — an
"industrial telemetry" style dashboard covering node specs, SSH access, vision-backend
control, nvpmodel power-profile switching, live telemetry (CPU/thermal/mem/storage/network/
camera), and an expandable filesystem browser.

The dashboard polls a small on-device agent (`~/orin-agent/agent.py` on the Orin, serving
`:9180`) for live data, and falls back to a simulated view if the agent is unreachable.

Everything lives in `index.html` — no build step, just open it in a browser.
