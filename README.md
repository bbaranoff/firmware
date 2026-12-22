# firmware

The OsmocomBB target firmware of the bench (Calypso, `board/compal_e88/layer1.highram.elf|.bin`),
loaded by `qosmocon -m romload -k layer1.highram.elf layer1.highram.bin` (qosmo).

## Package (.deb, Ubuntu 24.04)

    https://github.com/bbaranoff/osmo-operator/releases/download/debs-19042026/osmo-build-calypso-firmware_0.git.cb97f3f.noble_amd64.deb

Installs into `/opt/GSM/firmware`. Sums: `SHA256SUMS` in the same release.
Osmocom publishes no firmware package (its `osmocom-bb-*` packages are host tools only).

## GPRS

`board/compal_e88/layer1-gprs.highram.bin|.elf`: layer1 with the PDCH (CS-1, blocks passed to `modem` of
osmocom-bb), loaded by `interface instance N gprs`. Built from osmocom-bb with
`patches/osmocom-bb-firmware-gprs.patch`; the images `layer1.highram.*` (telephony) do not have it.
