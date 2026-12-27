# OVDS v2 Hyper (OptiStream v2) — Bit-Exact Protocol Specification

**Version:** 2.0 (`MAGIC_VER = 0x4F32`, ASCII `"O2"`)  
**Target Channel:** Fullscreen `1920×1080` (16:9) laptop display → landscape `1920×1080` phone camera (`YUV_420_888`)  
**Sustained Throughput:** **17.3 – 70.6 KB/s** (dual-pane ping-pong at 10–15 Hz/pane = 20–30 Hz combined)  
**Cross-Language Reference:** `reference/ovds2.py`, `adpcm2.py`, `vision2.py`, `test_vectors_v2.json`

---

## 1. Core Architectural Innovations

1. **Landscape 16:9 Dual-Pane Geometry (Left `P0` + Right `P1`):**
   - Displays **two independent, self-contained square panes** side-by-side on a `1920×1080` dark (`#0C0C0C`) fullscreen canvas, separated by a dark center divider (`24 px` for `G=128`, `36 px` for `G=96`) plus `Q=3` white quiet zones on all 4 sides of each pane.
   - Each pane has its own 4 corner finders, its own 4-corner local DLT homography (halving wide-angle lens barrel distortion), its own Top/Bottom rolling-shutter tear tags, and its own border calibration swatches.
   - Android decodes Left and Right panes **in parallel on 2 CPU threads**; single-pane fallback uses the exact same pane format.

2. **Staggered "Ping-Pong" Timing:**
   - Left pane (`P0`) updates on even half-ticks; Right pane (`P1`) updates on odd half-ticks.
   - Example: at `10 Hz` per pane (`100 ms` hold per pane), the combined stream updates at **`20 Hz`** (`50 ms` per half-tick). Even if a 30 fps rolling-shutter camera exposure catches the exact millisecond `P0` flips, `P1` is **100% static and tear-free**—eliminating wasted frames.

3. **Two-Stage YUV-Matched Luma/Chroma Decoupling (Zero 4:2:0 Bleed):**
   - Matched directly to Android `YUV_420_888` (full-resolution `Y`, half-resolution `2×2` subsampled `U/V`):
     - **Stage 1 (Full-Resolution Luma `Y`):** Every sub-cell in the `G×G` data region is either **Black (`0`, `#000000`)** or **Bright (`1`, tinted with a high-luminance hue `Y >= 141`)**. Protected by Stage-1 interleaved GF(256) Reed-Solomon. Decoding Stage 1 first yields a **100% error-free luma bit-grid**.
     - **Stage 2 (Half-Resolution `2×2` Macro-Chroma `U/V`):** Data cells are aligned to `2×2` macro-cells. Using the Stage-1 RS-verified luma grid, the decoder knows with **100% exactness** which `2×2` macro-cells have `popcount(luma) >= 1` (~93.75% of whitened macro-cells). The first `C_fixed` bright macro-cells tint ALL of their bright sub-cells with **one shared high-luminance hue**, so `U/V` is averaged strictly over verified bright sub-cells with zero black-pixel contamination. Protected by Stage-2 interleaved GF(256) Reed-Solomon.

---

## 2. Profile Table & Throughput

All arithmetic uses big-endian byte order and GF(256) with primitive polynomial `0x11D` (`alpha = 2`, FCR = `0`).

| ID | Profile | Grid `G` | Chroma | `C_fixed` | Stage-1 RS (`B×(N,K)`) | Stage-2 RS (`B×(N,K)`) | Net B/Pane | B/Dual | @10 Hz/p (20 Hz) | @12 Hz/p (24 Hz) | @15 Hz/p (30 Hz) | 1 MB @10 Hz/p | FM 22 kHz Headroom |
|---:|---|---:|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| **0** | `BW-96` | `96×96` | None (B&W) | `0` | `5 × (208, 176)` `nsym=32` | — | **864** | 1,728 | **17.28 KB/s** | 20.74 KB/s | 25.92 KB/s | 60.7 s | 1.56× |
| **1** | `YUV-96` | `96×96` | 4-hue (2b) | `1,880` | `5 × (208, 176)` `nsym=32` | `2 × (235, 195)` `nsym=40` | **1,254** | 2,508 | **25.08 KB/s** | 30.10 KB/s | 37.62 KB/s | 41.8 s | 2.26× |
| **2** | `YUV-128` | `128×128` | 4-hue (2b) | `3,456` | `8 × (238, 206)` `nsym=32` | `4 × (216, 180)` `nsym=36` | **2,352** | 4,704 | **47.04 KB/s** | 56.45 KB/s | **70.56 KB/s** | 22.3 s | **4.25×** |
| **3** | `BW-128` | `128×128` | None (B&W) | `0` | `8 × (238, 206)` `nsym=32` | — | **1,632** | 3,264 | **32.64 KB/s** | 39.17 KB/s | **48.96 KB/s** | 32.1 s | 2.95× |

> **Why Profile 3 is `BW-128` instead of 8-hue `YUV-128-8C`:** Empirical `1920×1080` `YUV_420_888` stress testing showed that 8-hue `YUV-128-8C` only adds +13% capacity over 4-hue `YUV-128` while failing under heavy specular glare (`+90`) and heavy defocus blur (`1.7 px`). Both `YUV-128` (4-hue) and `BW-128` (pure B&W glare-proof fallback) passed **100% (20/20 panes)** of the full stress matrix with **0 RS errors**.

---

## 3. Color Palettes (BT.601 YUV-Matched)

Grid cell index `0` is always Black; indices `1..num_hues` map to bright hues (`hue_sym = cell_idx - 1`):

| Index | Symbol | Name | RGB888 | Hex | BT.601 `Y` | `U` | `V` |
|---:|---:|---|---|---|---:|---:|---:|
| `0` | — | Black | `(0, 0, 0)` | `#000000` | `0.0` | `0.0` | `0.0` |
| `1` | `0` (`00`) | White | `(255, 255, 255)` | `#FFFFFF` | `255.0` | `0.0` | `0.0` |
| `2` | `1` (`01`) | Vivid Yellow | `(255, 230, 0)` | `#FFE600` | `211.3` | `-119.2` | `+31.2` |
| `3` | `2` (`10`) | Vivid Cyan | `(0, 235, 255)` | `#00EBFF` | `167.0` | `+49.7` | `-119.1` |
| `4` | `3` (`11`) | Vivid Magenta | `(255, 70, 210)` | `#FF46D2` | `141.3` | `+38.8` | `+81.1` |

- Minimum bright luminance: `Y = 141.3` (huge 141-unit separation from Black `Y = 0`).
- Minimum pairwise `(U, V)` Euclidean distance: `89.9`.

---

## 4. Dual-Pane `1920×1080` Canvas & Pane Grid Geometry

### 4.1 Fullscreen `1920×1080` Layout
- Background: dark gray `#0C0C0C`.
- Quiet zone: `Q = 3` white cells (`#FFFFFF`) on all 4 sides of each pane (`total_cells = G + 6`).
- **`G = 128` (`134` cells/pane):** `cell_px = 7` → `938×938 px` per pane; `x0 = 10`, center divider `24 px`, `x1 = 972`, `y0 = 71`.
- **`G = 96` (`102` cells/pane):** `cell_px = 9` → `918×918 px` per pane; `x0 = 24`, center divider `36 px`, `x1 = 978`, `y0 = 81`.

### 4.2 `G × G` Pane Internal Layout (100% `2×2` Macro-Cell Aligned)
Let `MG = G / 2` (`48` for `G=96`, `64` for `G=128`). Macro-cell `(mr, mc)` covers sub-cells `(2*mr + dr, 2*mc + dc)` for `dr, dc ∈ {0, 1}`.

1. **Four `8×8` Corner Finder Regions** (`4×4` macro-cells at TL, TR, BL, BR):
   - `7×7` concentric `1:1:3:1:1` Black/White finder at outer corner (`(0,0)`, `(0,G-7)`, `(G-7,0)`, `(G-7,G-7)`) + 1-cell White separator on the two inner sides.
2. **Outer 1-Macro-Cell (`2`-sub-cell) Border Ring** (`mr = 0`, `mr = MG-1`, `mc = 0`, `mc = MG-1` excluding corners):
   - **Top Border (`mr = 0`):**
     - Left tag copy: `mc = 4..15` (12 macro-cells, MSB-first `cw_top`, `0`=Black, `1`=White)
     - Calibration swatches: `mc = 16..MG-17`
     - Right tag copy: `mc = MG-16..MG-5` (identical `cw_top`)
   - **Bottom Border (`mr = MG-1`):**
     - Left tag copy: `mc = 4..15` (`cw_bot`)
     - Calibration swatches: `mc = 16..MG-17`
     - Right tag copy: `mc = MG-16..MG-5` (`cw_bot`)
   - **Left Border (`mc = 0, mr = 4..MG-5`):** Calibration swatches.
   - **Right Border (`mc = MG-1, mr = 4..MG-5`):** Calibration swatches.
   - **Swatch Sequence:** Ordered Top-middle → Bottom-middle → Left → Right, cycling `idx % (1 + num_hues)` (i.e. `[Black, White]` for BW; `[Black, White, Yellow, Cyan, Magenta]` for 4-hue).
3. **Data Macro-Cells:** All remaining `(mr, mc)` in row-major order:
   - `G = 96`: `M = 2,080` macro-cells (`8,320` sub-cells = `1,040` Stage-1 raw bytes).
   - `G = 128`: `M = 3,808` macro-cells (`15,232` sub-cells = `1,904` Stage-1 raw bytes).

---

## 5. Border Tag `(12, 6)` Linear Block Code (`d_min = 4`)

- 6-bit payload: `val6 = ((profile_id & 3) << 4) | ((pane_id & 1) << 3) | (frame_seq & 7)`.
- Systematic generator: `cw = (val6 << 6) | parity`, where `parity = XOR{ P[i] : (val6 >> i) & 1 == 1 }` with:
  `P = [0b111001, 0b110101, 0b101101, 0b011101, 0b110010, 0b001110]`.
- Masks: `TAG_MASK_TOP = 0x011`, `TAG_MASK_BOT = 0xFEE` (`cw_top = cw ^ 0x011`, `cw_bot = cw ^ 0xFEE`).
- Minimum 180°-rotation combined Hamming distance across all 64 codewords is `>= 4` (prevents upside-down mislock).
- Decoder decodes Top and Bottom (Hamming distance `<= 1`). If `val6_top != val6_bot`, **Rolling-Shutter Tear** is flagged immediately.

---

## 6. Pane Header, Two-Stage RS & Whitening

### 6.1 16-Byte Pane Header (Big-Endian, Start of Stage-1 Data)
| Offset | Type | Field | Description |
|---:|---|---|---|
| `0..1` | `uint16` | `magic_ver` | `0x4F32` (`"O2"`) |
| `2` | `uint8` | `meta_byte` | `(profile_id << 4) | (pane_id << 2) | (mode & 0x03)` |
| `3` | `uint8` | `flags` | `bit 0 = FLAG_HAS_META (0x01)`, `bit 1 = FLAG_DUAL_PANE (0x02)` |
| `4..5` | `uint16` | `session_id` | Session identifier |
| `6..9` | `uint32` | `frame_seq` | Monotonic frame sequence number (`frame_tag = frame_seq & 7`) |
| `10..11` | `uint16` | `payload_len` | Exact payload length (`<= profile.max_payload`) |
| `12..13` | `uint16` | `stage1_crc16` | CRC-16/CCITT-FALSE (`poly 0x1021, init 0xFFFF`) over `header[0..11] + s1_payload` |
| `14..15` | `uint16` | `full_crc16` | CRC-16/CCITT-FALSE over `header[0..11] + payload[0..payload_len-1]` |

### 6.2 Stage-1 & Stage-2 Encoding
1. Zero-pad `payload` to `profile.max_payload`. Split into `s1_payload` (length `stage1_data_bytes - 16`) and `s2_payload` (length `stage2_data_bytes`).
2. **Stage-1 RS:** Interleave-encode `header + s1_payload` across `rs1_blocks` blocks of `RS(rs1_n, rs1_k)` (byte `b` of codeword `i` placed at `i * rs1_blocks + b`).
3. **Stage-1 Whitening:** XOR with `xorshift32_bytes(seed1, stage1_raw_bytes)`, where:
   `seed1 = (0x56445332 ^ (profile_id << 24) ^ (pane_id << 16) ^ (frame_tag * 0x01010101)) & 0xFFFFFFFF`.
4. **Stage-2 RS (when `chroma_bits > 0`):** Interleave-encode `s2_payload` across `rs2_blocks` blocks of `RS(rs2_n, rs2_k)`, then XOR with `xorshift32_bytes(seed2, stage2_raw_bytes)`, where:
   `seed2 = (0x43485232 ^ (profile_id << 24) ^ (pane_id << 16) ^ (frame_tag * 0x13579BDF)) & 0xFFFFFFFF`.
   Unpack `C_fixed` `chroma_bits`-wide symbols MSB-first.
5. **Grid Mapping:** Macro-cell `m_idx` gets 4 luma bits from nibble `m_idx` of `s1_whitened` (high nibble for even `m_idx`, low nibble for odd `m_idx`, bits `3..0` → sub-cells `(0,0), (0,1), (1,0), (1,1)`). If `nibble != 0`, it consumes the next Stage-2 symbol `sym` (for the first `C_fixed` bright macro-cells) and sets all bright sub-cells to `1 + sym` (surplus bright macro-cells use `1` = White).

### 6.3 Two-Stage Optical Decoding
1. Detect 4-corner finders independently for Left and Right panes; compute local DLT homography `H`.
2. Verify Top/Bottom `(12, 6)` border tags (reject tears immediately).
3. Fit 2D linear Black & White illumination planes from border swatches (with 8×8 tile-adaptive fallback for severe center specular glare hotspots) and set luma threshold midway between Black and the dimmest bright hue.
4. Sample `Y` at sub-cell centers → de-whiten → Stage-1 RS decode → verify `stage1_crc16` → re-encode & re-whiten to recover **100% error-free luma mask `s1_clean`**.
5. For color profiles: sample border swatches in `U/V` (at `(px*0.5 - 0.25, py*0.5 - 0.25)`), fit 2D linear White-point `(U, V)` plane, compute median `(dU, dV)` centroids per hue. For the first `C_fixed` bright macro-cells in `s1_clean`, average `(U, V)` **strictly over verified bright sub-cells**, subtract local White-point drift, classify to nearest centroid → de-whiten → Stage-2 RS decode → verify `full_crc16`.

---

## 7. Transport Modes (Multi-Pane Unified)

### 7.1 Mode 0 — High-Speed File Transfer
- **6-byte File Subheader:** `block_id (uint32 BE) | total_blocks (uint16 BE)`.
- `block_id == 0x00FFFFFF` is `META`: `file_size (u32) | block_size (u16) | total_blocks (u16) | sha256 (32B) | mime_len (u8) | mime | name_len (u8) | name`.
- `0 <= block_id < K`: systematic source block; `block_id >= K`: deterministic LT fountain XOR droplet (`lt_droplet_indices(block_id, K)`).
- `META` emitted on frame `0` and every `16` frames. Both `P0` and `P1` feed directly into the same `FileTransferDecoder`.

### 7.2 Mode 1 — High-Quality Audio Streaming (`AM` / `CLEAR` / `FM`)
- **Bit-exact 4-bit IMA-ADPCM** (`adpcm2.py`), 50 ms independent chunks:
  - `0: AM` — `6,000 Hz`, `300` samples → **`153 B`/chunk** (`3.06 KB/s`)
  - `1: CLEAR` — `11,025 Hz`, `551` samples → **`278 B`/chunk** (`5.56 KB/s`)
  - `2: FM` — `22,050 Hz`, `1,102` samples → **`554 B`/chunk** (`11.08 KB/s`)
- **`(4, 2)` GF(256) MDS FEC:** Every 4 chunks form a group of 6 slots (`0..3` data, `4` = `d0^d1^d2^d3`, `5` = `d0^2*d1^4*d2^8*d3`). Any 4 of 6 recover all 4 chunks.
- **12-byte Audio Stream Header:** `tier_id (u8) | source_type (u8) | chunk_bytes (u16) | stream_pos_ms (u32) | item_count (u8) | fec_k=4 (u8) | fec_m=2 (u8) | flags (u8)`.
- **Item format:** `group_id (u32) | slot_idx (u8, 0..5) | chunk_bytes`.
- **1.0× Real-Time Pacing + 2.5 s Rolling Redundancy Sweep:** Primary slots emit at 1.0× wall-clock audio tempo; all spare pane slots sweep across the last 13 groups (2.5 s) interleaved newest-to-oldest across groups, feeding a **3.0 s jitter buffer** on the receiver.

### 7.3 Mode 2 — Safe Transmit (`MODE_SAFE_FILE = 2`)
- Content-addressed, generation-partitioned **GF(256) Random Linear Network Coding (RLNC)** with endless rateless carousel and persistent binary checkpointing (`OV2P`). See **Section 13** below for the complete bit-exact specification.

### 7.4 Mode 3 — Safe Audio (`MODE_SAFE_AUDIO = 3`)
- Never-skip optical audio streaming using systematic **(4, 4) GF(256) Cauchy MDS FEC**, time-diversity pane interleaving, an **8.0 s** deep redundancy carousel, an **8.0 s** receiver pre-roll buffer, and **400 ms** soft-stall late-FEC recovery (never snaps playhead forward). See **Section 14** below for the complete bit-exact specification.

---

## 13. OVDS v2.2 Safe Transmit (Mode 2 — GF(256) RLNC & Persistent Resume)

**Mode ID:** `MODE_SAFE_FILE = 2` (carried in Pane Header `meta_byte` low 2 bits; Modes 0 and 1 remain 100% untouched and backward-compatible).  
**Cross-Language Reference:** `reference/safe_file2.py`, `test_safe_file2.py`, `test_vectors_safe_file.json`

### 13.1 Deterministic Content-Addressed File ID
- `sha256 = SHA256(file_bytes)` (32 bytes).
- `file_id = uint32_be(sha256[0:4])` — full 32-bit content-addressed identifier stored in every Safe File subheader.
- Pane Header `session_id` (`uint16 BE`) = `(file_id >> 16) & 0xFFFF = uint16_be(sha256[0:2])`.
- Because `file_id` is derived purely from file content, restarting the sender on the same file produces the exact same `file_id` and `session_id`, enabling seamless receiver checkpoint resume across sender restarts and app kills.

### 13.2 Generation Partitioning & Block Sizing (`G_SIZE = 32`)
- `SAFE_SUBHEADER_SIZE = 16` bytes.
- `block_size = profile.max_payload - 16`:
  - `BW-96` (0): `848 B` | `YUV-96` (1): `1,238 B` | `YUV-128` (2): `2,336 B` | `BW-128` (3): `1,616 B`.
- `total_blocks = max(1, ceil(file_size / block_size))`.
- `num_gens = ceil(total_blocks / 32)` (generation size `G_SIZE = 32`).
- Generation `g ∈ [0, num_gens - 1]` covers global blocks `[g*32, min((g+1)*32, total_blocks))` of count `k_g ∈ [1, 32]`.
- Each block is `block_size` bytes; only the final block of the final generation is right-zero-padded if `file_size` is not a multiple of `block_size`.
- **Per-Generation CRC-32:** `gen_crc32 = CRC32_IEEE(file_bytes[start_byte : end_byte])` over the **concatenated unpadded bytes** of generation `g` (standard IEEE 802.3 `0xEDB88320`: Python `zlib.crc32`, Go `crc32.IEEE`, Java/Kotlin `java.util.zip.CRC32`).

### 13.3 16-Byte Safe File Subheader (Big-Endian)
| Offset | Type | Field | Description |
|---:|---|---|---|
| `0..3` | `uint32` | `file_id` | `uint32_be(sha256[0:4])` |
| `4` | `uint8` | `pkt_type` | `0 = META`, `1 = SYSTEMATIC`, `2 = RLNC_REPAIR` |
| `5..6` | `uint16` | `gen_id` | `0` for `META`; `0..num_gens-1` for data packets |
| `7` | `uint8` | `k_g` | `0` for `META`; `1..32` blocks in generation `gen_id` |
| `8..11` | `uint32` | `idx_or_seed` | `0` for `META`; `local_idx (0..k_g-1)` for `SYSTEMATIC`; `repair_seed (>= 1)` for `RLNC_REPAIR` |
| `12..15` | `uint32` | `gen_crc32` | `0` for `META`; IEEE CRC-32 of unpadded generation `gen_id` bytes |

### 13.4 Packet Bodies
1. **`pkt_type = 0` (`META`, sets `FLAG_HAS_META` in Pane Header):**
   - `file_size (u32 BE)` | `block_size (u16 BE)` | `total_blocks (u32 BE)` | `num_gens (u16 BE)` | `gen_size (u8 = 32)` | `sha256 (32 B)` | `mime_len (u8)` | `mime (UTF-8, <=127 B)` | `name_len (u8)` | `filename (UTF-8, <=255 B)`.
2. **`pkt_type = 1` (`SYSTEMATIC`):**
   - `block_size` bytes = `gen_blocks[gen_id][local_idx]` (implicit unit coefficient vector `e_{local_idx}`).
3. **`pkt_type = 2` (`RLNC_REPAIR`):**
   - `block_size` bytes = `out[b] = XOR_{j=0..k_g-1} gf_mul(coeffs[j], gen_blocks[gen_id][j][b])`, using the exact same GF(256) primitive polynomial `0x11D` as Section 2.

### 13.5 Deterministic SplitMix32 RLNC Coefficient PRNG
Portable 32-bit unsigned integer PRNG (use `Math.imul(a, b) >>> 0` in JavaScript, `uint32` in Go, `UInt` in Kotlin):

```
state = (file_id ^ ((gen_id * 0x9E3779B9) & 0xFFFFFFFF) ^ ((repair_seed * 0x85EBCA6B) & 0xFFFFFFFF)) & 0xFFFFFFFF
for j in 0 .. k_g - 1:
    state = (state + 0x9E3779B9) & 0xFFFFFFFF
    z = state
    z = ((z ^ (z >> 16)) * 0x85EBCA6B) & 0xFFFFFFFF
    z = ((z ^ (z >> 13)) * 0xC2B2AE35) & 0xFFFFFFFF
    z = (z ^ (z >> 16)) & 0xFFFFFFFF
    coeffs[j] = (z % 255) + 1    // guaranteed non-zero in GF(256) [1..255]
```

### 13.6 Safe Transmit Schedule (Sender)
- **`META` Beacon:** Emitted at `tick == 0`, `tick == 1`, and every `10` panes thereafter (`tick % 10 == 0`) so mid-stream joiners lock on within `<= 10` panes.
- **Redundancy Modes (Pass 1):**
  - `0 = STANDARD (+25%)`: 1 `RLNC_REPAIR` after every `4` `SYSTEMATIC` blocks.
  - `1 = HEAVY (+50%)`: 1 `RLNC_REPAIR` after every `2` `SYSTEMATIC` blocks.
  - `2 = PARANOID (+100%)`: 1 `RLNC_REPAIR` after every `1` `SYSTEMATIC` block.
  - If a generation ends with remaining systematic blocks since the last repair, emit 1 trailing `RLNC_REPAIR` for that generation.
- **Pass 2+ (Endless Rateless Carousel):** Cycles round-robin over `gen_id = 0 .. num_gens - 1`, incrementing per-generation `repair_seed` (`1, 2, 3, ...`) forever so every repair packet is algebraically fresh.
- **Optional `focus_gen_id`:** When `0 <= focus_gen_id < num_gens`, all non-META ticks emit `RLNC_REPAIR` packets exclusively for `focus_gen_id` (solo-boost for a lagging generation); `-1` disables focus.

### 13.7 Incremental GF(256) Gaussian Elimination Solver (Receiver)
- Each generation `g` maintains an upper-triangular row-echelon basis `pivots[0..k_g-1]` where `pivots[p]` has leading `1` at column `p` and zeros in columns `0..p-1`.
- Packets arriving **before `META`** are immediately reduced into their generation's basis (zero wasted panes on mid-stream join).
- On each incoming `SYSTEMATIC` (`e_idx`) or `RLNC_REPAIR` (`rlnc_coeffs`):
  1. Reduce against existing `pivots[col]` for each non-zero entry `c = coeff[col]`.
  2. At the first non-zero `col` with `pivots[col] == null`, multiply row by `gf_inv(c)`, store at `pivots[col]`, and increment `rank`.
  3. When `rank == k_g`, back-substitute from `r = k_g - 1` down to `0` to recover all `k_g` blocks, verify `CRC32(unpadded_gen_bytes) == gen_crc32`, and mark generation `g` **SOLVED** (freeing `pivots`). If `META` has not yet arrived and `CRC32(full_bytes) != gen_crc32` (partial final generation), hold in `PENDING_VERIFY` until `META` supplies `file_size`.
  4. **Self-Healing:** If `CRC32` mismatches after `unpadded_len` is known, clear `pivots` and reset `rank = 0` so the generation heals automatically from subsequent packets.
- Once `META` is present and all `num_gens` generations are **SOLVED**, concatenate unpadded generation bytes, slice to `file_size`, and verify full-file `SHA-256 == meta.sha256`.

### 13.8 Compact Binary Checkpoint Format (`OV2P`, Big-Endian)
Allows Android to persist progress to disk and resume seamlessly after app kills, camera lock losses, or sender restarts:

```
Header (14 bytes):
  magic            : 4 B  = "OV2P" (0x4F563250)
  version          : 1 B  = 1
  flags            : 1 B  = bit 0: has_meta (1 if META received)
  file_id          : 4 B  (uint32 BE)
  block_size       : 2 B  (uint16 BE)
  gen_size         : 1 B  (uint8, 32)
  reserved         : 1 B  = 0

If has_meta == 1:
  file_size        : 4 B  (uint32 BE)
  total_blocks     : 4 B  (uint32 BE)
  num_gens         : 2 B  (uint16 BE)
  sha256           : 32 B
  mime_len         : 1 B  + mime (UTF-8)
  name_len         : 1 B  + filename (UTF-8)

Generations Section:
  saved_gen_cnt    : 2 B  (uint16 BE)
  For each saved generation (sorted by gen_id):
    gen_id         : 2 B  (uint16 BE)
    k_g            : 1 B  (uint8)
    state          : 1 B  (1 = SOLVED, 2 = PARTIAL_PIVOTS, 3 = PENDING_VERIFY)
    gen_crc32      : 4 B  (uint32 BE)
    If state == 1 (SOLVED):
      data_len     : 4 B  (uint32 BE)
      data         : data_len bytes (unpadded generation bytes)
    If state == 2 (PARTIAL_PIVOTS):
      rank         : 1 B  (uint8, 1..k_g-1)
      For each active pivot (ascending pivot_col):
        pivot_col  : 1 B  (uint8)
        coeff_row  : k_g bytes
        data_row   : block_size bytes
    If state == 3 (PENDING_VERIFY):
      data         : k_g * block_size bytes

Trailer (4 bytes):
  checkpoint_crc32 : 4 B  (uint32 BE, IEEE CRC-32 over all preceding bytes)
```

---

## 14. OVDS v2.3 Safe Audio (Mode 3 — Never-Skip Streaming)

**Mode ID:** `MODE_SAFE_AUDIO = 3` (carried in Pane Header `meta_byte` low 2 bits; Modes 0, 1, and 2 remain 100% untouched and backward-compatible).  
**Cross-Language Reference:** `reference/safe_audio2.py`, `test_safe_audio2.py`, `test_vectors_safe_audio.json`

### 14.1 Design Goal & Real-World Headroom Math (~15 KB/s Dual-Pane Lock)
Safe Audio trades fidelity for uninterrupted, skip-free, click-free playout over noisy optical channels (~15 KB/s sustained real-world dual-pane throughput):
- **Default Tier:** `0 = AM` (`6,000 Hz`, `300 samples / 50 ms` = `153 B/chunk` = `3.06 KB/s` raw, `3.16 KB/s` with 5-byte item header).
- **Optional Tier:** `1 = CLEAR` (`11,025 Hz`, `551 samples / 50 ms` = `278 B/chunk` = `5.56 KB/s` raw). `2 = FM` (`22,050 Hz`, `11.08 KB/s`) is supported by the wire format but **not recommended** in the Safe Audio UI because headroom at 15 KB/s is only `1.35×`.
- **Headroom at 15.0 KB/s (AM 6 kHz):**
  - `15,000 / 3,060 = 4.90×` raw payload headroom (`~94.9 items/s` delivered vs `20 data chunks/s` needed = `4.75×` net item headroom).
  - Under **40% random pane drops** (`9.0 KB/s` surviving = `~57 items/s`), surviving delivery is still **`2.85×`** the 20 slots/s minimum required by `(4, 4)` MDS.
  - `max_items_per_pane = max(1, (profile.max_payload - 12) // (5 + chunk_bytes))`:
    - `AM (153 B)`: `BW-96 = 5`, `YUV-96 = 7`, `BW-128 = 10`, `YUV-128 = 14` items/pane.
    - `CLEAR (278 B)`: `BW-96 = 3`, `YUV-96 = 4`, `BW-128 = 5`, `YUV-128 = 8` items/pane.

### 14.2 12-Byte Safe Audio Stream Header & Item Layout (Big-Endian)
Reuses Mode 1's exact 12-byte stream header footprint and 5-byte item header:

| Offset | Type | Field | Description |
|---:|---|---|---|
| `0` | `uint8` | `tier_id` | `0 = AM (default)`, `1 = CLEAR`, `2 = FM` |
| `1` | `uint8` | `source_type` | `0 = FILE`, `1 = MIC` |
| `2..3` | `uint16` | `chunk_bytes` | `153` (AM), `278` (CLEAR), or `554` (FM) |
| `4..7` | `uint32` | `elapsed_ms` | Sender wall-clock stream position in milliseconds |
| `8` | `uint8` | `item_count` | Number of items in this pane (`1 .. max_items_per_pane`) |
| `9` | `uint8` | `k_data` | Always `4` (ADPCM data chunks per 200 ms group) |
| `10` | `uint8` | `n_parity` | Always `4` (GF(256) MDS parity slots per group; total `N = 8`) |
| `11` | `uint8` | `flags` | `bit 0 = EOS (0x01)`; `bits 1..2 = redundancy_mode (0..2) << 1`; `bits 3..7 = 0` |

Followed by `item_count` packed items, each `5 + chunk_bytes` bytes:
- `gid (uint32 BE)` | `sidx (uint8, 0..7)` | `slot_data (chunk_bytes B)`
- `sidx ∈ 0..3` are systematic ADPCM data chunks `d0..d3` (`chunk_id = gid * 4 + sidx`).
- `sidx ∈ 4..7` are systematic `(4, 4)` GF(256) MDS parity slots `p0..p3`.

### 14.3 Systematic `(4, 4)` GF(256) Cauchy MDS Code (`poly = 0x11D`)
Each 4-chunk group `[d0, d1, d2, d3]` is encoded independently per byte column into 8 slots using generator matrix `G = [I_4 ; P]` over `GF(256)` (`0x11D`, same `gf_mul` / `gf_inv` as Section 2).

The `4×4` parity matrix `P` is a column-normalized Cauchy matrix with `x = (0, 1, 2, 3)`, `y = (4, 5, 6, 7)`, `P[r][c] = gf_mul(y[c], gf_inv(x[r] ^ y[c]))`:

```
Slot 4 (Parity 0): [  1,   1,   1,   1]   (pure XOR: d0 ^ d1 ^ d2 ^ d3)
Slot 5 (Parity 1): [166,  70, 187, 123]   (0xA6, 0x46, 0xBB, 0x7B)
Slot 6 (Parity 2): [245, 104, 143,  82]   (0xF5, 0x68, 0x8F, 0x52)
Slot 7 (Parity 3): [210, 143, 245, 200]   (0xD2, 0x8F, 0xF5, 0xC8)
```

Because every square submatrix of `G` is invertible over `GF(256)`, **any 4 of the 8 slots** (`C(8, 4) = 70` combinations) uniquely recover all 4 data chunks via `4×4` Gauss-Jordan inversion over `GF(256)`.

### 14.4 SafeAudioEncoder Schedule (1.000× Pacing, Time-Diversity Interleaving & 8.0 s Carousel)
1. **Exact 1.000× Wall-Clock Pacing:** `due_chunk = floor(elapsed_ms / 50) + look_ahead`, `due_group = min(num_groups, max(1, ceil(due_chunk / 4)))`. Never races ahead of real time.
2. **Time-Diversity Pane Interleaving:** Every pane is always filled to `max_items_per_pane`, placing **at most 1 slot per group in any single pane** whenever `active_groups >= max_items_per_pane`. Dropping a pane therefore loses at most 1 of a group's 8 MDS slots rather than wiping out an entire group at once.
3. **Primary Pass:** Iterates `gid = 0 .. due_group - 1` (oldest unfinished due groups first) and emits `primary_slot_cursor[gid]` (`0..7`), advancing by 1 per group per pane.
4. **Deep 8.0 s Redundancy Carousel (`carousel_groups = 40` groups = 160 chunks = 8.0 s):**
   - Each group maintains its own `carousel_slot_cursor[gid]` so every carousel visit emits the next distinct MDS slot in cycle order (zero aliasing as the active window grows).
   - **`0 = STANDARD`:** `look_ahead = +4` chunks (`200 ms`), sweeps `40` groups newest-to-oldest, slot order `(0,1,2,3,4,5,6,7)`.
   - **`1 = HEAVY` (default):** `look_ahead = +8` chunks (`400 ms`), sweeps `40` groups newest-to-oldest, **parity-first** slot order `(4,5,6,7,0,1,2,3)`.
   - **`2 = PARANOID`:** `look_ahead = +12` chunks (`600 ms`), picks groups in the 8.0 s window minimizing `(carousel_tx_count[gid], gid)` (rarest retransmitted, tie-breaking by oldest group closest to aging out), parity-first slot order `(4,5,6,7,0,1,2,3)`.
5. **EOS:** `flags |= 0x01` once all primary slots across all groups are emitted and `elapsed_ms >= total_chunks * 50`.

### 14.5 SafeAudioDecoder & Soft-Stall Playout Semantics (Receiver)
1. **Ingest & `(4, 4)` MDS Recovery:** Any received `sidx < 4` is immediately inserted into `ready_chunks`. Once `len(group_slots[gid]) >= 4`, `mds_decode_group_4_4` recovers all 4 data chunks into `ready_chunks` and marks `gid` solved.
2. **8.0 s Pre-Roll Jitter Buffer:** Playout begins once `(max_chunk_seen - next_play_chunk_id + 1) >= 160` chunks (`8,000 ms`) or `EOS` is received.
3. **400 ms Soft-Stall (Never Snap Forward):** When `next_play_chunk_id` is missing from `ready_chunks`, the player **holds the playhead** and outputs silence for up to `max_stall_ms = 400 ms` waiting for late FEC recovery. If the chunk arrives during the stall, `stall_ms` resets to `0` and playout resumes seamlessly with zero lost audio. Only if `stall_ms` reaches `400 ms` does the receiver conceal that single 50 ms chunk (`conceal_chunk`, fading to silence after 3 consecutive misses) and advance `next_play_chunk_id += 1`. **Safe Audio NEVER snaps the playhead forward by multiple seconds.**
4. **Auto-Save WAV Compatibility:** Decoded 16-bit mono PCM chunks are identical to Mode 1 (`adpcm2.decode_chunk`), feeding `WavStreamRecorder` without modification.

---

## 15. OVDS v2.4 — Two-Way ACK-Accelerated File Transfer

**Cross-Language Reference:** `reference/two_way_ack2.py`, `test_two_way2.py`, `test_vectors_two_way.json`

OVDS v2.4 is a **100% additive overlay** on Mode 2 Safe File (`MODE_SAFE_FILE = 2`). Modes 0, 1, 2, and 3 remain completely untouched and retain all unidirectional defaults.

### 15.1 Channel Architecture (Screen-to-Screen Front Camera / Webcam)
- **Forward Channel (Zero Breaking Changes):** Transmits standard **Mode 2 Safe File** packets (same `file_id`, `G_SIZE = 32`, GF(256) RLNC, per-generation CRC-32, final SHA-256, and `OV2P` disk resume checkpoints). For front-camera / screen-to-screen Two-Way transfers, the sender renders **single-pane** grids (`BW-96` default for Phone↔Phone, `YUV-96` optional for sharper displays) with `FLAG_DUAL_PANE` cleared so the entire screen shows one crisp, large-module pane while the front camera / laptop webcam listens for ACKs.
- **Return Channel (`ACK-48`):** The receiver continuously flashes an ultra-coarse `48×27` pure B&W optical pane reporting completed generations, exact RLNC rank deficits, and final SHA-256 verification.
- **Seamless One-Way Fallback:** If the return camera loses lock (glare, obstruction, or talking to a one-way peer) for more than `ack_timeout_s = 3.0 s`, the sender automatically falls back to standard Mode 2 Pass 1 / Pass 2+ carousel over unconfirmed generations. Transfers never stall.

### 15.2 `ACK-48` Optical Pane Geometry & `RS(130, 98)`
Designed specifically for soft, fixed-focus phone front cameras and 720p laptop webcams at 25–40 cm (each module is 2× wider and 4× larger in area than `BW-96`):

| Parameter | Value | Notes |
|---|---|---|
| Grid Dimensions | `48 × 27` | Exact 16:9 aspect ratio (`1,296` total cells) |
| Quiet Zone | `Q = 3` white modules | Full canvas `54 × 33` modules (centered on `#0C0C0C`) |
| Corner Finders | 4 × `7×7` (`1:1:3:1:1`) in `8×8` corners | Reuses exact `_draw_finder` & `vision2` bloom-invariant detector |
| Finder Origins `(r0, c0)` | `(0,0)`, `(0,41)`, `(20,0)`, `(20,41)` | 1-module white quiet border on inner sides of each `8×8` corner |
| Finder Centers `(x, y)` | `(3.5,3.5)`, `(44.5,3.5)`, `(3.5,23.5)`, `(44.5,23.5)` | Landscape center aspect ratio `41.0 / 20.0 = 2.05` |
| Corner Exclusion Cells | `4 × (8 × 8) = 256` | Excluded from data mapping |
| Data Cells / Bits | `1,296 - 256 = 1,040` bits | **`130` bytes exact (0 wasted padding bits)** |
| Error Correction | **`RS(130, 98)`** over `GF(256)` | `poly = 0x11D`, `FCR = 0`, `nsym = 32`, **`t = 16` byte-error correction** |
| Whitening Mask | `xorshift32_bytes(0x4F563241, 130)` | Seed = ASCII `"OV2A"` (`0x4F563241`); guarantees ~50/50 B/W balance |
| Bit Mapping | Row-major, MSB-first | `grid[r][c] = (whitened[i] >> (7 - b)) & 1` (`0`=Black, `1`=White) |

### 15.3 Orientation, Aspect Ratio & Front-Camera Mirror Resilience
Front cameras (Android CameraX `LENS_FACING_FRONT` and browser `getUserMedia` webcams) frequently deliver horizontally mirrored video frames, and handheld phones may be inverted (`180°`) or held in portrait (`90°`):
1. **Multiscale Finder Detection:** Because `ACK-48` modules are large (`20–36 px` on 1080p), the decoder runs `vision2.detect_finder_clusters` on a 2× downsampled `Y` plane first (bringing modules into the `10–18 px` sweet spot and cutting CPU cost 4×), with full-res (distant phones) and 3× downsampled (very close phones) fallbacks.
2. **Rectangular Quad Ordering:** Accepts landscape aspect ratios `1.20–3.40` (nominal `2.05`) and 90°-rotated portrait ratios `0.29–0.84` (rotating the corner mapping so the long axis maps to 48 columns).
3. **4-Symmetry Trial:** After homography warp and 2D illumination-plane (plus local-tile fallback) thresholding, the decoder tests all 4 symmetries on the `27×48` binary matrix:
   - `normal` (`grid`), `flip_h` (`grid[:, ::-1]` — horizontally mirrored front camera), `rot180` (`grid[::-1, ::-1]`), and `flip_v` (`grid[::-1, :]`).
   - Protected jointly by `RS(130, 98)` (`nsym = 32`), magic `"OV2A"`, `version == 1`, `state <= 3`, `deficit_count <= 8`, and IEEE `CRC-32`, eliminating false positives across all 4 orientations.

### 15.4 `AckPacket` Binary Wire Format (98 Bytes Fixed, Big-Endian)

| Offset | Type | Field | Description |
|---:|---|---|---|
| `0` | `4 B` | `magic` | `"OV2A"` (`0x4F563241`) |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `state` | `0 = LISTENING`, `1 = RECEIVING`, `2 = COMPLETE_VERIFIED`, `3 = HASH_MISMATCH` |
| `6` | `uint16` | `ack_seq` | Monotonic receiver ACK counter (wraps mod 65536; measures return liveness) |
| `8` | `uint32` | `file_id` | Mode 2 `file_id` (`0` when `LISTENING`) |
| `12` | `uint16` | `total_gens` | Total generations from `META` (`0` if `META` not yet received) |
| `14` | `uint16` | `completed_gens` | Count of SOLVED & CRC-32 verified generations |
| `16` | `uint16` | `bitmap_base_gen` | Starting generation index for `gen_bitmap` (byte-aligned in 8-gen steps when `total_gens > 384`) |
| `18` | `48 B` | `gen_bitmap` | `384` bits (`bit j = (gen_bitmap[j >> 3] >> (j & 7)) & 1` is `1` iff gen `bitmap_base_gen + j` is SOLVED) |
| `66` | `uint8` | `deficit_count` | Number of valid entries in `priority_deficits` (`0..8`) |
| `67` | `24 B` | `priority_deficits` | `8` fixed 3-byte tuples `(gen_id: uint16 BE, missing_rank: uint8)`; unused slots zero-filled |
| `91` | `uint8` | `rx_fps_x10` | Receiver measured forward pane decode rate × 10 (clamped `0..255`) |
| `92` | `uint16` | `reserved` | `0x0000` |
| `94` | `uint32` | `crc32` | IEEE CRC-32 over bytes `0..93` |

### 15.5 `SafeFileAckScheduler` & `SafeFileAckResponder` Semantics
- **`SafeFileAckResponder` (Receiver):** Inspects `SafeFileDecoder` state, sets `state` (`LISTENING`, `RECEIVING`, `COMPLETE_VERIFIED`, or `HASH_MISMATCH`), slides `bitmap_base_gen` past solved generations for files with `>384` generations, sets solved bits in `gen_bitmap`, and populates `priority_deficits` with up to 8 lowest incomplete generations and their exact `missing_rank = max(1, k_g - rank)`.
- **`SafeFileAckScheduler` (Sender):** Wraps `SafeFileEncoder` without modifying Mode 2:
  1. **Immediate Stop:** On `state == COMPLETE_VERIFIED` for matching `file_id`, sets `complete_verified = True` and stops emitting frames.
  2. **Confirmed-Generation Skipping:** Adds every set bit in `gen_bitmap` to `confirmed_gens`; confirmed generations are skipped forever.
  3. **Targeted Deficit Repairs:** When ACKs are active (`now_s - last_ack_time <= 3.0 s`), after a generation's Pass-1 systematic sweep completes (or when a resumed partial transfer reports `missing_rank < remaining_systematic`), enqueues `missing_rank + deficit_margin` (default `margin = 1`) fresh linearly independent RLNC repair packets for each priority deficit generation.
  4. **META Economy:** Emits `META` on ticks `0, 1`, every 5 ticks until `total_gens > 0` is acknowledged, and suppresses redundant `META` frames once `receiver_has_meta == True` while ACKs are active.
  5. **3.0 s Automatic Fallback:** If no valid ACK arrives within `3.0 s`, seamlessly reverts to standard Mode 2 Pass 1 / Pass 2+ round-robin carousel over unconfirmed generations, resuming deficit-driven scheduling the instant a fresh ACK is decoded.
