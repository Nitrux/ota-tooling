# OTA Architecture Targets

NUTS preserves the running kernel variant: `generic` or `znver4` on amd64, and `generic` on ARM64. The host records the architecture and kernel release before entering the update chroot. ARM64 has a single kernel path and supports its own NVIDIA module and userspace packages when NVIDIA hardware is detected, including an attached external GPU.

The OTA structure doesn't change: Packages should be under `/ota/updates` and NVIDIA packages under `/ota/nvidia`. 

Both kernel variants and their NVIDIA modules can share an archive. 

NUTS selects packages using their control metadata, installs only the selected kernel variant, and matches NVIDIA modules through their kernel-image dependencies. Shared userspace packages remain shared. NUTS accepts only packages for the target architecture and architecture-independent (`all`) packages. A kernel update on an NVIDIA machine requires matching modules for every selected kernel image. A driver-only update must match the running kernel release.

## OTA Signed Metadata

Existing unsectioned metadata and artifact defaults remain supported for amd64. An optional `[amd64]` section overrides individual fields. 

Architecture sections belong in the signed query file.

ARM64 updates require an explicit `[arm64]` section containing all these fields:

```ini
[arm64]
OTAFILE=<ARM64 OTA filename>
OTABRANCH=<mirror subdirectory>
OTASIZE=<archive size in bytes>
OTASUM=<SHA-256>
DPKG_AI_URL=<native ARM64 package-tool AppImage URL>
DPKG_AI_SUM=<SHA-256>
VAR_LIB_URL=<ARM64 package-database archive URL>
VAR_LIB_SUM=<SHA-256>
NUTS_CCU_URL=<ARM64 cleanup executable or portable script URL>
NUTS_CCU_CHECKSUM=<SHA-256>
```

`MINTARGET` and `MIRROR1`, `MIRROR2`, etc. can remain common or be overridden in the architecture section. Mirrors resolve to `<mirror>/<OTABRANCH>/<OTAFILE>`. When using `UPDATE_URL` as a mirror fallback on ARM64, it should be declared within `[arm64]` too.

The above provides the ARM64 configuration path; publishing native artifacts and the signed section enables it. Until then, ARM64 updates are refused. NUTS checks the downloaded executable architecture before execution and does not fall back to amd64 binaries on ARM64.


#### Notes

- Move and expand this information into a proper wiki and relevant articles.
