# Filesystem-Xenix-V7

Seventh Edition-derived XENIX filesystem — independent native InfiltratorOS Common V2 provider.

## 1. Purpose and format scope

Target the predecessor's early signatureless TRS/Altos XENIX V7-derived profiles with native clean-state field and explicitly selected little-/big-endian layouts. Do not auto-identify ambiguous V7-like media or substitute conventional System V XENIX.

**Status: repository established; independent implementation pending.** The project has been separated architecturally from the [existing combined source repository](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4). Its functionality and historical qualification are not automatically inherited by this repository. No local runtime, formatter, installable package or verified release is claimed.

## 2. Implementation and integration contract

The target is a native shared object exporting the canonical `infiltrator_filesystem_api_v2` through [Common V2](https://github.com/Infiltrator-Projects/Libraries). The proposed provider identity is `xenix-v7`; the compiled descriptor, package and consumer integration must agree before publication. Implement all applicable native namespace, data, metadata, allocation, formatting, checking, recovery and relocation operations through the canonical interface, with a freestanding read profile for BOOT. Unsupported native operations must be reported explicitly. Format recognition must not claim another provider's independently assigned format. Use bounded partition-relative host I/O; no Common V1, kernel VFS/FUSE, external formatter, worker protocol, fabricated allocation or success fallback.

## 3. Source provenance and completion

The extraction starting point is [SysV-R4: native/filesystems/sysv/sysv.c](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4/blob/832c542d3887b53f605bf41130059d8015a7f960/native/filesystems/sysv/sysv.c). Preserve applicable inherited licences and notices; new project-authored code is GPL-3.0-or-later. Extract only the assigned format and retain its native variants. Validate against original-format references and independent media; record implementation completion separately from qualification. A historical combined-provider release is not a release of this provider.

## 4. Build and release policy

The intended release is a portable amd64 DEB and CPU-native source-first RUN; GitHub supplies the automatic source archive. Installation paths, technical documentation and build commands must be documented from the actual implementation once present. No package or BOOT support is currently asserted.

## Technical reference

[Native format layout and extraction reference](docs/Xenix-V7-TECHNICAL-REFERENCE.md) — field offsets, allocation and mapping semantics, identification requirements and explicit qualification boundaries.
