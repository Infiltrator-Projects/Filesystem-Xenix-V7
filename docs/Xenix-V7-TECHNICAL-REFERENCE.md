# Seventh Edition-derived XENIX: technical reference

## 1. Scope and evidence

This reference records the specific native format profile assigned to this repository. Binary offsets and inherited algorithms below are extracted from the [pre-separation System V family source](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4/blob/832c542d3887b53f605bf41130059d8015a7f960/native/filesystems/sysv/sysv.c#L15-L42) at commit `832c542d3887b53f605bf41130059d8015a7f960`, not an independently qualified implementation in this repository. The historical source's bounds are development profiles, not universal original-format limits. Consult the original platform documentation and independent media before claiming full compatibility.

## 2. Superblock and format recognition

The inherited layout reads a 512-byte superblock at partition byte 512; native zone size is 512 bytes. All offsets below are relative to the superblock, except the two capacity/header-size entries explicitly labelled as counts. The first data-zone field begins at offset zero (16-bit).

| Field | Offset or size |
|---|---:|
| Total zone count (32-bit) | 2 |
| Free-zone cache count (16-bit) | 6 |
| Free-zone cache entries (32-bit) | 8 |
| Free-inode cache count (16-bit) | 208 |
| Free-inode cache entries (16-bit) | 210 |
| Update time | 414 |
| Free-zone total | 418 |
| Free-inode total | 422 |
| Volume name | 428 |
| Free-zone cache capacity (entries) | 50 |
| Free-list chunk header bytes | 2 |
| State/clean marker | 440 |

Byte order: Little- and big-endian early XENIX profiles as implemented by the predecessor.

The inherited early TRS/Altos profile has no reliable magic and uses the clean byte `0x46` at 440 (zero dirty). The predecessor explicitly selects `xenix-v7-le` or `xenix-v7-be` and rejects signed System V/Tandy layouts. Retain explicit admission because V7-like headers are ambiguous.

Historical combined-provider format selector(s): 21, 22. These values are provenance, not an assigned ABI catalogue for the new provider. See [discovery](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4/blob/832c542d3887b53f605bf41130059d8015a7f960/native/filesystems/sysv/sysv.c#L620-L765) and [formatting](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4/blob/832c542d3887b53f605bf41130059d8015a7f960/native/filesystems/sysv/sysv.c#L1882-L2010).

## 3. Inode and directory representation

The inherited family engine uses 64-byte inodes: mode (0), links (2), UID (4), GID (6), 32-bit size (8), thirteen packed three-byte zone addresses (12–50), generation byte (51) and access/modification/change times (52/56/60). The assigned profile's byte order applies; the packed zone decoder is separate. Root inode is 2 in the inherited profile. Check the actual inode-table start and span before resolving inode n at table start plus 64 × (n−1). Device-special inode fields must not be treated as file extents.

Ordinary directories use 16-byte records, with a 16-bit inode number followed by 14 name bytes. Zero inode marks a free entry; a full-width name need not end in NUL. Validate dot and dot-dot and inode allocation; hard links share an inode, not duplicated storage. Historical native mode, link and timestamp conventions must be verified per profile; do not assume POSIX or R4 extensions apply.

## 4. Block mapping and allocation

Ten direct zone addresses precede single, double and triple indirect roots in the inherited engine. Indirect zones contain 32-bit addresses, so fanout is zone bytes / 4. At 512-byte zones, logical zone 138 starts double indirection (10 + 128); at 1024-byte zones, it starts at 266. Decode bounds, count ownership of metadata as well as data, and treat absent pointers according to native sparse-file semantics. Do not interpret physical host sectors as native zones.

A 50-entry stacked free-zone cache with 16-bit chunk count; preserve the early XENIX clean-state byte instead of substituting V7 or conventional XENIX state handling. On allocation the last popped free zone may contain the next cache chunk; freeing into a full cache writes a new chunk. Validate all counts, addresses and cycle freedom. Reconcile the allocated inode graph against free-zone traversal; preserve bad-block reservations and refuse ambiguous repair.

## 5. Mutation and independent provider contract

The native engine must own all applicable operations through Common V2; use bounded host I/O, exclusive durable access and explicit flush ordering. Allocate and initialise new objects before publishing references; remove references before freeing storage. Classic unjournalled metadata cannot guarantee general atomic recovery. Format the correct superblock, free list, inode table and root directory, preserving profile-specific reserved fields; publish identity only after valid structures are durable. Implement read-only freestanding operation without operating-system driver fallback. Native features unavailable in this profile must not be fabricated.

## 6. Completion and qualification

The repository is an extraction target; no independent runtime or release is established by this document. Verify the standalone descriptor and actual format profiles against original images, both read and write where applicable, with known payloads and independent tools as test-only oracles. Exercise full-width names, sparse mappings where supported, direct/indirect boundaries, free-list refill/spill, corrupt state and interrupted updates. Document exact build revision and separate hosted, freestanding, release and physical BOOT qualification. Preserve inherited source attribution.

## References

- [Pinned combined native engine](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4/blob/832c542d3887b53f605bf41130059d8015a7f960/native/filesystems/sysv/sysv.c)
- [Inherited combined technical reference](https://github.com/Infiltrator-Projects/Filesystem-SysV-R4/blob/832c542d3887b53f605bf41130059d8015a7f960/docs/SysV-TECHNICAL-REFERENCE.md)
- [Linux v6.12 System V source](https://github.com/torvalds/linux/tree/v6.12/fs/sysv) (comparison baseline; not evidence of every historical profile)
- [Common V2 ABI](https://github.com/Infiltrator-Projects/Libraries/blob/main/docs/FILESYSTEM_COMMON_ABI_V2.md)
