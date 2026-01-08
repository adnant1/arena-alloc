## Arena Allocator (C)

A lightweight **arena (region) memory allocator** implemented in C that enables fast, predictable memory allocation by carving memory sequentially from a single pre-allocated block.

Instead of frequent `malloc`/`free` calls, memory is allocated linearly and reclaimed in bulk by rewinding or clearing the arena.

---

### Key Features

- Single contiguous allocation (header + backing memory)
- **O(1)** allocation via pointer bumping
- Optional zero-initialized allocations
- Stack-style memory rewind (`pop`, `pop_to`)
- Full arena reset without individual frees
- Pointer-sized alignment guarantees

---

### When to Use

- Short-lived or scoped allocations
- Parsers, compilers, and game-style workloads
- Performance-critical paths where allocation overhead matters
- Situations with clear memory lifetime boundaries
