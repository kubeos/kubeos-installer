# kubeos-installer

The KubeOS installer: a framebuffer GUI that collects the answers the ISO needs
and then installs the system.

It exists because Debian's installer asks one question per screen and cannot show
a form. KubeOS wants the whole network setup on one page and the whole disk layout
on another, in the KubeOS palette, so this draws its own UI directly on
`/dev/fb0` — no X, no Wayland, no GTK, no browser.

## Pages

1. Language, country and keyboard layout
2. Network: adapter list, address/CIDR, gateway, DNS, hostname
3. Account: root password, repeat, email
4. Disk layout: disk list with sizes, then swap / root / minfree / data
5. Review, then install

## Running it

On a KubeOS live system (needs `python3` and `python3-pil`):

    kubeos-installer

Development, without a framebuffer — renders every page to PNG using sample
hardware, so it never reads the machine it runs on:

    kubeos-installer --png /tmp/preview

## Status

Phase 1: the UI and the answers. It writes `/run/kubeos-installer/answers.json`
and touches no disk. The install engine (partition, LVM, unsquashfs, GRUB) is the
next step.

## Colours

The exact values from kubeos.in (`assets/style.css` `:root`) and the dashboard:
lime `#A3F000` on `#050B05`, panel `#0B140B`, text `#F4FFE8`, muted `#8A9A7E`.
