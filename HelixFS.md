# HelixFS — Copy-on-Write Filesystem

> **Crate:** `helix-fs` · **Path:** `fs/src/` · **~15,000+ lines** · **55+ files**

HelixFS is a modern, crash-consistent filesystem with Copy-on-Write semantics, instant snapshots, and journaling.

---

## 1. Architecture

```
┌──────────────────────────────────────────────────┐
│               POSIX-Compatible API                │
│   open · read · write · close · stat · seek       │
├──────────────────────────────────────────────────┤
│                VFS Layer                          │
│   Inode · Dentry · Namespace · Superblock         │
├──────────────────────────────────────────────────┤
│            Transaction Layer                      │
│   WAL Journal · TXN · Checkpoint · Recovery       │
├──────────────────────────────────────────────────┤
│            Metadata Layer                         │
│   B+Tree · Radix Tree · Cursor · Directory Tree   │
├──────────────────────────────────────────────────┤
│              Data Layer                           │
│   CoW · Extents · Snapshots · Clones              │
├──────────────────────────────────────────────────┤
│            Security Layer                         │
│   Crypto · Checksums · Permissions                │
├──────────────────────────────────────────────────┤
│          Cache & Block Device                     │
│   ARC · Buffer Cache · Page Cache · Disk I/O      │
└──────────────────────────────────────────────────┘
```

---

## 2. Core Types

### Identifiers

```rust
pub struct InodeNumber(u64);
pub struct BlockAddress(u64);
pub struct TransactionId(u64);
pub struct SnapshotId(u64);
```

All provide arithmetic, comparison, and `Display` implementations.

### File Types

```rust
pub enum FileType {
    Unknown,
    Regular,
    Directory,
    CharDevice,
    BlockDevice,
    Fifo,
    Socket,
    Symlink,
    Snapshot,    // HelixFS extension
    Clone,       // HelixFS extension
}
```

### Timestamps

```rust
pub struct Timestamp {
    pub sec: i64,
    pub nsec: u32,
}
```

---

## 3. VFS Layer

### Inode

```rust
pub struct Inode {
    pub ino: InodeNumber,
    pub dev: u64,
    pub ftype: FileType,
    pub mode: u32,
    pub nlink: u32,
    pub uid: u32,
    pub gid: u32,
    pub size: u64,
    pub blocks: u64,
    pub atime: Timestamp,
    pub mtime: Timestamp,
    pub ctime: Timestamp,
    pub crtime: Timestamp,    // Creation time
    pub generation: u32,
    pub flags: InodeFlags,
    pub refcount: u32,
}

bitflags! {
    pub struct InodeFlags: u32 {
        const I_DIRTY       = 1 << 0;
        const I_SYNC        = 1 << 1;
        const I_NEW         = 1 << 2;
        const I_FREEING     = 1 << 3;
        const I_DIRTY_PAGES = 1 << 4;
        const I_DIRTY_META  = 1 << 5;
        const I_LOCK        = 1 << 6;
        const I_REFERENCED  = 1 << 7;
        const I_IMMUTABLE   = 1 << 8;
        const I_APPEND      = 1 << 9;
    }
}

impl Inode {
    pub fn new(ino: InodeNumber, ftype: FileType) -> Self;
    pub fn is_directory(&self) -> bool;
    pub fn is_regular(&self) -> bool;
    pub fn is_symlink(&self) -> bool;
    pub fn is_device(&self) -> bool;
    pub fn is_dirty(&self) -> bool;
    pub fn mark_dirty(&mut self);
    pub fn clear_dirty(&mut self);
}
```

### Dentry (Directory Entry)

In-memory directory entry cache for pathname resolution.

### Namespace & Mount

Mount point management and namespace isolation.

---

## 4. POSIX API

### Open Flags

```rust
bitflags! {
    pub struct OpenFlags: u32 {
        const O_RDONLY    = 0;
        const O_WRONLY    = 1;
        const O_RDWR      = 2;
        const O_CREAT     = 1 << 6;
        const O_EXCL      = 1 << 7;
        const O_NOFOLLOW  = 1 << 8;
        const O_TRUNC     = 1 << 9;
        const O_APPEND    = 1 << 10;
        const O_NONBLOCK  = 1 << 11;
        const O_SYNC      = 1 << 12;
        const O_DIRECT    = 1 << 14;
        const O_DIRECTORY = 1 << 16;
    }
}
```

### Seek

```rust
pub enum SeekWhence {
    Set,    // Absolute position
    Cur,    // Relative to current
    End,    // Relative to end
    Data,   // Next data offset
    Hole,   // Next hole offset
}
```

### Stat

```rust
#[repr(C)]
pub struct Stat {
    pub st_dev: u64,
    pub st_ino: u64,
    pub st_mode: u32,
    pub st_nlink: u32,
    pub st_uid: u32,
    pub st_gid: u32,
    pub st_rdev: u64,
    pub st_size: i64,
    pub st_blksize: u32,
    pub st_blocks: u64,
    pub st_atime: i64,
    pub st_mtime: i64,
    pub st_ctime: i64,
}
```

### File Types (API)

```rust
pub enum ApiFileType {
    Unknown, Regular, Directory, Symlink,
    BlockDevice, CharDevice, Fifo, Socket,
}

impl ApiFileType {
    pub fn is_regular(&self) -> bool;
    pub fn is_directory(&self) -> bool;
    pub fn is_symlink(&self) -> bool;
}
```

---

## 5. Copy-on-Write Engine

HelixFS never overwrites data in place. Writes go to new blocks, then metadata is atomically updated:

```
Write("hello", block 42)
    │
    ├── Allocate new block 99
    ├── Write "hello" to block 99
    ├── Begin transaction
    ├── Update extent tree: inode → block 99
    ├── Free old block 42 (deferred until snapshot allows)
    └── Commit transaction
```

This enables:
- **Instant snapshots** — just freeze the current metadata tree
- **Atomic writes** — crash at any point = consistent state
- **Clones** — share data blocks between files

---

## 6. Journaling & Crash Consistency

### Write-Ahead Log (WAL)

All metadata changes are first written to the journal, then applied:

```
1. Begin transaction
2. Write journal records (old + new values)
3. Commit journal entry
4. Apply changes to filesystem
5. Checkpoint (mark journal entries as applied)
```

### Recovery

On mount after crash:
1. Read journal from last checkpoint
2. Replay committed-but-unapplied transactions
3. Discard uncommitted transactions
4. Continue normal operation

---

## 7. Tree Structures

### B+Tree

Primary metadata index. Used for:
- Directory entries (name → inode)
- Extent tree (file offset → block range)
- Free space tree

### Radix Tree

Used for page cache indexing (offset → cached page).

### Cursor

Iterator-style access to tree nodes with forward/backward scanning.

---

## 8. Allocation

| Allocator | Use Case |
|:----------|:---------|
| Bitmap | Block allocation tracking |
| Buddy | Contiguous extent allocation |
| Zone | Locality-based allocation |
| Free List | Quick allocation for small metadata |
| CoW | Clone/snapshot block sharing |

---

## 9. Snapshots

```
Create snapshot "v1"
    │
    ├── Freeze current metadata root
    ├── Record snapshot metadata
    └── Continue writing (CoW ensures v1 data preserved)

Access snapshot "v1"
    │
    └── Read from frozen metadata root
        └── All original data blocks still intact
```

Snapshot operations:
- Create (instant — metadata-only)
- Delete (deferred block freeing)
- Diff (compare two snapshots)
- Clone (writable snapshot)

---

## 10. Caching

### ARC (Adaptive Replacement Cache)

Balances recency and frequency for optimal cache hit rates. Better than LRU for workloads with scanning patterns.

### Buffer Cache

Caches raw disk blocks.

### Page Cache

Caches file data pages for read/write.

---

## 11. On-Disk Layout

```rust
pub const HELIXFS_MAGIC: &[u8; 8] = b"HELIXFS1";

// Superblock at block 0
pub struct Superblock {
    pub magic: [u8; 8],
    pub version: u32,
    pub block_size: u32,          // default: 4096
    pub total_blocks: u64,
    pub free_blocks: u64,
    pub total_inodes: u64,
    pub free_inodes: u64,
    pub root_inode: InodeNumber,
    pub journal_start: BlockAddress,
    pub features: u64,
}
```

Key limits:
- **Max file size:** 1 EiB (exbibyte)
- **Max filename:** 255 bytes
- **Max path:** 4096 bytes
- **Block size:** 4 KiB (default)
- **Max volume:** 1 EiB

---

## 12. Error Types

```rust
#[repr(u32)]
pub enum FsError {
    // General
    Io, NoMemory, InvalidArgument, WouldBlock, TimedOut,
    // File/Directory
    NotFound, AlreadyExists, NotDirectory, IsDirectory,
    NotEmpty, NameTooLong, SymlinkLoop,
    // Permissions
    PermissionDenied, ReadOnly, Immutable, AppendOnly,
    // Space
    NoSpace, QuotaExceeded, NoInodes, ExtentTreeFull,
    // ~60+ total variants
}

pub type FsResult<T> = Result<T, FsError>;
```

---

## 13. Module Structure

| Module | Files | Description |
|:-------|:------|:------------|
| `core/` | types, error | Fundamental types |
| `vfs/` | inode, dentry, namespace, superblock | Virtual filesystem layer |
| `api/` | handle, mount, ops, vfs | POSIX-compatible interface |
| `alloc/` | bitmap, buddy, zone, freelist, cow | Block allocators |
| `tree/` | node, btree, radix, cursor, dir | Metadata trees |
| `journal/` | wal, txn, record, checkpoint, recovery | Crash consistency |
| `snapshot/` | core, tree, diff, clone | Instant snapshots |
| `cache/` | buffer, arc, page | Caching layers |
| `compress/` | — | Data compression |
| `crypto/` | — | Encryption & checksums |
| `disk/` | superblock, layout, inode, extent, device | On-disk structures |
| `ops/` | — | High-level operations |

---

**Next:** [[Benchmarks]] · [[Module System]] · [[Architecture Overview]]
