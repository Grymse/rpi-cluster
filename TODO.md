# Cluster TODO

Consider whether to add Longhorn to distribute/duplicate reads/writes across all dev nodes.
Read about how the storage issue is typically handled. What are the options and what option
are we going with.

## Bootstrap services
- [ ] Setup Gitea
- [ ] Setup Flux GitOps

## Add services
- [ ] Add auth (Authelia or Authentik) or something else. Consider options
- [ ] add act-runner
- [ ] Make Gitea depend on auth controller
- [ ] Choose logging and telemetry services


## Platform services
Consider this:
- [ ] Measure available memory, CPU, and storage by node group and set a
  resource budget for cluster services and workloads.
- [ ] Plan and deploy build servers.
- [ ] Choose and deploy a file-storage driver.

## Optional security housekeeping

- [ ] Decide whether to stop tracking `ansible/inventory/group_vars/all/vault.yml`.
  It remains in Git history; the ignore rule does not untrack an already-tracked
  file. The encrypted file and its history are being retained by choice for now.

## Completed

- [x] Remove redundant packages from Raspberry Pi Lite.
- [x] Bootstrap the first K3s server with the API VIP in its TLS SAN.
- [x] Join the other two K3s servers through the VIP.
- [x] Deploy Kube-VIP through Ansible on all three control-plane nodes.
- [x] Reboot-test `rpi4-1` failover: the VIP and leader lease moved to `rpi5-1`,
  the API and etcd readiness checks passed, and `rpi4-1` rejoined successfully.
  - [x] Join the five worker nodes to K3s through the API VIP:
  `cd ansible && ansible-playbook playbooks/05-k3s-workers.yml`
  (`rpi4-2`, `rpi4-3`, `rpi4-5`, `rpi5-2`, and `rpi5-3`).
- [x] Verify all eight nodes are `Ready`, workers use the API VIP, and the
  embedded-etcd readiness check passes.
- [x] Configure `kubectl` on the Mac to connect to
  `https://192.168.0.200:6443`. Retrieve the admin kubeconfig securely, set
  its permissions to `0600`, and verify access with `kubectl get nodes`.
- [x] Decide how workloads should be placed across the dev, compute, and data
  node groups; apply the corresponding labels and any necessary taints through
  Ansible, then verify scheduling and tolerations.

