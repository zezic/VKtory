# VKtory — RDNA2 fork

This is [`zezic/VKtory`](https://github.com/zezic/VKtory), a personal fork of
[VKtory](https://github.com/vktory6/VKtory) on the **`rdna2` branch**.

The original project README is kept for reference at
[README.upstream.md](README.upstream.md) (with a short pointer banner). This file
describes what this fork actually is, what it has been tested on, and how to reproduce
that setup.

VKtory is a port of an Xbox Series title's platform layer: the title's own x64 code
runs natively under Wine/Proton, and its GPU work goes through a direct Vulkan backend
(`vkback`) instead of a Direct3D 12 translation layer. **Nothing from the title is
included.** You need your own legally obtained copy of the title.

## What this fork is

- **Target machine:** Fedora Linux 42, AMD Ryzen 7 5700G, **Radeon RX 6800 XT**
  (Navi 21, **RDNA2**, 16 GB VRAM), 62 GiB RAM, Mesa/RADV 25.1.9,
  **GE-Proton11-15 (Wine 11.0)**. Proton 10 is not enough; see below.
- **Headless:** the machine has no monitor attached. The game runs inside a headless
  **Sway** (wlroots) session and is streamed with **Sunshine + Moonlight**.
- **Not the upstream reference system.** Upstream targets an RX 9070 XT (RDNA4). The
  console GPU is RDNA2, so the translated ISA is a natural fit, but vkback's tuning and
  all published performance numbers are for RDNA4. RDNA2 behaviour, extensions and
  performance are **untested by upstream** and should be treated as experimental here.
- **Code state:** the branch currently carries documentation and host-setup knowledge,
  not a separate renderer. The code is upstream VKtory at
  `1867bc2` (`ROADMAP: one-draw black screen after a cutscene; creep seen in normal play`).
- **No releases.** There are no binaries or installers; you build it yourself.

## Status on this fork (2026-11-30)

What has been proven on this machine:

- The full build succeeds (`tools/build.sh`): `victory.exe`, `libvkback_unix.so`,
  `translate-dir`, `rect-gs`, `vk-store`, plus `dxil-probe`.
- The loader maps the title, redirects static TLS, installs the watchdog hooks, mounts
  `G:` at the title's folder and reports `console Xbox Series X`.
- Under GE-Proton11 the umem unix library loads (`umem: on`), the title's DLLs are mapped
  and bound, the title allocates its memory layout, starts DirectStorage and opens its
  `.rpf` archives. With the large archives still partially downloaded it then stops on a
  title breakpoint; that is data incompleteness, not a loader failure.
- Under Proton 10 / the old Proton Experimental the same boot fails earlier:
  `umem: the unix library did not load status=0xc0000003`. Proton 10 does not implement
  `NtQueryVirtualMemory(MemoryWineLoadUnixLibByName)`; Proton 11 does.
- The BCPack format tables were located, extracted into `$VKTORY_DATA/bcpack-tables.bin`
  and validated with VKtory's own parser and BC7 dictionary test.
- A headless Sway session (1920x1080, `HEADLESS-1`) is captured with Sunshine's wlr
  backend and encoded with **HEVC/H.264 VAAPI** on this GPU; Moonlight displayed a
  1080p test pattern correctly.

Not yet proven:

- A full game boot and a playable world on RDNA2.
- Frame times or fps on this hardware. Upstream reports 22–23 fps on an RX 9070 XT;
  do not assume the same here.
- Audio quality/latency through the streaming path with real game audio.

Upstream's known visual/behavioural issues apply until shown otherwise; see
[docs/ROADMAP.md](docs/ROADMAP.md).

## Requirements

Tested versions are in parentheses.

| Requirement | Notes |
|---|---|
| Linux x86-64, Fedora 42 | Kernel 6.19.10 here |
| AMD RDNA2 GPU | RX 6800 XT, Navi 21, 16 GB; RADV |
| Mesa/RADV | 25.1.9 here; Vulkan 1.4.311 |
| Vulkan 1.3 driver | `VK_EXT_descriptor_buffer`, `VK_EXT_robustness2`, `VK_EXT_mesh_shader`, `VK_KHR_maintenance5`, `VK_EXT_image_view_min_lod`, `VK_EXT_conservative_rasterization`, `VK_EXT_custom_border_color`, `VK_EXT_depth_clip_enable`, `VK_EXT_fragment_shader_interlock`, `VK_KHR_fragment_shader_barycentric` are all present on this machine |
| Rust | `rust-toolchain.toml` pins 1.98.1 + `x86_64-pc-windows-msvc` |
| `cargo-xwin` | 0.24.2 here |
| `glslc` / shaderc | vkback's helper shaders; a standalone Vulkan SDK works |
| `lld-link`, `llvm-lib` | LLVM 18 from Fedora works (`/usr/lib64/llvm18/bin`) |
| git, cmake, ninja, C++17 compiler, python3 | Build and Proton prefix |
| **Proton 11** | GE-Proton11-15 (Wine 11.0) here. Proton 10 lacks `MemoryWineLoadUnixLibByName`; VKtory's umem fails to load its unixlib with `0xC0000003` |
| Your own title dump | read-only; `G:` is the folder containing the title executable and `.rpf` files |
| BCPack tables | 77,982-byte file; not shipped, see below |
| Optional: Sway, Sunshine, Moonlight | Only for headless streaming |

### Fedora notes

- `cargo install --locked cargo-xwin` installs the Windows cross-build helper. Its first
  build downloads the MSVC CRT and Windows SDK (about 1.5 GB with both architectures);
  `XWIN_ARCH=x86_64` avoids the ARM64 packs.
- `glslc` can come from the `glslc` package or from a Vulkan SDK. `build.rs` also honours
  `GLSLC=/absolute/path/to/glslc`.
- `lld-link` and `llvm-lib` must be on `PATH`; this machine uses the LLVM 18 binaries.
- The build does not need root.

### Proton 11 is required

VKtory's umem loads `libvkback_unix.so` through Wine's
`NtQueryVirtualMemory(MemoryWineLoadUnixLibByName)` (information class 1002). Proton 10
does not implement that class; the PE side logs:

```
umem: the unix library did not load status=0xc0000003
```

and the title then crashes before any GPU work. Proton 11 implements it. On this machine
the working setup is a Steam-free GE-Proton11 build:

```sh
# download/extract once (about 600 MB)
mkdir -p "$VKTORY_DATA/proton-ge"
curl -L -o /tmp/GE-Proton11-15.tar.gz \
  https://github.com/GloriousEggroll/proton-ge-custom/releases/download/GE-Proton11-15/GE-Proton11-15-x86_64.tar.gz
tar -xzf /tmp/GE-Proton11-15.tar.gz -C "$VKTORY_DATA/proton-ge"
```

`vktory.conf` then points at it:

```sh
VKTORY_PROTON=$VKTORY_DATA/proton-ge/GE-Proton11-15-x86_64
VKTORY_PREFIX=$VKTORY_DATA/proton-ge-pfx
```

Official Proton 11 / a Proton Experimental based on Wine 11 should work the same way.

## Building

```sh
cd VKtory
cp tools/vktory.example.conf vktory.conf
# edit vktory.conf: VKTORY_GAME_DIR, VKTORY_TITLE_EXE, VKTORY_PROTON, VKTORY_DATA

tools/build-dxil-probe.sh     # once; dxil-spirv + dxil-probe into $VKTORY_DATA
VKTORY_JOBS=6 tools/build.sh  # victory.exe, libvkback_unix.so, translate-dir, rect-gs, vk-store
```

`VKTORY_GAME_DIR` is the folder that holds the title executable and its `.rpf` files;
`G:` maps to that folder. `VKTORY_TITLE_EXE` is the Xbox executable relative to it.
Paths with spaces are fine if quoted in `vktory.conf`.

Build outputs land in `$VKTORY_DATA/bin/current`. The build logs are under
`$VKTORY_DATA/bin/current/build-logs`.

## BCPack tables

The title's DirectStorage textures are BCPack-compressed. The decoder needs the format's
constant tables (entropy models, rank tables, BC7 control words, dictionaries). They are
**not in this repository** (see [docs/asset-policy.md](docs/asset-policy.md)); without
them, BCPack reads fail loudly.

This fork's tables were found inside a community Xbox-to-PC launcher built from VIctory
(that runtime carries the format's built-in tables). They were extracted from our own
copy into a 77,982-byte file outside the repository:

```sh
$VKTORY_DATA/bcpack-tables.bin
```

`vktory.conf` exports it for every run:

```sh
export VICTORY_BCPACK_TABLES=$VKTORY_DATA/bcpack-tables.bin
```

Validate a tables file with VKtory's own checks:

```sh
VICTORY_BCPACK_TABLES=$VKTORY_DATA/bcpack-tables.bin \
  cargo test -p victory-formats bcpack::tests::
```

## Running

```sh
cd VKtory
RUN_SECS=300 tools/play.sh          # play/test for 5 minutes
RUN_SECS=0   tools/play.sh          # until the title exits
```

Each start gets a fresh run folder under `$VKTORY_RUNS` with `log.txt` (PE side) and
`vk.log` (vkback). `F9` in the game window marks a moment (a line in `vk.log` and a
screenshot). See [docs/learnings/running-the-game.md](docs/learnings/running-the-game.md)
and [docs/tools.md](docs/tools.md).

## Headless streaming (this fork's setup)

The machine has no attached display, so the title runs inside a headless Sway session and
Sunshine streams the composited output.

**Why not gamescope?**

- gamescope's Xwayland root window is composite-black for `XGetImage`; Sunshine's X11
  capture shows nothing.
- gamescope does not expose `zwlr_screencopy_manager_v1`, so Sunshine's wlr capture cannot
  initialize either.

**Why native Sunshine (extracted AppImage), not the Flatpak?**

- Flatpak's Wayland socket proxy hides `zxdg_output_manager_v1` and
  `zwlr_screencopy_manager_v1` from Sunshine; wlr capture then fails with
  `Missing Wayland wire for xdg_output`.
- The current AppImage bundles libva 1.24, while Fedora 42's Mesa 25.1.9 driver implements
  `__vaDriverInit_1_22`. Preload the host libva/libva-drm so VAAPI initializes.

### Input permission

Moonlight/Steam input needs `/dev/uinput`. Fedora ships it `root:root` with an `uaccess`
ACL, so the `input` group alone is not enough; add an explicit ACL:

```sh
sudo tee /etc/udev/rules.d/60-uinput-input.rules >/dev/null <<'EOF'
KERNEL=="uinput", SUBSYSTEM=="misc", MODE="0660", GROUP="input", RUN+="/usr/bin/setfacl -m g:input:rw /dev/uinput"
EOF
sudo udevadm control --reload-rules
sudo udevadm trigger --name-match=uinput
sudo setfacl -m g:input:rw /dev/uinput
sudo usermod -aG input "$USER"
```

The `setfacl` in both the rule and the one-shot command is deliberate: Fedora's
`60-steam-input.rules` applies a `uaccess` ACL whose `group::` entry masks the group bits.

### Session

A minimal `~/.config/sway/vktory-headless.conf`:

```
output HEADLESS-1 resolution 1920x1080 position 0 0
output HEADLESS-1 bg #1e1e2e solid_color
xwayland enable
default_border none
default_floating_border none
exec /home/zezic/.local/bin/sunshine-native
```

Start it with:

```sh
WLR_BACKENDS=headless WLR_RENDER_DRM_DEVICE=/dev/dri/renderD128 \
  sway -c ~/.config/sway/vktory-headless.conf
```

`WLR_RENDER_DRM_DEVICE` is required: without it Sway's headless backend has no DRM FD,
`linux-dmabuf` export fails and the stream is black.

`~/.local/bin/sunshine-native` writes the Xwayland display number and starts Sunshine:

```sh
#!/usr/bin/env bash
set -euo pipefail
printf '%s\n' "${DISPLAY:-:0}" > "$HOME/.local/share/victory/headless.display"
export LD_PRELOAD=/usr/lib64/libva.so.2:/usr/lib64/libva-drm.so.2
exec "$HOME/.local/opt/sunshine/squashfs-root/AppRun"
```

Sunshine config (`~/.config/sunshine/sunshine.conf`):

```
sunshine_name = vktory
capture = wlr
output_name = HEADLESS-1
encoder = vaapi
address_family = ipv4
origin_web_ui_allowed = lan
csrf_allowed_origins = https://192.168.31.145:47990
```

Add the Mac-facing origin to `csrf_allowed_origins`; otherwise the web UI returns
`CSRF Protection Error`.

`~/.local/bin/vktory-headless` launches the title on that display:

```sh
#!/usr/bin/env bash
set -euo pipefail
D=$HOME/.local/share/victory/headless.display
[ -r "$D" ] || { echo "start the Sway/Sunshine session first" >&2; exit 1; }
export DISPLAY=$(cat "$D")
cd /home/zezic/Work/GTA/VKtory
exec tools/play.sh "$@"
```

Add a `VKtory` app to Sunshine's `apps.json` so Moonlight can launch it directly
(the second app, `Desktop (view only)`, launches nothing and just streams the Sway
output):

```json
{
  "name": "VKtory (launch game)",
  "cmd": "/home/zezic/.local/bin/vktory-headless",
  "working-dir": "/home/zezic/Work/GTA/VKtory",
  "image-path": "/home/zezic/.config/sunshine/vktory.png"
}
```

Launch **VKtory (launch game)** from Moonlight, not over SSH, if you want game audio in
the stream:
Sunshine sets its own `sink-sunshine-stereo` default sink when a client connects.

### Duplicate Moonlight hosts

Avahi advertises the same Sunshine service on IPv4, IPv6 and loopback, so Moonlight can
show three `vktory` tiles. Use the lock-icon IPv4 one. To leave a single tile:

```sh
sudo sed -i -e 's/^#\?use-ipv6=.*/use-ipv6=no/' \
            -e 's/^#\?allow-interfaces=.*/allow-interfaces=wlp10s0/' \
  /etc/avahi/avahi-daemon.conf
sudo systemctl restart avahi-daemon
```

## Differences from upstream at a glance

| Area | Upstream | This fork |
|---|---|---|
| Reference GPU | RX 9070 XT, RDNA4 | RX 6800 XT, RDNA2 |
| OS | Linux, KWin/Wayland via Xwayland | Fedora 42, headless Sway |
| Proton | Proton 11 (reference) | GE-Proton11-15 (Wine 11); Proton 10 fails the umem unixlib load |
| Display | Attached monitor | Sway `HEADLESS-1` + Sunshine/Moonlight |
| BCPack tables | supplied by the developer | extracted from a community launcher, outside the repo |
| Performance numbers | 22–23 fps on reference | none yet |

## Credits and license

VKtory is a fork of [VIctory](https://github.com/Marvisak/VIctory); see
[CREDITS.md](CREDITS.md). GPL-3.0-or-later, as upstream. The upstream README, roadmap and
learnings remain the authoritative description of the renderer; this fork only records
how it is being run on RDNA2.