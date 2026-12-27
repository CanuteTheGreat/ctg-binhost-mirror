# CTG Gentoo binhost: signed prebuilt packages

Prebuilt, signed Gentoo binary packages for Horcrux and Patronus systems and plain Gentoo machines. Main address: **https://binhost.errant.solutions** (this repository is its second home: the same files as GitHub release files, used automatically when the main address cannot be reached).

## Which list fits which system

| List (address) | For |
|---|---|
| https://binhost.errant.solutions/amd64/openrc | amd64, OpenRC (Horcrux, Patronus, plain Gentoo) |
| https://binhost.errant.solutions/amd64/systemd | amd64, systemd |
| https://binhost.errant.solutions/arm64/openrc | arm64, OpenRC |
| https://binhost.errant.solutions/arm64/systemd | arm64, systemd |
| https://binhost.errant.solutions/amd64/gnome | amd64 OpenRC, Horcrux GNOME editions (in addition to amd64/openrc) |
| https://binhost.errant.solutions/amd64/t2, /amd64/surface | kernel lists for Apple T2 and Microsoft Surface hardware |

## Signing key

`CTG Gentoo Binhost`, fingerprint **F41778D81FA05031383586B7F177C8887D2509D9**, key at https://binhost.errant.solutions/ctg-binhost.asc. Portage verifies every package (`verify-signature = true`).

## Set up a Gentoo machine (one command, as root)

    curl -fsSL https://binhost.errant.solutions/ctg-binhost-setup.sh | sh -s -- --features
    emerge --ask --update --deep --newuse @world

Arch and init system are detected (override with `--arch amd64|arm64`, `--init openrc|systemd`). The script writes `/etc/portage/binrepos.conf/ctg-binhost.conf` (main address, priority 10) and `ctg-binhost-github.conf` (this repository, priority 9), installs `/etc/portage/package.accept_keywords/ctg-binhost` and trusts the key. Update the system first, then install: the prebuilt packages track the current Gentoo tree.

## The GitHub copy

One release per list, tag `<arch>-<init>` (for example `amd64-openrc`). File names are flat: `/` becomes `__` and `+` becomes `_plus_`. `Packages` (the index, signed by the same key, `Packages.asc`) is uploaded last, so it never names a missing file. GitHub has no IPv6: an IPv6-only machine needs NAT64/DNS64 to use this copy; the main address works over IPv6.

## Packages that are not here

GitHub allows under 2 GiB per release file. A package of 2 GiB or more (today: `sci-misc/comfyui`, 3.5 GiB, in the amd64/openrc list) is left out of this copy on purpose. It is available only from https://binhost.errant.solutions; if that address is blocked, Portage builds it from source.
