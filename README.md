# Filesystem-Xenix-V7

## Offline engineering handbook

The [V7-derived XENIX handbook](docs/Xenix-V7.pdf) explores **Early TRS and Altos profiles**. Its 52 pages include a worked image, annotated source, field tables, I/O traces, recovery exercises and a linked index.

This documentation-only package installs `/System/Resources/Documentation/Filesystem-Xenix-V7.pdf`. The exercise selects the historical profile in the shared System V family source. There is no standalone module in this release.

Save the original PDF and extract the attached `workshop.zip`. With the Linux development tools listed in the lab, run these commands from the checkout root using a fresh study directory.

```sh
mkdir study
pdfdetach -save 1 -o study/workshop.zip docs/Xenix-V7.pdf
cd study
unzip -q workshop.zip
sh run.sh
cmp fresh.img empty.img
python3 construct.py example
cmp example.img specimen.img
```

The independent Python formatter calculates the empty image from geometry alone. The placement exercise also builds the example directly from recorded sector contents. The separate compiled exercise calculates the layout through the formatter. Both work on new regular files without network access. See `START.txt` and `ORIGIN` in the attachment for prerequisites and source revisions.

## Mandatory original operating-system compatibility

**Modern implementation; original filesystem behaviour; complete native compatibility.** This is a binding engineering requirement for this provider, not a claim that qualification is already complete.

- The authoritative target is the original on-disk format and the original operating system(s) for each supported historical version and variant. Use original specifications, manuals, reference implementations and observed original-system behaviour; a modern driver or utility is an independent oracle, not a substitute for the original system.
- Media created or modified by the Common V2 provider must be recognised and usable by the original system, and original-system media must be usable by the provider. Verify bidirectional creation, reading, writing, modification, remounting and native checking/repair wherever applicable. For non-file formats, apply the equivalent native lifecycle and semantics.
- Preserve native signatures, structures, allocation rules, metadata, names, limits, feature flags, ordering, recovery semantics and variant boundaries. Implement every applicable original feature; do not invent unsupported features or silently substitute another format. Default to the original-compatible profile; later legitimate native variants must be explicitly selected where necessary.
- Better algorithms, caching, memory management, indexing, allocation and defragmentation are encouraged only when their externally observable behaviour and resulting media remain fully compatible. No private on-disk journals, reserved-field markers, proprietary extensions or modernised format semantics. Do not consume reserved space contrary to original rules.
- The production implementation remains the canonical Common V2 shared object; no kernel VFS/FUSE, external formatter or alternate production engine may substitute for it. External implementations may be used as independent test oracles only.
- Qualification must include original-system interoperability on genuine hardware or an authentic original OS running in emulation/virtualisation, including both media origins, native limits and variants, and applicable native recovery/maintenance. Record OS/version, geometry, exact source revision, operations, evidence and limitations. Modern-tool exchange, internal tests, packaging, and publication are separate evidence; none alone establishes original-system parity. Never weaken tests or report unsupported operations as successful.
- Treat any discovered incompatibility as a defect, even after a stable release. Keep implementation completion, original-system interoperability and release status distinct; explicitly record unverified scope and do not claim full compatibility before it is demonstrated.


Seventh Edition-derived XENIX filesystem — independent native InfiltratorOS Common V2 provider.

## 1. Purpose and format scope

Target the predecessor's early signatureless TRS/Altos XENIX V7-derived profiles with native clean-state field and explicitly selected little-/big-endian layouts. Do not auto-identify ambiguous V7-like media or substitute conventional System V XENIX.

**Status: repository established; independent implementation pending.** The project has been separated architecturally from the [existing combined source repository](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4). Its functionality and historical qualification are not automatically inherited by this repository. No local runtime, formatter, installable package or verified release is claimed.

## 2. Implementation and integration contract

The target is a native shared object exporting the canonical `infiltrator_filesystem_api_v2` through [Common V2](https://github.com/Infiltrator-Projects/Libraries). The proposed provider identity is `xenix-v7`; the compiled descriptor, package and consumer integration must agree before publication. Implement all applicable native namespace, data, metadata, allocation, formatting, checking, recovery and relocation operations through the canonical interface, with a freestanding read profile for BOOT. Unsupported native operations must be reported explicitly. Format recognition must not claim another provider's independently assigned format. Use bounded partition-relative host I/O; no Common V1, kernel VFS/FUSE, external formatter, worker protocol, fabricated allocation or success fallback.

## 3. Source provenance and completion

The extraction starting point is [SysV-R4: native/filesystems/sysv/sysv.c](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4/blob/832c542d3887b53f605bf41130059d8015a7f960/native/filesystems/sysv/sysv.c). Preserve applicable inherited licences and notices; new project-authored code is GPL-3.0-or-later. Extract only the assigned format and retain its native variants. Validate against original-format references and independent media; record implementation completion separately from qualification. A historical combined-provider release is not a release of this provider.

## 4. Build and release policy

The intended release is a portable amd64 DEB and CPU-native source-first RUN; GitHub supplies the automatic source archive. Installation paths, technical documentation and build commands must be documented from the actual implementation once present. The documentation package is independent of the proposed driver and BOOT qualification.

## Technical reference

[Native format layout and extraction reference](docs/Xenix-V7-TECHNICAL-REFERENCE.md) — field offsets, allocation and mapping semantics, identification requirements and explicit qualification boundaries.
