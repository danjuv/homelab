# homelab

Kubernetes homelab managed with ArgoCD using the app of apps pattern. All apps are defined in `k8s/argocd/apps/` and synced automatically.

Helm chart versions are kept up to date via [Renovate](https://docs.renovatebot.com/).

## Infrastructure

| App | Purpose |
|-----|---------|
| ArgoCD | GitOps controller |
| MetalLB | Bare metal load balancer |
| ingress-nginx | Ingress controller (via Tailscale) |
| Tailscale | Mesh VPN and load balancer |
| cert-manager | TLS certificate management |
| trust-manager | Distributes the homelab CA to app namespaces |
| Authelia | Single sign-on ([auth.home.lab](https://auth.home.lab)) |
| external-dns | Automatic DNS records via Pi-hole |
| sealed-secrets | Encrypted secrets safe to commit |
| Longhorn | Distributed block storage |
| Headlamp | Kubernetes web UI ([k8s.home.lab](https://k8s.home.lab)) |
| csi-driver-nfs | NFS CSI driver |
| nfs-volumes | NFS persistent volume definitions |
| OpenCode | Autonomous coding agent; opens PRs from background tasks |

## Apps

| App | Purpose | URL |
|-----|---------|-----|
| Sonarr | TV show management | [sonarr.home.lab](https://sonarr.home.lab) |
| Radarr | Movie management | [radarr.home.lab](https://radarr.home.lab) |
| Bazarr | Subtitle management | [bazarr.home.lab](https://bazarr.home.lab) |
| Prowlarr | Indexer management | [prowlarr.home.lab](https://prowlarr.home.lab) |
| qBittorrent | Torrent client | [qbt.home.lab](https://qbt.home.lab) |
| Seer | Media request management | [overseerr.home.lab](https://overseerr.home.lab) |
| Tautulli | Plex/media server monitoring | [tautulli.home.lab](https://tautulli.home.lab) |
| Homepage | Dashboard | [home.lab](https://home.lab) |
| Home Assistant | Home automation | [homeassistant.home.lab](https://homeassistant.home.lab) |
| Matter Server | Matter/Thread bridge for Home Assistant |  |
| SearXNG | Private metasearch backend for Open WebUI web search |  |

## Structure

```
k8s/
  argocd/apps/    # ArgoCD Application manifests (one per app)
  admin/          # Helm values and config for cluster infrastructure
  apps/           # Helm values and config for workloads
```
