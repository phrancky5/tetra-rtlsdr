# TETRA-RTLSDR-NXC2 — Fork Changelog

> **Author:** Max Elevation
> **Fork:** [phrancky5/tetra-rtlsdr](https://github.com/phrancky5/tetra-rtlsdr)
> **Upstream:** [alphafox02/tetra-rtlsdr](https://github.com/alphafox02/tetra-rtlsdr)
> **Branch:** `nxc2`
> **Date:** 2026-03-20

---

## Summary

This fork adds a **complete TETRA receive stack build for WSL Ubuntu 24.04**,
a **Windows/WSL integration layer**, and a **Flask-based web GUI** on top of
the upstream `tetra-rtlsdr` C binary. Since this environment is not DragonOS
(which ships these components pre-built), all four TETRA stack components were
built from source. The core C codebase is **unmodified** — all changes are
additive, in new files outside the original source tree.

| Category | What changed | Impact on upstream |
|---|---|---|
| Full TETRA stack build | osmo-tetra, telive-2, speech codec, tetra-rtlsdr | None — built in `/home/nx/` |
| WSL standalone build | Isolated build under `/home/nx/tetra-rtlsdr-standalone/` | None — no source changes |
| PowerShell launcher | New `Start-TetraRtlsdr.ps1` | None — new file |
| Flask GUI | New `gui/` directory | None — new directory |
| Documentation | New `Docs/TETRA-RTLSDR-NXC2.md` | None — new file |

---

## Security Audit (Upstream Code)

The upstream C codebase was reviewed in full (10 `.c`, 10 `.h`,
`CMakeLists.txt`) before building. **No malicious code found.**

- No backdoors, reverse shells, or data exfiltration
- No arbitrary command execution — `execl()` in `channel_mgr.c` only runs the
  user-specified `tetra-rx` path with hardcoded safe arguments
- No file writes outside `/tmp` — FIFOs use PID-namespaced paths
  (`/tmp/tetra_<pid>_chN`) with mode `0600`, cleaned on exit
- No obfuscated code or encoded payloads
- Dependencies are standard open-source: `librtlsdr`, `liquid-dsp`, `pthreads`, `libm`

---

## New Files Added

### 1. `Start-TetraRtlsdr.ps1` — PowerShell CLI Launcher

**Location:** Repository root

Wrapper script that launches the WSL-built binary directly from a Windows
PowerShell prompt. Forwards all arguments transparently.

```powershell
.\Start-TetraRtlsdr.ps1 -h                        # show help
.\Start-TetraRtlsdr.ps1 -l                        # list RTL-SDR devices
.\Start-TetraRtlsdr.ps1 -S 380e6:400e6 -g 48      # scan for TETRA
.\Start-TetraRtlsdr.ps1 -f 392.640e6 -g 48 -a     # demod + ASCII spectrum
```

**Key details:**
- Verifies the WSL binary exists before attempting to run
- Shows usage examples when called with no arguments
- No system PATH modification — runs from project directory

---

### 2. `gui/app.py` — Flask Web GUI Backend

**Location:** `gui/app.py`

Python/Flask application that provides a modern web dashboard for controlling
tetra-rtlsdr. Manages the C binary as a subprocess.

**Architecture:**
```
Flask (port 5000) ── serves GUI, REST API, log SSE stream
C binary (port 8888) ── provides spectrum SSE (when running with -w)
Browser ── connects to both via localhost
```

**REST API endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Dashboard HTML |
| `GET` | `/api/status` | Process status, mode, config |
| `POST` | `/api/start` | Start demod/scan (JSON body with config) |
| `POST` | `/api/stop` | Stop the running process |
| `GET/POST` | `/api/config` | Get or update configuration |
| `GET` | `/api/devices` | List RTL-SDR devices |
| `GET` | `/api/logs` | Recent log entries (JSON array) |
| `GET` | `/api/scan_results` | Scanner hit results |
| `GET` | `/stream/logs` | Server-Sent Events log stream |

**Operating modes:**
- **Single channel** — demod one frequency, output to stdout/pipe
- **Multi-channel** — auto-discover + demod up to 6 channels (`-T` mode)
- **Scanner** — sweep frequency range for TETRA channels

**Process management:**
- Subprocess launched in its own process group (`os.setsid`)
- Clean shutdown via `SIGTERM` → `SIGKILL` fallback
- stderr parsing for real-time log streaming with level classification
- Scan results extracted from stderr with regex parsing

---

### 3. `gui/templates/index.html` — Dashboard UI (Planned)

High-tech web dashboard featuring:
- Real-time spectrum waterfall (proxied from C binary's SSE)
- Frequency/gain controls with direct tuning
- Scanner with results table
- Live activity log with color-coded levels
- RTL-SDR device selector
- Multi-channel status display

---

### 4. `Docs/TETRA-RTLSDR-NXC2.md` — This Document

Fork changelog and integration documentation.

---

## Full TETRA Stack Build (Non-DragonOS)

Since this system runs WSL Ubuntu 24.04 (not DragonOS), the complete TETRA
receive pipeline was built from source per the upstream README.md
"Building on Other Systems" section. All four components are required for
full TETRA decoding with voice.

### Pipeline Architecture

```
RTL-SDR ──► tetra-rtlsdr ──► FIFOs (/tmp/tetra_<pid>_chN)
                                  │
                                  ▼
                              tetra-rx (osmo-tetra) ──► telive / rxx
                                  │
                                  ▼
                           speech codec (cdecoder/sdecoder) ──► audio
```

### Component 1: osmo-tetra-sq5bpf-2 (tetra-rx)

TETRA layer-2/3 decoder — reads demodulated bits from FIFOs and decodes
TETRA signaling and traffic channels.

```bash
cd /home/nx
git clone https://github.com/sq5bpf/osmo-tetra-sq5bpf-2
cd osmo-tetra-sq5bpf-2/src
make -j4
```

**Build result:**
```
Binary:    /home/nx/osmo-tetra-sq5bpf-2/src/tetra-rx
Type:      ELF 64-bit LSB pie executable, x86-64
Size:      604 KB (dynamically linked)
Status:    0 errors, warnings only (upstream code)
```

**Dependencies:** `libosmocore-dev` 1.7.0

### Component 2: TETRA Speech Codec (ETSI)

Standard and AMR TETRA speech codecs — needed for voice decryption/playback.
Uses upstream patched ETSI reference implementation.

```bash
cd /home/nx/osmo-tetra-sq5bpf-2/codec
bash download_and_patch.sh   # downloads from ETSI, verifies MD5, applies patches
make -C c-code -j4
make -C amr-code -j4
```

**Build result:**
```
c-code/cdecoder:     35 KB — standard codec channel decoder
c-code/sdecoder:     63 KB — standard codec speech decoder
c-code/ccoder:       encoder (for reference/testing)
c-code/scoder:       encoder (for reference/testing)
amr-code/cdecoder:   121 KB — AMR codec channel decoder
amr-code/ccoder:     encoder (for reference/testing)
Status:              0 errors, warnings only (ETSI reference code)
```

**Patches applied by `download_and_patch.sh`:**
- `makefile-cleanups` — build system fixes
- `fix_64bit` — 64-bit platform compatibility
- `round_private` — avoid symbol collision with system `round()`
- `filename-case` — case sensitivity fixes for Linux
- `log_stderr` — redirect debug logging to stderr

### Component 3: telive-2 (TETRA Live Monitor)

Interactive TETRA monitoring UI and channel recorder.

```bash
cd /home/nx
git clone https://github.com/sq5bpf/telive-2
cd telive-2
make -j4
```

**Build result:**
```
Binary:    /home/nx/telive-2/telive    (173 KB, ELF 64-bit, ncurses UI)
Script:    /home/nx/telive-2/rxx       (5.6 KB, POSIX shell launcher)
Status:    0 errors, warnings only (upstream code)
```

**Dependencies:** `libncurses-dev` 6.4

### Component 4: tetra-rtlsdr (RF Demodulator)

See [WSL Build — Isolation Details](#wsl-build--isolation-details) below.

### All TETRA Stack Binaries

| Component | Path | Size |
|---|---|---|
| tetra-rtlsdr | `/home/nx/tetra-rtlsdr-standalone/build/tetra-rtlsdr` | 98 KB |
| tetra-rx | `/home/nx/osmo-tetra-sq5bpf-2/src/tetra-rx` | 604 KB |
| cdecoder (standard) | `/home/nx/osmo-tetra-sq5bpf-2/codec/c-code/cdecoder` | 35 KB |
| sdecoder (standard) | `/home/nx/osmo-tetra-sq5bpf-2/codec/c-code/sdecoder` | 63 KB |
| cdecoder (AMR) | `/home/nx/osmo-tetra-sq5bpf-2/codec/amr-code/cdecoder` | 121 KB |
| telive | `/home/nx/telive-2/telive` | 173 KB |
| rxx | `/home/nx/telive-2/rxx` | 5.6 KB |

---

## WSL Build — Isolation Details

The C binary is built inside WSL Ubuntu 24.04 into a **self-contained
directory** that does not interfere with other WSL applications:

| Concern | How it's isolated |
|---|---|
| Install location | `/home/nx/tetra-rtlsdr-standalone/` — no system installs |
| Shared libraries | Links to system `librtlsdr.so.2`, `libliquid.so.1` (read-only) |
| Temp files | FIFOs use PID-namespaced paths, cleaned on exit |
| Network ports | Web waterfall only with `-w PORT` (disabled by default) |
| System services | No daemons, systemd units, or cron jobs |
| PATH | Not modified — binary stays in its own directory |

**Build commands used:**
```bash
# (inside WSL)
mkdir -p /home/nx/tetra-rtlsdr-standalone
cp -r /mnt/f/HAMAPPS/tetra-rtlsdr-main/tetra-rtlsdr-main/* \
      /home/nx/tetra-rtlsdr-standalone/
cd /home/nx/tetra-rtlsdr-standalone
cmake -B build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/home/nx/tetra-rtlsdr-standalone/install
cmake --build build -j$(nproc)
```

**Build result:**
```
Binary:    /home/nx/tetra-rtlsdr-standalone/build/tetra-rtlsdr
Type:      ELF 64-bit LSB pie executable, x86-64
Size:      98 KB (dynamically linked)
Compiler:  GCC 13.3.0, Release (-O3)
Status:    0 errors, 0 warnings
```

**Dependencies (all pre-installed on Ubuntu 24.04):**
- `librtlsdr-dev` 2.0.1
- `libliquid-dev` 1.6.0
- `cmake` ≥ 3.12
- `gcc`
- `pkg-config`

---

## Upstream Source — Unchanged

The following upstream files are present but **not modified**:

```
tetra-rtlsdr-main/
├── CMakeLists.txt
├── DEVELOPMENT.md
├── README.md
├── ascii_display.c / .h
├── channel_mgr.c / .h
├── dqpsk_demod.c / .h
├── main.c
├── rtlsdr_source.c / .h
├── rtltcp_source.c / .h
├── scanner.c / .h
├── spectrum.c / .h
├── tetra_decode.c / .h
└── web_server.c / .h
```

All 10 source files and 10 headers are byte-identical to upstream
[alphafox02/tetra-rtlsdr](https://github.com/alphafox02/tetra-rtlsdr).

---

## Directory Layout (Fork)

```
tetra-rtlsdr/                          ← repository root
├── Docs/
│   └── TETRA-RTLSDR-NXC2.md          ← this document (NEW)
├── gui/
│   └── app.py                         ← Flask GUI backend (NEW)
├── Start-TetraRtlsdr.ps1             ← PowerShell launcher (NEW)
└── tetra-rtlsdr-main/                ← upstream source (UNCHANGED)
    ├── CMakeLists.txt
    ├── main.c
    ├── dqpsk_demod.c / .h
    ├── rtlsdr_source.c / .h
    ├── rtltcp_source.c / .h
    ├── scanner.c / .h
    ├── spectrum.c / .h
    ├── web_server.c / .h
    ├── channel_mgr.c / .h
    ├── ascii_display.c / .h
    ├── tetra_decode.c / .h
    ├── DEVELOPMENT.md
    └── README.md
```

---

## Credits

- **Fork author:** Max Elevation — [phrancky5/tetra-rtlsdr](https://github.com/phrancky5/tetra-rtlsdr)
- **Upstream:** [alphafox02/tetra-rtlsdr](https://github.com/alphafox02/tetra-rtlsdr) — CEMAXECUTER LLC, GPL-3.0
- **TETRA stack:** [telive-2](https://github.com/sq5bpf/telive-2) / [osmo-tetra-sq5bpf-2](https://github.com/sq5bpf/osmo-tetra-sq5bpf-2) by Jacek Lipkowski SQ5BPF
