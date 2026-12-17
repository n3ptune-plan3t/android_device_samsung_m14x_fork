# Samsung Galaxy F14 5G (`m14x` / `SM-E146B`) — Device Tree

Device tree for building **crDroid / LineageOS** for the **Samsung Galaxy F14 5G** (Exynos 1330 / `s5e8535`).

## Branches
- **`lineage-23.2`** — crDroid 12.14 / Android 16 (primary daily-driver baseline)
- **`lineage-24.0`** — LineageOS 24.0 / Android 17 (experimental bring-up, 64-bit only)

## Dependencies
See `crdroid.dependencies` on each branch. After `repo sync`, initialize the `PhhIms` submodules:
```bash
git -C packages/apps/PhhIms submodule update --init --recursive
```

## Credits & Attribution
All upstream repositories, base trees, cherry-picked commits, and ported fixes are tracked in **[CREDITS.md](CREDITS.md)**.
