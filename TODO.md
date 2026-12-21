- [x] Remove redundant packages from Raspberry PI Lite
- [x] Add k3s master nodes
- [x] Add k3s worker nodes
- [ ] Setup Kube VIP to share IP between master nodes: https://gemini.google.com/app/6d91608318b9f203
- [ ] Ensure master and worker nodes are properly configuered through Kube VIP
- [ ] Get k3s access from outside cluster 
```sh
scp admin@192.168.0.41:/etc/rancher/k3s/k3s.yaml ~/.kube/config
sed -i 's/127.0.0.1/192.168.0.41/g' ~/.kube/config
```
- [ ] Taint nodes in accordance to their group
- [ ] Add ability to access through Rancher
  - [ ] Look at ways that we can add an account that can do some things that might be relevant for me
- [ ] Look at how much memory I have available and look at how I get the most out of my dev nodes:
  - [ ] Telemetry
  - [ ] Logging
  - [ ] Gitea (or the open source version)
  - [ ] Build-servers
  - [ ] File-storage driver