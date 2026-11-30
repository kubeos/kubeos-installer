# kubeos-installer

The KubeOS installer: a framebuffer GUI (no X, no GTK) that collects the answers
the ISO needs and writes them to disk. It runs on the live system, started by
`kubeos-installer.service` when the kernel command line carries `kubeos.install=1`.

## Pages

1. Licence agreement
2. Language, keyboard and time — type-to-filter on every list
3. Network: adapter, address/CIDR, gateway, DNS, hostname
4. Account: root password, email, Show-password
5. Disk layout: disk, root, minfree, data
6. Review, then install

## Running it

On a KubeOS live system (needs `python3` and `python3-pil`):

    kubeos-installer

Without a framebuffer, rendering every page to PNG with sample hardware:

    kubeos-installer --png /tmp/preview

## Files

- `kubeos-installer` — the UI
- `kubeos-install-engine` — writes the answers onto the disk

## Licence

AGPL-3.0 — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). The KubeOS dashboard
is a separate work and stays Apache-2.0.
