# FleetRun
FleetRun is a minimal job orchestrator for fleets of remote machines using only SSH/SCP. It keeps a local file-queue, assigns jobs via leases, ensures remote prep (repo/deps), runs commands, heartbeats, and collects outputs. Works on any host with SSH. No agents required.
