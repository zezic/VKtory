# VRAM over a session (vkback live, plan item 4)

## Current state (2026-11-27 20:00, vram agent, branch `greenfield/vram`, 26bb00e6)

- **The image arena is not what fills the card.** It stops at 36 blocks (9.2 GB) in every run and reuses its free
  space; the sweep's line counts that free space as free, as the D3D12 path counts its pools' (resource.rs:1740
  `room`, `pool::texture_room()`). Suspect (a) of the plan is ruled out as the main cause. *Solid* (p4, maintainer play, m1).
- **What grows is memory outside the arena:** VRAM used minus 256 MiB per arena block went 1.0 -> 6.1 GB in the 
  17 min play (<scratch>/play/runs/1127-174359, VRAM 15,275 of 15,316 MB at the end, 1.1 M textures refused, 217k let
  go) and 1.1 -> 4.6 GB in p4 (10 min, standing still).
- **By owner (m1, `UMEM_MEMREPORT=1`, boat, 211 world s):** VRAM 13,637 MB used; allocations of ours 10,813 MB: arena
  9,216 (36 blocks, 1,726 MB free), depth twins 611 (632 allocations, flat after their first window), device buffers
  532, BAR buffers 408, rest 46. **2.8 GB is named by no allocation of ours** (*Superseded 2026-11-29, placement b0:* on main after the cleanup the gap is ~286 MB, heap use 10,097 vs ours 9,811 MB: the 2.8 GB was the PE host D3D12 device, vram-struct finding 1), 0.3 GB at world entry, growing with
  the streaming (jump +1 GB when CPU uploads start), not with pipelines (flat at 3,301 meanwhile). *Solid* (one run,
  but the series is monotonic).
- **Suspected owner: RADV's command-stream memory in the command pool's free list.** Probe
  (<scratch>/vram/probe/cbmem.c, seconds, no game): command buffers' IBs are VRAM on this card; after
  vkFreeCommandBuffers RADV keeps them recycled in the pool at their largest size (128 buffers of 20k fills: 335 MB
  recorded, 171 MB after the free, the same after two more rounds), vkTrimCommandPool gives them back (11 MB).
  vkback frees every batch into one pool for the whole run and never trimmed it. Fix 26bb00e6: `trim_pool` once a
  second from `retire` (residency.rs). Cost (cbcost.c): a fresh buffer 30 us, a recycled one 0.4 us.
  **Not measured in the game yet** (GPU held for the maintainer): run m2 = m1's settings on 26bb00e6, compare the gap.
- Next suspects if the gap stays: RADV upload BOs per command buffer (same mechanism, also released by the trim),
  driver-internal BOs that device_memory_report does not report (shader arenas: ruled out by the flat pipeline
  count), kept_shown images (counted now: 0 at m1's end).

## Tools

- `UMEM_MEMREPORT=1` (umem memreport.rs, 11c2644c): VK_EXT_device_memory_report tally appended to the vk.log memory
  line: `device memory by owner: heap N: <MB> (owner MB/count, ...)`. Heap 1 is VRAM, heap 0 GTT. Owners: arena
  blocks, image own memory, twins, landing ring, umem chunks per kind, vkback buffers by caller `file:line`
  (`#[track_caller]` on `Dev::buffer`/`buffer_bar`). RADV reports only vkAllocateMemory; its own BOs (command streams,
  shaders) are the difference to the VRAM heap usage.
- The memory line also counts images kept for their slots, depth twins, temporary buffers, empty arena blocks and the
  largest free range (fragmentation).

## Other findings

- **GTT: host buffers grew 142 -> 1,194 (278 -> 876 MB) in m1.** Likely the detile run cache (fill.rs:38-59
  `run_cache`): one host buffer per texture shape, kept for the run, plus a CPU copy of the runs as `[u64; 3]` (twice
  the GPU's 12 bytes per run). Unbounded by design (finite shape set, but thousands). The next run's `file:line`
  owners confirm it. Not fixed (GTT, not this item).
- `Dev::buffer(host = true)` picks memory type 2 (GTT write-combined, not cached): readback.rs, dump.rs and the target
  census read it on the CPU at WC speed (0.16 GB/s, memory-placement.md). Diagnostics only so far.
- **Arena block freeing (plan suspect a) not built:** without data on empty blocks it would only add fresh-block
  waits (device-loss.md); the memory line now reports empty blocks, so the next run tells whether it is worth it.

## Runs

| Run | Build | Save | World s | VRAM end | gap (VRAM - ours) | Notes |
|---|---|---|---|---|---|---|
| int/p4 | play | boat | 396 | 13,791 / 15,316 | n/a (4.6 GB outside the arena) | maintainer's, standing still |
| play/runs/1127-174359 | play | maintainer | ~17 min | 15,275 / 15,316 | n/a (6.1 GB outside the arena) | the maintainer playing |
| vram/m1 | 11c2644c | boat SKIP_REPEAT=6 | 211 (cut by the  hold) | 13,637 / 15,145 | 2,824 MB | memreport; 20.4 fps; no device loss |

## No Resizable BAR: the 16 GB heap is invisible to umem (RDNA2, 2026-11-30)

- **A 256 MB BAR gives three heaps, and umem picks the small one.** With Resizable BAR
  off (RX 6800 XT on an ASRock B450 Gaming-ITX/ac, BIOS P4.80, `lspci -vv`: BAR0 256 MB),
  RADV exposes heap 0 = 16 GB DEVICE_LOCAL but not host-visible, heap 1 = 31 GB GTT, and
  heap 2 = 256 MB DEVICE_LOCAL | HOST_VISIBLE | HOST_COHERENT. umem needs title memory
  the CPU can touch, so its type table asks for DEVICE_LOCAL | HOST_VISIBLE |
  HOST_COHERENT; that lands in heap 2. `can_grow` then needs
  `heap_budget - heap_usage >= size + vram_headroom` (headroom 1 GiB) with a 256 MB
  budget, so it never places a VRAM commit: `vram 0 blocks 0 MB` and every title
  allocation spills to GTT write-combined.
- **What it costs:** the image arena (about 6 GB in the RDNA2 runs) and all render
  targets live in system RAM over PCIe. A night-street cutscene runs at 14 fps with the
  GPU at 70 ms a frame, and a 5,000-draw frame at 3-5 fps with 190-280 ms on the GPU;
  the reference numbers in this file (VRAM budget ~15 GB, arena 9 GB in VRAM, 20+ fps)
  were all measured with the full VRAM heap host-visible.
- **Fix confirmed: Above 4G Decoding + Re-Size BAR in the BIOS (2026-11-30).** After the
  change `lspci` shows `Region 0 ... [size=16G]`, RADV drops the 256 MB heap and reports
  one device-local 16 GB heap whose type 3 is DEVICE_LOCAL | HOST_VISIBLE |
  HOST_COHERENT. umem then places title memory in VRAM: the opening cutscene ran with
  `vram 17 blocks 2294 MB, gtt 13 blocks 2413 MB, spills 0`, and the end-of-run line was
  `VRAM 12391/15936 MB, GTT 10213/31996 MB` with the arena's 5.5 GB in VRAM. Frame rate
  went from 3-14 fps to **16-21 fps** in the same cutscene (21.1 fps at 1,233 draws,
  GPU 47.5 ms). This is the reference-like placement; no code change was needed.
  Without SAM, using the 16 GB heap would need a GPU-only DEVICE_LOCAL type plus staging
  copies for the kinds that never need a CPU mapping; that is not built.
