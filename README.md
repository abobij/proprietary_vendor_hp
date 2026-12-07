# Proprietary Vendor Blobs for HP MSM8996 (`raptor` / `falkon`)

Proprietary firmware, HAL libraries, and board configuration files for HP Pro x3 (`raptor`) and HP Elite x3 (`falkon`), targeting LineageOS 17.1.

## Layout

- `msm8996-common/` — blobs shared identically between `raptor` and `falkon`
- `raptor/` — `raptor`-specific blobs and appended stock DTB bundle (`boot/stock-dtbs.bin`)
- `falkon/` — `falkon`-specific blobs and appended stock DTB bundle (`boot/stock-dtbs.bin`)

## Regenerating

Makefiles and `proprietary/` trees are generated using the standard LineageOS extraction scripts in `device/hp`:

```bash
cd device/hp/raptor && ./extract-files.sh
cd device/hp/falkon && ./extract-files.sh
```
