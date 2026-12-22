# Raspberry PI kubernetes home-setup

For no reasons but learning about new technologies, I have decided to build a home-cluster. I currently deploy 8 raspberry PI's (5x rpi4 + 3rpi5). I intend to expand to 13 pieces down the line. They're connected through a UniFi 16-port switch, and access internet through a 5G router.

The 5G router is clearly a bottleneck in the setup, but found a spot where the router has line-of-sight and spectacular reception, comparable to what you'd expect from applying an external antenna.

## Cluster Design
The system is split into three sections:
- 3 dev nodes (rpi4 8gb)
- 2 compute nodes (rpi4 8gb)
- 3 data nodes (rpi5 8gb)

The compute and data nodes resemble a production environment and I intend to build a smaller but similar environment with future upgrades. They all share the same cluster, and each group of nodes have a single node that is a part of the kubernetes control plane. I cannot dedicate nodes to only handling control plane work, so to avoid work on certain areas of the cluster to overwhelm the control plane tasks, I've decided to distribute it to each type of load.

All 8 nodes have SSD's attached. RPI5 use top-hats and RPI4's use USB-to-NVME adapters. The dev nodes have a 2tb SSD each, the compute nodes 256gb each and the data nodes 512gb each. I decided to dedicate the largest SSD's to the dev nodes, as they will store code, artifacts, logging, telemetry and fileshares. If I ever run out of space on the rpi5's, then I'll upgrade.

## Commands

Here are relevant commands:

```sh
# Check status
ansible all -m ping

# Run playbook
ansible-playbook -i inventory/hosts.ini playbooks/01-bootstrap.yml

# Configure and verify time synchronization
ansible-playbook -i inventory/hosts.ini playbooks/ntp.yml

# Install WireGuard on rpi5-1
ansible-playbook -i inventory/hosts.ini playbooks/wireguard.yml

# Run a 60-minute simultaneous CPU, memory, and disk stress test
ansible-playbook -i inventory/hosts.ini --forks 8 playbooks/stress-test.yml

# Prepare system prerequisites
ansible-playbook -i inventory/hosts.ini playbooks/site.yml

# Shutdown
ansible-playbook -i inventory/hosts.ini playbooks/shutdown.yml
```

The stress test installs `stress-ng` if needed, then runs CPU, memory, and root-disk load on every node in `k3s_cluster` concurrently for 60 minutes. Run it during a maintenance window: it can make cluster services slow or unavailable. It reports temperatures and, when `vcgencmd` is installed, firmware throttle flags before and after. This is a high-load stability test, not a direct measurement of power draw in watts.

K3s is brought up in stages rather than through `site.yml`. Run the playbooks from the `ansible` directory:

```sh
# Bootstrap rpi4-1 with the API VIP in its TLS certificate
ansible-playbook playbooks/02-k3s-masters.yml

# Advertise the API VIP from the first server
ansible-playbook playbooks/03-kube-vip.yml

# Join the remaining control-plane servers, then the worker nodes
ansible-playbook playbooks/04-k3s-additional-masters.yml
ansible-playbook playbooks/05-k3s-workers.yml
ansible-playbook playbooks/06-cluster-placement.yml
```

Kube-VIP is configured for API VIP failover only; it does not provide LoadBalancer IPs for Kubernetes services. The staged playbooks are not run by the base-prerequisites command.


## Installing a new node

Adding a new node requires:
- Burning it with Raspberry PI Imager
  - Usr: admin
  - Pwd: same as others
  - Add public key of Macbook
  - Disable Wifi, and pwd login
  - Change hostname to rpi4-X or rpi5-X (e.g. rpi4-2) depending on version and number
- Assign static IP on home router
- Add node to ansible inventory and run playbook
