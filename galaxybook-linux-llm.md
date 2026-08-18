---
type: project
tags: [linux, fedora, local-llm, ollama, hardware, galaxybook]
created: 2026-08-05
---

# Galaxy Book → Linux local-LLM box

Repurposing an unused Samsung Galaxy Book3 (touchscreen convertible) as a Linux
machine for running local LLMs. **Full wipe of Windows** — decided 2026-08-05.

## Hardware

| | |
|---|---|
| CPU | Intel i5-1340P (13th gen, 4 P-core + 8 E-core) |
| RAM | 8 GB, **soldered LPDDR — not upgradeable** |
| Storage | 238 GB NVMe + microSD slot (expandable) |
| GPU | Iris Xe integrated only. The "128 MB" Windows reports is the BIOS-reserved aperture, not VRAM — there is no discrete GPU path |

**The binding constraint is 8 GB RAM.** After OS overhead, ~5.5 GB is available
for a model. Everything else in the plan follows from this.

## Decisions

- **OS: Fedora Workstation (GNOME)** — chosen for touchscreen/stylus support
  (best on Linux) and fast kernel cadence for Raptor Lake + the
  `samsung-galaxybook` platform driver. Lightweight DEs rejected: they save
  ~400 MB, which doesn't change which model fits, and cost the touch experience.
- **Full disk wipe**, automatic partitioning, btrfs, no separate `/home`.
- **SD card is archive-only, not for active models.** Ollama mmaps model files;
  under memory pressure the kernel re-reads evicted pages from disk, so a model
  on a ~90 MB/s card stalls mid-generation. Format ext4 (exFAT lacks POSIX
  permissions).
- **Frontend: Alpaca (Flatpak), not Open WebUI.** Open WebUI + Docker + Python
  costs ~1 GB RAM that should be model — see [[local-llm-setup]] for the
  memory-pressure problems this already caused on the Mac.

## Model sizing

| Use | Size | Quant | Verdict |
|---|---|---|---|
| Daily driver | 3–4B | Q4_K_M (~2.5 GB) | Comfortable, ~10–15 tok/s est. |
| Coding | 7B coder | Q4_K_M (~4.3 GB) | Fits, close other apps |
| Occasional "big" | 8B | Q4_K_M (~4.9 GB) | ~4–7 tok/s, tedious |

Rule that outlives model names: **≤4B for anything that should feel responsive.**

## Gotchas to expect

- **BIOS (F2 at Samsung logo):** set storage mode to **AHCI** if Intel RST/VMD is
  offered — otherwise the installer sees no disk. Disable Fast Boot. Leave
  Secure Boot **on** (Fedora is signed). F10 = boot menu.
- **Speakers are the most common Galaxy Book Linux failure** — amplifiers need an
  ALSA UCM profile not present for every model variant. Test early. Fixes and the
  DKMS driver: `joshuagrisham/samsung-galaxybook-extras` on GitHub.
- Fingerprint reader almost certainly unsupported.

## Key config

Add an 8 GB btrfs swapfile on top of Fedora's default zram. Ollama systemd
override:

```ini
Environment="OLLAMA_KEEP_ALIVE=5m"
Environment="OLLAMA_CONTEXT_LENGTH=4096"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
```

`MAX_LOADED_MODELS=1` matters most — without it, switching models in a GUI can
leave two resident and OOM the box. Cap context because KV cache grows with it
and is the usual silent OOM cause.

Verify with `ollama run <model> --verbose` — 10+ tok/s means it's working;
2–3 tok/s means something is swapping.

## Status

Planned, not yet executed. Next step is the install itself.

Related: [[local-llm-setup]]
