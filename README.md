# homelab

Kubernetes homelab managed with ArgoCD using the app of apps pattern. Helm chart versions are kept up to date via [Renovate](https://docs.renovatebot.com/).

## Infrastructure

| App | Purpose |
|-----|---------|
| ArgoCD | GitOps controller |
| MetalLB | Bare metal load balancer |
| ingress-nginx | Ingress controller (via Tailscale) |
| Tailscale | Mesh VPN and load balancer |
| cert-manager | TLS certificate management |
| trust-manager | Distributes the homelab CA to app namespaces |
| Authelia | Single sign-on |
| external-dns | Automatic DNS records via Pi-hole |
| sealed-secrets | Encrypted secrets safe to commit |
| Longhorn | Distributed block storage |
| Headlamp | Kubernetes web UI |
| csi-driver-nfs | NFS CSI driver |
| nfs-volumes | NFS persistent volume definitions |
| OpenCode | Autonomous coding agent |

## Apps

| App | Purpose |
|-----|---------|
| Sonarr | TV show management |
| Radarr | Movie management |
| Bazarr | Subtitle management |
| Prowlarr | Indexer management |
| qBittorrent | Torrent client |
| Seer | Media request management |
| Tautulli | Media server monitoring |
| Homepage | Dashboard |
| Home Assistant | Home automation |
| Matter Server | Matter/Thread bridge for Home Assistant |
| SearXNG | Private metasearch engine for Open WebUI |
