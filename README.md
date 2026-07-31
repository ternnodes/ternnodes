# ternnodes

<p align="center"><img src="assets/logo.png" width="180" alt="ternnodes logo"></p>

Independent validator operator. Bare-metal and cloud nodes, CometBFT and EVM
chains, monitoring-first operations.

**Focus**
- Tendermint/CometBFT validator operations
- EVM execution + consensus clients
- Prometheus/Grafana observability, alert fatigue reduction
- Key management, remote signing, cold backups
- Automation: Ansible, Docker, systemd

**Running on**
- Self-hosted bare metal (Ubuntu LTS, hardened)
- Hetzner / OVH for sentries and RPC tiers
- Separate signing host, no public exposure

Sentries in front, signer kept cold and off the public path. Reach me through
issues in any of the repos below.
