# kubeos-installer

The KubeOS installer: a framebuffer GUI that collects the answers the ISO needs
and then installs the system.

It exists because Debian's installer asks one question per screen and cannot show
a form. KubeOS wants the whole network setup on one page and the whole disk layout
on another, in the KubeOS palette, so this draws its own UI directly on
`/dev/fb0` — no X, no Wayland, no GTK, no browser.

## Pages

1. Licence agreement — what KubeOS is licensed under, with a tick to accept
2. Language, keyboard and time — language, country, timezone and keyboard layout,
   each with type-to-filter: type the first letters and the list narrows, the way
   the Proxmox installer's country field works
3. Network: adapter list, address/CIDR, gateway, DNS, hostname
4. Account: root password, repeat, email, and a Show-password tick box
5. Disk layout: disk list with sizes, then root / minfree / data
6. Review, then install

## Running it

On a KubeOS live system (needs `python3` and `python3-pil`):

    kubeos-installer

Development, without a framebuffer — renders every page to PNG using sample
hardware, so it never reads the machine it runs on:

    kubeos-installer --png /tmp/preview

## How it runs

The ISO boots the live system with `kubeos.install=1` on the kernel command line;
`kubeos-installer.service` then starts this UI on tty1 instead of a login prompt.
There is no separate installer image: the installer runs on the same kernel and
userspace that gets installed, so there is no driver or firmware mismatch.

## Files

- `kubeos-installer` - the UI (framebuffer, Pillow, no X)
- `kubeos-install-engine` - writes the answers onto the disk

## Status

Both phases work. The engine was tested on a throwaway 5 GiB disk: GPT with
bios_grub + EFI + LVM PV, VG `kubeos-vg` with `lv-root`, the rest of the VG left
free for the data pool at first boot, 38k files copied from the live squashfs,
hostname/hosts/fstab/network written, GRUB installed for BIOS and UEFI with a
generated `grub.cfg`.

There is **no swap volume**: Kubernetes requires swap to be off, so the installer
does not create one and writes no swap entry into `/etc/fstab`.

## Colours

The exact values from kubeos.in (`assets/style.css` `:root`) and the dashboard:
lime `#A3F000` on `#050B05`, panel `#0B140B`, text `#F4FFE8`, muted `#8A9A7E`.

## Licence

kubeos-installer is part of KubeOS and is licensed under the **GNU Affero General
Public License, version 3** — the full text is in [`LICENSE`](LICENSE), attribution
in [`NOTICE`](NOTICE).

The KubeOS dashboard is a separate work and stays **Apache-2.0**, because it is
built on Headlamp and cannot be relicensed. Third-party components keep their own
licences.
