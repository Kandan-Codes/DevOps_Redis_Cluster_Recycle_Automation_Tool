# Redis Cluster Lifecycle Management Tool

[cite_start]This project provides an automated Command Line Interface (CLI) tool called `redis-tool` that wraps Ansible to provision, operate, and perform rolling upgrades on a 6-node Redis Cluster running inside local Podman containers [cite: 2, 24, 27-28].

## Prerequisite Verification Checks
[cite_start]The tool automatically runs prerequisite environmental verification checks as its very first action upon receiving any command execution request [cite: 175-176]:
* [cite_start]**Container Runtime**: Verifies if Podman (preferred) or Docker Engine is present on the host system [cite: 177-178].
* **Ansible**: Confirms `ansible-playbook` is available and at version 2.14+.
* [cite_start]**Auto-Installer (Stretch Goal)**: If a prerequisite tool is missing, passing the `--auto-install` flag will prompt for confirmation and install missing tools automatically [cite: 195-196].

---

## Project Structure Map
```text
submission/
├── ansible/                # Core Ansible config directory
│   ├── ansible.cfg         # Custom Ansible behaviors and path routes
│   ├── inventory/          # Target node host maps
│   │   └── hosts.ini       # Cluster container nodes inventory configuration
│   └── playbooks/          # Domain lifecycle playbook manifests
│       ├── data_seed.yml   # Deterministic key injection configuration
│       ├── data_verify.yml # Post-upgrade key matching audit sequence
│       ├── provision.yml   # Multi-node software setup and cluster formation
│       ├── status.yml      # Live topology metrics dashboard
│       └── upgrade.yml     # Multi-stage rolling deployment loop
├── infra/                  # Infrastructure simulation folder
│   ├── authorized_keys     # Host automation SSH lock configuration
│   ├── compose.yml         # 6-node static IP subnet container design configuration
│   └── Containerfile       # Base Ubuntu SSH server execution recipe
├── logs/                   # Structured transactional operational logs
│   └── operation_log.txt   # Operation runtime events log
├── output/                 # Terminal lifecycle execution capture reports
│   ├── data_seed_output.txt# Record of key generation results
│   ├── status_output.txt   # Capture of the cluster status dashboard
│   └── verify_output.txt   # Final verification output snapshot
└── redis-tool              # Parent CLI interface executable shell wrapper script



How to Run Each Command

1.Bring Up the Infrastructure
Navigate to the infrastructure folder and start the 6 simulated target server nodes:
  cd infra/
  podman-compose up -d --build
  cd ..

2. Provision the Redis Cluster
Install the exact version of Redis from source and establish the primary cluster topology matrix : 
   ./redis-tool provision version 7.0.15 --masters 3-replicas-per-master 1

3. Populating Test Datasets (Seed)Inject 1,000 reproducible, deterministic key-value pairs utilizing a predictable SHA256 checksum verification scheme:
   ./redis-tool data seed --keys 1000

4. Readback Verification CheckPerform live database segment route iterations to fetch and match active data blocks to establish baseline health states : 
   ./redis-tool data verify

5. Check Live Cluster Topology StatusExtract a clean dashboard overview outlining active nodes, roles, memory constraints, and cluster connectivity statuses :
   ./redis-tool status

6. Perform a Zero-Downtime Rolling UpgradeSafely upgrade the active database systems across all cluster node instances seamlessly from version 7.0.15 directly to version 7.2.6 : 
   ./redis-tool upgrade-target-version 7.2.6 -strategy rolling

7. Run Comprehensive Post-Migration Health ValidationsRun a complete system audit cycle checking slots allocation health, data matching counts, and version uniformity . 
   ./redis-tool verify -full
   
   
   
 Rolling Upgrade Implementation Strategy
 
 The upgrade strategy achieves zero visible client downtime by executing code replacements across processing loops one by one using a structured order:
 
 Stage 1: Backup Replica Instances
 
 The playbook targets the backup replica instances (redis-node-4, 5, and 6) first. Because these nodes do not actively own key slots, they can be safely compiled, updated, and restarted sequentially without creating service failure exceptions . Ample initialization delays allow replicas to synchronize transactions back to the matrix before moving to the next node .  Stage 2: Primary Master InstancesTo update primary master instances without losing traffic data, the engine applies controlled live failover operations:
 The playbook dynamically targets the primary master node's corresponding updated replica node.
 It sends a cluster-managed failover execution message (CLUSTER FAILOVER) to trigger a fast swap matrix change.
 The replica promotes itself to a master state, shifting data processing lines seamlessly with zero dropouts.
 The old master shifts to a safe backup replica role, where it can be shut down, compiled with version 7.2.6, and  updated safely .  
 
 Assumptions, Trade-offs & Limitations
 
 Systemd Service Isolation Boundary: Lightweight local containers lack full system management features (systemd). Consequently, the automation framework starts and stops processes directly using background tasks mapping process states to process ID files.
 
 Network Binding Paths: Because container networks are separated from the main computer, direct connections can time out. The workspace loops lookups via specific mapped ports on the host system (localhost:2221-2226) to ensure Ansible always has a clear path to connect.

