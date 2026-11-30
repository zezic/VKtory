# The title crash at rva 0x4e9b578 / 0x4e9b54a / 0x4e9b645

Branch greenfield/fix-title-crash (worktree <checkout>). Runs:
`<scratch>/crash/run.sh <abs dir>` (EXTRA=env, WORLD_SECS, GPU_RUN_MSG; it
waits inside the lock for 19 GB and copies the newest pipeline cache). Runs c1-c27 in
`<scratch>/crash/`.

## Current state (2026-11-27, after c27)

- **What it is:** a use-after-release of a title upload chunk's node list. Each node is
  `{next, command-allocator wrapper, generation}`; when the title takes a chunk for reuse it
  walks the list and calls `allocator->Reset()` through each wrapper (title+0x4e9b480 ->
  +0x4e9b530). A broken wrapper pointer crashes the walk at +0x4e9b54a, +0x4e9b578 or +0x4e9b645.
  Seen at node+8: 0xd_00000000 (c14, c22, c24), 0x1_00000000 (c15, r9), 0xd_00458d55 (c18).
  The node is broken while its chunk sits released (c18), often as the first 12 bytes zeroed
  (the size of D3D12_DISPATCH_ARGUMENTS; c6/c7, c22, c24).
- **Frequency:** 2 crashes in 6 runs of 120 s (c22-c27); about one per 2-3 world minutes in
  c15-c21. It also ends other agents' runs (perf-spikes.md, geometry.md vk38).
- **Ruled out:** our record-time GPU writes (labels, queries, copies, image destinations, exact
  write-back) and our CPU writes (timestamps, umem views and directory copies) landing in the
  chunk heap; tracker-0 tokens being "free" (every token is fence-gated); umem pool aliasing of
  the heap; DR-trapped title stores on watched heads (c16-c19); CPU stores on guarded head pages
  of released chunks (c21, 70 s).
- **Best lead:** GPU writes through the raw UAV view that starts at the heap base
  (`0xb010000+0xae00000`, raw twin `+0x200000`); the crash nodes sit at heap offsets
  0x1ca68..0x5ffe8. To check against: geometry.md's vk50 watch decoded the slot over that range
  (slot 17) as an SRV that vkback binds read-only, and found none of the culling chain's UAVs in
  0xb010000..0x15e10000; which view the c22/c24 `UAV buffer` tags name is open.
- **No fix yet.** The branch (425f895b + uncommitted scanner refinements, main merged up to
  6e1b3b97) holds diagnostics only (`chunktag`, `UMEM_ALIAS_LOG`, `set_title_base`, drwatch,
  nodewatch), all to be removed with the fix (rule 17). Done condition: 3 clean world runs with
  the zeroing count at 0.
- Next: the fourth round's "Next steps" below.

## Fourth round (2026-11-27, c22-c27): our writes into the heap tagged, tracker 0 found (current)

Branch greenfield/fix-title-crash at 425f895b + uncommitted scanner refinements (see "Tools"),
main merged up to 6e1b3b97. Runs in `<scratch>/crash/c22..c27` (no drwatch).

### Corrections to the third round

- **Token top byte 0 is not "complete at once".** The token table title+0x1468929d0 slot 0 holds
  the static tracker title+0x1475e0e98 (c23/c24: slot 0 = title base + 0x75e0e98, its queue byte
  at +8 is 0). Tracker layout as for slots 1-4: +0x10 fence object, +0x18 cached completed value,
  +0x30 next value to signal. The release at title+0x1402a4478 passes `bzhi(next, 56)`, i.e. "done
  once tracker 0's fence reaches its next signal", a proper GPU gate. All five trackers' fences are
  queue signals through vkback (c24: tracker 0 fence 0x76cf60, 12,434 queue signals in the run,
  completed 0x3224 vs next 0x3238; slots 1-4 likewise). *Measured.*
- So chunk reuse is fence-gated for every token we saw, and vkback's signals are reached in
  timeline order after the work submitted before them (`signal_now` takes `submitted_serial()`,
  live.rs). A late GPU write into a released chunk needs work that runs after the signal that
  follows it, which the in-order single queue does not do. *Read; no counterexample measured.*

### Measured (c22-c27, `VKB_CHUNKTAG=1`)

- **Our side writes almost nothing into the chunk heap.** In the world: no label write, query
  resolve, copy or image destination, exact write-back, timestamp, umem view or directory copy
  lands in the heap. The only tags: ~9 UAV descriptor writes per run of one raw buffer view that
  starts at the heap base (c22/c24: `0xb010000+0xae00000`, raw twin `+0x200000`), and root views
  (1,100-1,300 per run, almost all before the world, start addresses near chunk tops, e.g.
  `..f270`; their SRV/UAV kind is unknown on our side). *Solid for "our record-time writes";
  descriptor-time tagging of UAVs says nothing about when the shaders write through them.*
- **The crash node is always near the heap start**, the range that UAV covers: c15 chunk 0
  (+0x1ca68), c18 chunk 0 (+0x1ff78), c22 and c24 both the *same* node, chunk 2's top node
  `0xb06ffe8` (heap base 0xb010000 in both). c24's node: `{0, 0xd_00000000, 0x3c000000_0000015f}`
  with `0xd_00000000` also at `0xb06ffe0`; c22's: `{0, 0xd_00000000, 0x44b40000_000000c5}` amid
  floats (-1.0, 1.0, 1440.0). The first 12 bytes zeroed (next + object low dword) is the c6/c7
  form again (size of D3D12_DISPATCH_ARGUMENTS). *Measured, 4 crashes.*
- Reuse distance (release -> take) against GPU latency (submit -> completion seen), c27, 240 s:
  release->take <100 ms: 50, 100-300 ms: 1,798, 0.3-1 s: 2,010, 1-3 s: 3,619, more: 4,493;
  submit->done <10 ms: 5,218, <30: 763, <100: 13, <300: 2, <1 s: 15, 1-3 s: 27. Free records never
  fewer than 152 of 216. *Measured.* (A few submits take 1-3 s: worth a look on its own.)
- **The record scanner's "broken head" events (c24-c26: 362, 576, 2,000) were false.** A second
  read (c27) confirmed none (0 of 170). Takes and releases between two looks give back the same
  token (tracker 0 did not move) and head address, and the release stamp `rec+0x50` moved under
  the same token 151 times. A take of such a "broken" head never crashed (the walk at
  title+0x144e9b54a always dereferences the wrapper; the bit at title+0x1475e7620 only leads to a
  fatal loop). Lesson: a two-look scanner of title state needs a generation (here `rec+0x50`)
  and a confirming second read before it reports.
- umem aliases (`UMEM_ALIAS_LOG=1`, pool views in c25, commits and views too in c27): pool views
  of bytes another address still shows exist (0x5_002x_xxxx vs 0xe_1fxx_xxxx), none with a low
  (32-bit) address, i.e. none for the chunk heap. *Measured; c27's commit/view aliases not yet
  grepped by address.*
- Crashes: c22 (+0x4e9b54a, ~60 world s) and c24 (+0x4e9b54a); c23, c25, c26, c27 clean (120 s).

### Ruled out / open

- Ruled out: our record-time GPU writes (labels, queries, copies, image dsts, exact) and our CPU
  writes (timestamps, umem views/dir copies) as the writer; tracker-0 tokens being "free"; umem
  pool aliasing of the heap.
- Open, best lead: **GPU writes through the raw UAV view over the heap start** (base = heap base,
  title's whole upload heap as one buffer). The crash nodes sit at heap offsets 0x1ca68..0x5ffe8,
  inside its twin's first 2 MiB, and the zeroed 12 bytes look like dispatch arguments. c7 made
  every unordered view over the range read-only and still saw 12-byte zeroings, but those may have
  been dead nodes (c15: most stores hit dead nodes); a crash count with that A/B was not taken.

### Next steps

1. Find the pipelines that bind the heap-base raw UAV and what they store (RenderDoc capture or
   `VKB_MSDEBUG`; the descriptor index and pipeline come from `write_buffer`/`write_twin`; add the
   pipeline id to the `UAV buffer` tag). If they write indirect arguments into chunk memory: check
   whether the root constant or descriptor that gives them the target offset is read at GPU time
   on our side from title memory that was already reused (stale table in a reused chunk), against
   how the D3D12 path snapshots it (rule 9).
2. A/B: `VKB_NODEWATCH_RO=<heap base>:<0x1b00000>` (read-only UAVs over the chunk heap) for 3
   world runs, counting crashes (not zeroings). Crash rate now: 2 in 6 runs of 120 s.
3. Root views: carry the root parameter kind (the shader's `root_uavs`, draw.rs:1827 on the D3D12
   path) into vkback's `set_root_view`, then tag only root UAVs.
4. The done condition is unchanged. Remove `chunktag`, `UMEM_ALIAS_LOG`, `set_title_base`, drwatch
   and nodewatch with the fix (rule 17).

### Tools (this round)

- `VKB_CHUNKTAG=1` (vkback `chunktag.rs`): tags, a 2 ms record scanner (`[chunktag] ... release ->
  take`, `trackers:` lines every 10 s), `NODE ... BROKEN` only when a second read confirms it,
  `TAKEN-BROKEN`. Needs the title base: victory-gpu `set_title_base` (run.rs diagnostics) sends it
  with `OP_LIVE_WINDOW` a4. `process_vm_readv` fails with EFAULT on umem's dmabuf mappings (PFNMAP);
  the scanner reads through the pipe instead.
- `UMEM_ALIAS_LOG=1` (umem `say_aliases`): a commit, view or pool view of bytes another address
  still shows.

## History

Earlier rounds, newest first: round 3, c15-c21, c11-c14, c1-c10 (moved here from
live-bridge.md). Every number and address is kept; superseded readings are marked in place.

### Third round (2026-11-27, stopped early on the usage limit): candidate (b), our writes

Code read on greenfield/fix-title-crash (dc0cb62d, includes greenfield/main e72d11b4). No run, no
code change. *Read, not run* for everything below.

#### Every path by which vkback or victory-gpu writes title memory (standalone, VICTORY_VKBACK=2)

GPU (vkback, at GPU execution time, i.e. after the renderer thread's lag plus GPU time):
- Label writes `Write32`/`Write64`: `vkback/src/live.rs:1341-1355` -> `write_value`
  `vkback/src/lib.rs:5898` (`cmd_update_buffer` into the umem buffer, :5916). Timestamp flags 1/2
  write `gpu_clock()`/`system_clock()` at record time and push a `stamps` entry (live.rs:1354).
- Query resolves: `resolve_queries` `lib.rs:5852` (`cmd_update_buffer`, :5891); timestamp kind
  pushes `stamps` (:5876).
- Copy destinations: `copy_memory_range` `lib.rs:4998` (`cmd_copy_buffer`, :5008), used by
  `copy_buffer_region` :5838, `copy_memory` :5921 (Call::CopyMemory, live.rs:1340) and
  `copy_resource` for buffers :5926; image -> buffer in `copy_texture_region`
  (`cmd_copy_image_to_buffer` into `loc.buffer`, `lib.rs:6008`).
- Image targets placed in title memory: render/clear/copy/resolve into in-place images
  (`clear_rtv` :5639, `clear_dsv` :5666, `copy_resource` images :5952, `copy_texture_region`
  :5985/:6028, `resolve` :6048, draws through `set_targets` :5619).
- UAV writes in place: buffer UAV descriptors `write_buffer` `lib.rs:3519` (bindings 5/4 with
  the device address), raw twin `write_twin` :3599 (binding 5), typed UAV `write_texel` :3616
  (binding 3); root views `set_root_view` :5614 (raw address, SRV/UAV kind lost, length unknown).
  `VKB_NODEWATCH_RO` (`nodewatch::read_only`) nulls UAV views over a range (c7 ruled out buffer and
  texel UAVs for the older 12-byte zeroing, not for the c18 form).
- Exact-copy write-back of unaligned unordered views: `vkback/src/exact.rs:284-294`
  (`cmd_fill_buffer` / `cmd_copy_buffer` into title memory).
- Diagnostics only: `zero_range` `lib.rs:3001` (`VKB_WATCH_ZERO`). The fills/copies at
  `lib.rs:883/887/1001/1011/1037/1523/1585` target vkback's own descriptor/stride/stage buffers,
  not title memory.

CPU (victory-gpu, PE side):
- **Record-time writes:** in standalone there is no host list, so `defer_write`
  (`crates/victory-gpu/src/list.rs:2381-2392`) writes Write32/Write64 values and ResolveQueries
  results (list.rs:1530-1567) into title memory *at once, when the title records the command*.
  vkback then writes the same address again on the GPU later. (The console writes once, at GPU time.)
- **Timestamps written at completion:** vkback-unix `watcher` (`greenfield/wine/vkback-unix/src/lib.rs:571-634`)
  hands each stamp of a completed serial to the PE watcher, which writes the clock value
  (`crates/victory-gpu/src/vklive.rs:105-113`, counter `STAMPS`). This is a CPU store into title
  memory after the GPU work completed, before the fences behind it move.
- Fence values: `crate::fence::reach` (vklive.rs:120) writes HLE fence objects (object heap, not
  the chunk heap). Events: set through the same fence path.
- umem directory / zero fills: not read yet (umem/src/lib.rs, wine/umem-unix).

#### Title code facts found on the way (title image, objdump)

- The token check title+0x144dad000 has a third branch the hand-off missed: top byte 5..10 go to
  title+0x142474880 with [title+0x75e7088] (created at title+0x1424789ac); top byte 0 (and > 10)
  index the table at title+0x68929d0, whose index 0 is never filled -> complete at once.
  *Superseded (fourth round):* index 0 holds tracker 0 (title+0x1475e0e98); not complete at once.
- The take title+0x14005c280 walks the free list from the oldest record (sentinel+8) and takes
  the oldest complete record only once it has visited at least 3 records (`cmp ebp,2; jae`).
- The release title+0x1424749d0 (rcx = queue byte, rdx = list via +0x30 marked `+0x54 |= 1`,
  r8 = records via +0x38, r9 = token) pushes the records on the front of the free list and sets
  `rec+0x18` = token, `rec+0x50` = [title+0x84cedae.. 0x14a9437ac], `rec+0x28`. The top-byte-0
  caller is title+0x1402a4478 with `bzhi([title+0x75e0ec8], 56)`; [title+0x75e0ec8] is field +0x30
  of the struct at title+0x75e0e98 (who writes it: open; a full-text ref scan was started into
  <scratch>/crash/refs-e0ec8.txt).
- c18's broken value 0xd_00458d55 against the original 0xd_0458d548: the low dword reads as the
  old one shifted one nibble right with a new low nibble (bytes 48 d5 58 04 -> 55 8d 45 00). Not
  a wrapper address (odd). c15/r9's 0x1_00000000 equals the wrapper pool's ABA increment
  (title+0x142474ad5). *Guess, unmeasured.*

#### Next steps (done in round 4: `VKB_CHUNKTAG`, no drwatch)

1. Diagnostics: tag every vkback title-memory write above that overlaps the chunk heap and send it
   through the stamps channel (entries with kind >= 16) to the PE watcher; there check, at
   completion, whether the chunk's record is on the free list with a token that already counts
   as complete (top byte 0). Check the record-time `defer_write` and the completion stamps the
   same way. One short world run, no drwatch (avoids its hangs).
2. If no write lands in a released chunk: hand-off steps 1 (guard in title+0x1424749d0), 3 and 4.

### c15-c21 (2026-11-27, second session): what the "fence node" really is

Read from the title code (rule 9: the title is the reference here; the D3D12 path runs the same
victory-gpu HLE objects, so it has the same allocator/fence semantics):

- **The node is `{next, command-allocator wrapper, generation}`, not a fence.** It is pushed at
  title+0x188430 (node push): a 0x18-byte allocation from the context's cursor (0x144d9f400),
  record = `records[(node - heap_base) / chunk_size]` (globals title+0x75df1b8 heap base,
  +0x75df1c0 records, +0x75df1c8 record count (216), +0x75df1cc chunk size 0x20000, record 0x58
  bytes), `node.next = rec.head; rec.head = node`. The wrapper (0x30 bytes, pool at
  [title+0x75df220], lock-free free list with an ABA counter at +0x75df228) gets
  `allocator->vtable[0x48](callback title+0x555df10, context)`: on the console the D3D runtime
  takes command-buffer memory from the title's chunks through that callback. victory-gpu ignores
  slot 0x48 (list.rs `ALLOCATOR_FUNCTIONS` f[9] = `object::ignore`), so our command memory is not
  in the chunks; the callback pins the chunk (`rec+0x20` += 1, title+0x144d9f420) and the title
  unpins at close (title+0x14000730e), so ignoring it is balanced. *Read, not run.*
- The walk at chunk reuse (title+0x4e9b480 -> +0x4e9b530) calls **`allocator->Reset()`
  (vtable 0x40)**, not `GetCompletedValue`: for each node whose generation is newer than the
  wrapper's reset generation (`wrapper+0xc`), it locks the wrapper (`+0x10`/`+0x18`), resets the
  allocator, bumps `wrapper+8` and pushes the wrapper back to the pool. The crash forms are this
  walk dereferencing a broken wrapper pointer: +0x4e9b54a (read [W+0xc]), +0x4e9b578 (read [W]),
  +0x4e9b645 (lock xadd [W+0x18], W = 0x1_00000000).
- **Chunk reuse is gated by a GPU token at `rec+0x18`** (-2 while a context holds the chunk):
  title+0x14005c280 takes the first record off the free list (sentinel title+0x75df1d8, links at
  rec+0/+8) whose token title+0x144dad000 calls complete: top byte = queue index into the table at
  title+0x68929d0 (queues 1-4, filled at title+0x2478918..9b1, tracker `{queue, idx, fence,
  cached completed}`), complete when `fence->GetCompletedValue() - token` has bit 55 clear.
  Index 0 has no tracker, so a token with top byte 0 counts as complete at once.
  *Superseded (fourth round, "Corrections to the third round"):* slot 0 holds the static
  tracker title+0x1475e0e98, so top-byte-0 tokens are fence-gated too. Most tokens in
  the world have top byte 0 (e.g. 0x2539): they come from title+0x1402a4478, which releases with
  `bzhi([title+0x75e0ec8], 56)`, no queue byte. Title logic, the same on the console; only the
  idx 1-4 tokens depend on our fence values.

Measured:

- c15 (drwatch of c14, nodewatch): crashed at +0x4e9b645 after ~95 world s; the walked node
  `0xb62ca68 = {0xb62ffe8, 0x1_00000000, 0x10b}`: next intact, only the object field broken.
  17 NEXT-ZERO traps, all memcpy (ucrtbase) from title code into nodes of chunks already taken
  again (dead nodes). capture-tools r9 (main c51a0cb4, under RenderDoc) crashed the same way at
  world +2 s with the chunk's top node `0xadfffe8` holding object 0x1_00000000. *Solid.*
- c16-c19 (drwatch rewritten around the records: every record read every 20 ms, BAD = a listed
  node whose object is not a wrapper): c16 120 s, c17 hung at world +28 s (cause unknown, run
  ended by me), c19 180 s, all without a broken listed node. **c18 caught one:** record 0 (chunk
  0xb410000), released at 77040 ms with token 0x229d (top byte 0) and head 0xb42ff78
  `{0, 0xd0458d548, 0xe8}`; at 77098 ms, while the record still waited on the free list, the
  object field read 0xd_00458d55; the next take walked it and crashed at +0x4e9b578 (read of
  0xffffffffffffffff). So **the node is broken while its chunk sits released**, within 58 ms of the
  release. *Solid (one event).*
- Every DR-trapped store to a listed node in c16-c19 was the title's own take (+0x4e9b4ed) or
  node push (+0x188508), i.e. legitimate; no trap caught the breaking store (4 slots against
  ~230 releases a second). LOCK-ID check (two threads caching the same id at TLS+0x1454 for the
  record lock title+0x140004b40): none seen. PINS (a released record with `rec+0x20 != 0`): one
  each in c18 and c19, possibly a torn read (pins and token are read separately). *Inconclusive.*
- c20/c21: page guards (read-only page of each freshly released chunk's head until the chunk is
  taken; a write fault while the record is still on the free list is logged with its stack).
  c20 died before the world on a race in the first version (fixed: slots keep their page 1 s).
- c21 (guards fixed): 20,129 released-chunk pages guarded in ~70 world s; every write fault on
  them was the take (record already off the free list): **0 stores into a released chunk**, no
  broken listed node. Then the game **hung at world +70 s** (frames stop, scanner keeps
  running), like c17 at +28 s. c16, c18, c19 did not hang. Whether drwatch causes the hangs
  (handler spin in `unwind_here`, SetThreadContext on 110 threads every second, VirtualProtect
  churn) is open; victory-gpu's `watch` also logs every guard fault as "a title thread's fault
  not waited for" (16k lines' worth of counts), so the guards cost time there too.
  *Inconclusive.*

#### State at hand-off (c21)

- The crash is a use-after-release of a title upload chunk's node list: a node (allocator
  wrapper pointer at node+8) is overwritten while its chunk waits on the free list, and the next
  take walks it. Seen values at node+8: 0xd_00000000 (low dword 0, c14), 0x1_00000000 (c15, r9),
  0xd_00458d55 (c18). The writer is still unknown; it is not a DR-trapped title store on the
  watched heads (c16-c19) and not a CPU store on the guarded head pages in c21's 70 s, which
  leaves: (a) a CPU store in a window the tools miss (between release and our scan, < 20 ms;
  the guard is set only at the next scan), (b) a GPU write (vkback) into the chunk after its
  token was reached, (c) a store through another virtual view of the page (`title_views_of`
  reported none for node pages in c14). (b) and (c) were taken up in rounds 3 and 4.
- Frequency: crashes in c15 (~95 s), c18 (~77 s), r9 (+2 s); clean c16 (120 s), c19 (180 s),
  c21 (70 s then hang). About one crash per 2-3 world minutes.
- No fix yet. Nothing in this branch changes behaviour: all of it is diagnostics (drwatch,
  nodewatch) to be removed with the fix (rule 17).

#### Its next steps (state after round 4)

1. Not done: close window (a) by guarding the head page in the title's own release path instead
   of the 20 ms scan (hooks at title+0x1424749d0 / +0x141f75eb0, the two functions that put
   records back on the free list; they set `rec+0x18`).
2. Done in round 4 (`VKB_CHUNKTAG`): log our writes into the chunk heap (0xb410000..0xcf10000;
   the heap moves: base 0xb410000 or 0xb610000, 216 chunks of 0x20000; 0xb010000 in c22/c24)
   and match them against the chunk's release.
3. Not done: take `VICTORY_STACKS` at a drwatch hang (needs the env at start; add a trigger
   file) to see whether a thread waits in the drwatch handler.
4. Answered in round 4: tokens with top byte 0 are gated by tracker 0's fence.

### c11-c14 (2026-11-27, first session)

#### What the title does (read from the code, title image)

*Superseded (c15-c21 below):* the "fence" at node+8 is a command-allocator wrapper and the walk
calls `allocator->Reset()`; the chunk-top node write and the cursor below stand.

- `title+0x4e9b480` takes an upload chunk for reuse: `rdi` = chunk record, `rdi+0x48` = the head of
  the chunk's fence-node list. It waits on every node (`title+0x4e9b4b2` loop, calling
  `title+0x4e9b530(fence = node+8, value = (u32)node+0x10)`, where the crash's `GetCompletedValue`
  sits), then writes a fresh head node at the chunk top (`base + size - 0x18`: `{0, fence, value}`,
  `title+0x4e9b4e2/4e9b4e9/4e9b4f6`) and hands out `size - 0x18` bytes.
- Nodes inside a chunk (not at its top) have `next` = that chunk's top node (`0x..ffe8`). They come
  from the same downward cursor as descriptor tables and constants.

#### Measured (c11-c14)

- Hardware watchpoints work under Proton, but Wine sometimes delivers the trap with DR6 and DR7
  empty (c11, c13: unhandled `0x80000004` at title+0x4e9b4e9 / 0x4d9f1ae / 0x4d9f05e, which
  killed the run). The rule and the handler fix are in running-the-game.md. *Solid.*
- c14 (`VICTORY_DRWATCH`, 475 nodes followed, a full world run, no crash): **the stores that change
  watched nodes are title CPU stores on Wine threads**, not GPU work: every "untrapped" change (38)
  matched a slotless trap (30 counted by the last line). The trapped writers: the title's descriptor
  copy loop (`vmovups ymm0, [r9+rsi]` at title+0x4d9f1a8 and `[rcx+rsi]` at title+0x4d9f059: 32-byte
  descriptors into a table at `rsi`, offset `(index >> 11) & 0x7fe0`), its neighbours
  title+0x4d9f264/26e/272, and ucrtbase memcpy (`ucrtbase+0x171dd..0x1722d`) called from title code.
  Many of these may be legitimate: an interior node is dead once its chunk is reset, and the cursor
  then reuses its bytes. *Solid for "CPU, title code"; whether a given store hits a node that is
  still on a list is open.*
- Exactly one watched node was zeroed in the crash's pattern in c14
  (`0xb587868: {0xb58ffe8, 0xd0458cac8, ..06} -> {0, 0xd00000000, ..06}`), through a slotless trap,
  and that build didn't record its instruction. nodewatch counted 278 zeroings in the run.
- No node page had an alias view (`title_views_of`, xmem `title_memory_view`) in c14: "with alias
  views 0" over 475 nodes. So the alias lead (a store through another view of the same physical
  page) is not seen for fence-node pages. *Measured for c14 only.*
- vk32 (geometry branch) crashed the same way with `exact_write_back` writing nothing (all 25
  memory lines: "0 written back"). Not the writer.

#### Its next steps (done in later rounds)

Run the build with slotless traps through the normal path (c15 on); decide whether the zeroing
store's target was handed out legitimately, checking what we feed the title's logic: the chunk
size global (`title+0x75df1cc`, read at title+0x4e9b4cb), the values at `(u32)node+0x10` (garbage
high dwords such as `0xb2190000000006`), `GetCompletedValue` monotonicity, and the descriptor
count (`[rdi+0xb]` / `[rdi+0xd]`) against what we returned.

#### Tools on the branch

- `VICTORY_DRWATCH=<addr>:<len>` (victory-loader `drwatch.rs`, diagnostics build): DR0-3 on four
  views of live fence nodes, on every Windows thread; each slot is filled with a node that is new
  since the last 20 ms scan and has a next pointer; a node's alias views take a slot each
  (`victory_gpu::title_views_of`). Native (vkback) threads and the GPU are not trapped: a change
  without any trap is theirs.
- VKB_NODEWATCH(_ALL/_RO), VKB_COVER, VKB_WATCH, VICTORY_XMEM_WATCH, crash-report memory dump:
  see c1-c10 below and replay-and-capture.md (vkback knobs).
- Lesson: don't build while your own run is loading. In c12 memguard ended the run at 2.5 GB free
  during a parallel build (the build lock now prevents it).

### c1-c10: the zeroed "fence node" (2026-11-27, moved here from live-bridge.md)

*Superseded in part (c15-c21 below):* the node is `{next, command-allocator wrapper,
generation}`, not `{next, fence object, value}`, and the walk calls `allocator->Reset()`, not
`GetCompletedValue`. The measurements stand.

- **Correction** to live-bridge.md's w24/w27/w28 entries: the object at 0xd00000000 is not the title's
  fence object being overwritten. The title keeps fence nodes `{next, fence object, value}` (24
  bytes) in its 32-bit upload chunks (0xaf10000..0xcb10000, physical pages on umem's pool), taken
  from the same downward cursor as its constants and descriptor tables (title+0x4e9b4da). Before it
  reuses a chunk it walks them (title+0x4e9b4b2) and calls `GetCompletedValue` through each object.
  In the crash, a node's object pointer reads 0xd00000000 instead of 0xd_0438xxxx. What lies at
  0xd00000000 (the start of a 2 MiB piece of the placeholder 0x700200000+0x600000000) decides the
  form: zeros (0x4e9b578, read of 0) or not mapped (0x4e9b54a, "reserved, never committed"). Two
  other runs had other garbage there (p21 0xd00438d76, p25 0xfffff7410438d9c8). *Solid* (crash/c1,
  c4, c6: node bytes dumped by the crash report; no map, unmap or free in the node's or the
  object's page during the run, per `VICTORY_XMEM_WATCH`).
- **How:** the first 12 bytes of a live node are zeroed in place (next pointer and the object's low
  dword; the object's high dword 0xd and the value stay). That is the size of
  D3D12_DISPATCH_ARGUMENTS `{0,0,0}`. 88 such events in c6 and 200 in c7 (111 of them on nodes with
  a real object 0xd0438xxxx) in about 2.5 world minutes, from `VKB_NODEWATCH_ALL=1` (a whole-range
  comparison every 10 ms). Example: `0xbd29868: {0xbd2ffe8, 0xd0438d1e8, 0xf} -> {0, 0xd00000000, 0xf}`.
  A crash needs the title to walk a zeroed node before it rewrites it: 3 of 7 runs.
- **Ruled out:** buffer and texel UAV views (c7: every unordered view over the range bound
  read-only, still 200 events); vkback's indirect clamp (`clamp.comp` writes 5 dwords to its own
  scratch only); copies, label writes and query resolves (no `VKB_COVER` hit on the node
  addresses); remaps, decommits, umem's pool (xmem watch); unaligned-view copies and write-backs
  (165ba67b and 42404287 are not on this branch, and it crashes all the same). The 0xd00000007 views
  are fence nodes read as descriptors (SRV/CBV only), not the writer. *Solid.*
- **Open:** root views (raw device addresses in push words, their SRV/UAV kind lost in
  `Call::ComputeView`/`GraphicsView`) and the title's or our own CPU writes. Next: carry the root
  parameter kind into vkback and A/B root UAVs over the range; a hardware watchpoint (DR0-3 through
  the HLE on the title threads) on a live node's +0 to tell a CPU store from a GPU write.
- **Found on the way** (a3106bc0): `watch.rs` `readable_view` took only `MEM_MAPPED` pages as views
  that came back after a remapping, but umem's pool maps pages as `MEM_PRIVATE` (xmem
  `show_pool`). A title read in the gap of a pool remap was never waited for. Fixed: a private page
  umem maps counts. Not this crash.
- Tool: `crash/run.sh` (see the top; also `TRACE_EVERY=s`).
- **GPU or CPU?** (c8, c10, `VKB_NODEWATCH_ALL=1` with the GPU state per 10 ms window). c10: 99
  zeroings of real fence nodes; the GPU was idle all through 938 of 3,000 windows, yet 2 of the
  first 27 zeroings fell in such windows (nothing submitted, nothing completed, no pipeline
  recorded: e.g. `0xbbe2f68: {0xbbeffe8, 0xd0438ef88, 0x27} -> {0, 0xd00000000, 0x27}`). So at
  least some zeroings come without any tracked GPU submission: a CPU store (title or ours) or GPU
  work outside the timeline (one-shot submits). No single pipeline ran in every busy window (the
  most common in 86 of 99). Leaning CPU; *inconclusive* until a write watch on a live node names
  the storing instruction. `ptrace_scope` is 1 here, which may keep wineserver from setting debug
  registers; a page guard (read-only page of a live node, the fault handler logs RIP and lets the
  store through) is the fallback.

## Fifth round (2026-11-27, c28-c34): the heap-wide UAV checked, GPU writes into the heap taken away

Branch greenfield/fix-title-crash at ed2fb1eb (main 3f883566 merged). Runs in
`<scratch>/crash/c28..c34`, all `VKB_CHUNKTAG=1`, 120 world s, heap base 0xb010000 in all.

### The UAV over the heap start (answers the geometry agent's vk50 reading)

- Both readings are right. Slot 17 (u6 = 0x11, the culling's bindless instance/cluster buffer) is a placed
  **SRV** over 0xb010000+0xae00000, bound read-only (geometry.md round 4). The UAV that chunktag tagged in
  round 4 is a **different, non-placed UAV of the same buffer**, written to slots 327865, 328248, 340906 and
  341584 (c28, `[chunktag] BINDING ... UAV slot`): desc `[39 (R32_TYPELESS), 1 (buffer), 0, 0 (FirstElement),
  45613056 (NumElements, x4 = 0xae00000), 0 (stride), 0, 0 (CounterOffset), 1 (RAW), ...]`. vkback decodes
  `first 0 num 45613056 stride 0 raw` (`viewdesc::buffer`), the D3D12 path reads the same words through
  `uav_desc` (descriptor/host.rs `buffer_uav`: start = address + FirstElement * 4). **No FirstElement,
  stride or counter offset is dropped for it**; the maintainer's "misread view field" candidate is ruled
  out for this view. *Measured (c28), decode compared per rule 9.*
- No title root UAV exists in any translated program (shader-cache meta: `root_uavs` only ever holds 253,
  our fault buffer); the 1,100-3,000 root views per run are root CBVs/SRVs. *Measured.*
- 13 compute programs that store by title address (memory directory t254, `lower.rs` `memory`) run in the
  world even with `VKB_NO_RTBUILD=1` (hashes 6d7fe774, 3592426e, f22a76fc, 32ed072b, 36f04a4e, f607780a,
  b58eb3ca, 17829ac7, a1b20bc4, e8c96235, 559d9f01, 0873f80d, afeea48b). vkback never sets
  `MEMORY_READ_ONLY`, so they can store anywhere, the chunk heap included. Not tagged before this round.
  *Superseded 2026-11-27 (correctness agent):* they bind t254 but only load through it. A decode of all
  19,106 containers of c34 (<scratch>/correct/stores-c34.txt, tool <scratch>/correct/stores) finds no
  flat/global store or atomic in any of the 13. Only the structure builder's 52 spilled programs can
  store by address (11 do), and every standard run script sets VKB_NO_RTBUILD=1. For when the builder
  runs, title buffers are now read-only to stores by address until given as a root UAV, as memory.rs
  does (greenfield/correctness 40058bd8).
- The placed-buffer-view path (`lib.rs` `View::Placed`) still ignores FirstElement for placed views
  ("the field holds other bits", vkback-pitfalls.md), while the D3D12 path applies it. That note predates
  the SRV-union fix (it was about `d[3]`, the SRV padding word). No placed UAV over the heap was seen, so it
  doesn't matter here, but the claim is unverified: **open, for whoever owns views**.

### A/B: GPU writes into the heap taken away (`VKB_CHUNK_RO=1`)

`VKB_CHUNK_RO=1` binds every unordered view over the heap read-only (binding 5, raw twin, texel) and
marks the heap's 432 pages `MEMORY_READ_ONLY` in the memory directory (log: `[chunktag] RO ...`).

| run | switch | crash | in-place zeroings (`VKB_NODEWATCH_ALL`) |
|---|---|---|---|
| c28 | none | no | - |
| c29, c30, c31 | RO | no, no, no | - |
| c32 | none | no | 271 (idle windows 1, busy 263 at 6000 windows) |
| c33 | RO | no | 220 (idle 8, busy 88 at 3000 windows) |
| c34 | none, main 3f883566 | no | 237 (idle 52 of 890 idle windows, busy 170 of 5110) |

- **Crash count: inconclusive.** 0 of 4 with RO, against 1 crash in 7 baseline runs since c23 (c24) and
  7 in ~24 over the whole hunt. Three clean runs happen by chance about one time in three.
- **The zeroings don't depend on our GPU writes.** With every write path into the heap closed, the
  crash's pattern (`{0, 0xd_00000000, small}` replacing a node with a real object) still appears 220
  times, as often as without (271). In c34 (more idle windows) the rate is the same with the GPU idle
  all through the window (52 in 890 windows, 5.8 %) as with it busy (170 in 5110, 3.3 %). All 728 were interior
  nodes (never a chunk top node); some "before" values aren't real nodes (`{0x6ffffff569d1, 0xd00000060,
  0x50}`). So they are CPU stores, which agrees with c14 (drwatch: title CPU stores) and c15 (dead
  nodes). The crash nodes (c22, c24: top node 0xb06ffe8) weren't caught in these runs.
- Conclusion: the GPU-through-heap-UAV lead is **dropped as the explanation of the zeroing pattern**.
  It isn't excluded for the rare top-node crash, but nothing points to it: no misdecode, no root UAV,
  and the pattern has a CPU writer.

### GPU latency (the 1-3 s submits)

`GPU submit -> done` buckets (<10 <30 <100 <300 <1000 <3000 ms): c24 [8654, 10639, 731, 229, 18, 0],
c25 [7006, 4252, 24, 0, 0, 0], c26 [16168, 19797, 57, 0, 0, 0], **c27 [5218, 763, 13, 2, 15, 27]**,
c28 [14589, 22663, 101, 0, 0, 0], c29 [19197, 18351, 158, 8, 0, 0], c31 [18971, 18628, 91, 49, 23, 0].
Submits of 1-3 s happened **only in c27** (27 of them), not in every run. c27 also had about a sixth of
the submits of the other runs (6k against 37k). c25 and c27 ran with `UMEM_ALIAS_LOG=1`, so that logging
is the likely cost (a guess; not A/B'd). RO doesn't change it (c29/c31 are like c28). c34 (main 3f883566) had no submit over 100 ms but about a
third of c28's submits ([4788, 6366, 4839, 0, ...]): more of them in 30-100 ms. Worth a look by perf, not measured further.

### Next steps

1. The CPU side again, at the crash's own form: the take walks a chunk's **top** node. Add the
   VKB_NODEWATCH_ALL comparison for top nodes only (offset 0x1ffe8 of each chunk), confirmed by a second
   read (rule 10), and log the record state (held/released, token) at the change. A top node broken while
   its record is still held means the title's own cursor wrote over it (step 2 of the first round). One
   broken while released is the c18 form.
2. For CPU stores into tables over a live node: the 32-byte descriptor copy loop (title+0x4d9f1a8 /
   +0x4d9f059) writes `count` descriptors at `rsi`. Check the counts it uses against what we return. Our
   CBV_SRV_UAV increment is 32 (victory-gpu descriptor.rs `increment`, matching the loop's 32-byte
   stride), so the count/size the title sizes the table with comes from elsewhere ([rdi+0xb]/[rdi+0xd]).
3. Crash statistics need more runs than one agent gets: since c23 the rate is about 1 in 7 runs of 120 s,
   so "3 clean runs" proves little. Make the done condition N clean runs plus 0 top-node breaks (step 1).
4. Remove `VKB_CHUNK_RO`, `chunktag::binding` and the rest of the hunt diagnostics with the fix (rule 17).

## A different crash with the structure builder on (2026-11-27, correctness agent)

- correct/c1 (greenfield/correctness 40058bd8 + exit gate, `VKB_NO_RTBUILD` unset, warm cache from int/n3):
  the title crashed at world entry with `0xc0000005 at +0x32629be (read 0x7341acaaae8: nothing mapped)`,
  a new address (not 0x4e9b578), the same second autorun saw the world. No title buffer was opened to
  stores by address before it.
- correct/c2 (main 9fa32428 .so, gf-int exe, builder on): no crash; the world ran until the run ended.
- correct/c4 (890c532b, the c1 code plus clears, builder on): no crash in 36 world s, clean exit; the
  open rule fired once (title buffer 0xd923bc300+0x1c00 for builder pipeline 0x273a300, root u0).
- Tally: 1 crash in 2 builder-on runs with closed buffers, 0 in 1 without. *Inconclusive*, leaning to
  chance (c4 runs the same stores code as c1). Next, if it matters: a few more builder-on runs of each
  side, or `VKB_NODEWATCH`-style tagging of what +0x32629be reads (0x7341acaaae8).

## RDNA2 without SAM: the release path faults, then the process exits 1 (2026-11-30)

- **The fault is in the release path, at +0x4e9b4e2,** not the take walk the rounds above
  describe. Three consecutive runs on the RX 6800 XT (vkback at 3a0b738, descriptor
  `DESC_MAX = 64`, warm shader store) exit with code 1 at the end of the opening cutscene,
  where the title first walks the world. No Breakpad crash log or minidump is written.
- With `WINEDEBUG=+seh`: the title takes many `c0000005` faults at `+0x4e9b4e2` with data
  addresses like `0x802ffe8` / `0x778ffe8` (always `...ffe8`, a node at a chunk's end); its
  own vectored handler at `0x6ffffda64ab0` returns `ffffffff` and it continues. The process
  then ends with a fault in an `ntsync` ioctl (`libc ioctl+0x69`, errno write to a TEB page
  that is already gone), i.e. during thread teardown, not from a GPU fault.
- Ruled out: the pool-assert hook (`VICTORY_POOL_NO_ASSERT=1`, applied=2) does not change
  it; no `0x80000003` fires; vkback logs no device loss, panic or stuck pipeline, and the
  kernel log has no amdgpu reset.
- **Not the missing VRAM/SAM.** With Resizable BAR on (BAR0 16 GB, VRAM 12.4/15.9 GB used,
  arena 5.5 GB in VRAM, cutscene 16-21 fps; vram.md) the exit 1 is unchanged. A `+seh`
  run after SAM: the title still takes ~107k `c0000005` dispatches in the allocator area
  (top rips `+0x4e9d2ae`, `+0x4f6f6cf`), then the last exceptions repeat at
  **`victory.exe+0x3a2dc4`** (a `movaps` on the title-main stack, `rsp=0x538f830`,
  `rbp=0x538f8b0`) and the process ends in the same ntsync/TEB teardown fault
  (`libc ioctl+0x69`, `info[1]=0x1001ff660`). No Breakpad dump.
- **The page is read-only, and not the GPU-only space.** The core of the `+seh` SAM run
  (PID 8004) maps `0x8000000..0x82d0000` as 4 KiB read-only pages
  (`0x82d0000..0xb1d0000` is RW). `0x802ffe8` is in that range, below the 24 GiB GPU-only
  view space at `0x900200000` (protection `0x801`), so it is not that reservation.
  `VICTORY_VIEW_GUARD=0` does not change the exit.
- **`VICTORY_INPLACE_COMMIT=1` is the lead (2026-12-01).** With it, run
  `20261201-004041` got past the old crash point into a new interior scene (Eric in a
  room), 24.3 fps at 3,463 draws, then exited 1 later (SIGSEGV, no dump). Committing title
  reservations whole and read-write apparently avoids the read-only write; re-run it to
  check whether the progress is repeatable, then make the protection path (not the switch)
  correct.
- Next: resolve `victory.exe+0x3a2dc4` and the read-only mapping of `0x8000000..0x82d0000`
  against the source (instrument `show_pool`/`viewspace::class_at`, guards and
  `VirtualProtect`); tag what `+0x4e9b4e2` writes (the node at a chunk end) and compare
  with the take-path instrumentation above.
