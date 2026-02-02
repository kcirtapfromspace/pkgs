# RPi5 Ethernet Fix - Evaluation and Next Steps

## The Core Problem (from TROUBLESHOOTING_SUMMARY.md)

**Fundamental incompatibility:** RPi5 requires 16K memory pages for networking, but Talos's mount API fails on 16K page kernels.

| Configuration | Kernel | Pages | Networking | Talos Boot |
|--------------|--------|-------|------------|------------|
| RPi kernel | 6.12.25 | 16K | ✅ Works | ❌ Shadow bind mount EINVAL |
| Talos kernel | 6.18.6 | 4K | ❌ No NIC activity | ✅ Boots cleanly |

**We are in the second scenario** - using a 4K page kernel where Talos boots but networking doesn't initialize.

## What We Tried This Session

### 1. Matching Kernel and DTB Versions
- Built custom imager with talos-rpi5 kernel (6.12.25)
- **Result:** Fixed `clk_rp1_xosc not found` error, RP1 initializes
- **Status:** ✅ Partial success - RP1 works, ethernet still broken

### 2. DTB Overlay to Remove PHY Reset GPIO
- Created `disable-eth-phy-reset.dtbo` to skip GPIO manipulation
- **Result:** Overlay loads, but PHY still doesn't connect
- **Status:** ❌ Problem is deeper than GPIO

## Key Diagnostic Findings

1. U-Boot sees ethernet (`Net: eth0: ethernet@100000`) - hardware works
2. macb driver registers eth0 with MAC address
3. **No MDIO/phylink activity** - zero PHY detection messages
4. RP1 pinctrl driver not registering (no GPIO controller messages)
5. Kernel config is correct (MACB=y, PHYLIB=y, PHYLINK=y, BROADCOM_PHY=y)

## Root Cause

The 4K page kernel doesn't properly initialize RP1 ethernet's MDIO bus. The kernel config is fine - the issue is architectural:
- RPi DTB files may be incompatible with mainline PCIe-based RP1 discovery
- Rev 1.1 boards may need kernel 6.19+
- Network DMA buffers may require 16K alignment

## Viable Options (USB networking excluded)

### Option A: Try Kernel 6.19+ (P0 - Quick Win)
**Hypothesis:** Mainline 6.19 has better RPi5 rev 1.1 support
- Update kernel source to 6.19.x
- Keep 4K pages
- Test if NIC initializes

### Option B: Use Mainline DTB Files
**Hypothesis:** RPi DTB expects RPi kernel, mainline DTB expects PCIe discovery
- Extract DTB from kernel build (not RPi firmware)
- Replace DTB files in boot partition
- Test with current kernel

### Option C: Build Hybrid Kernel (16K + mount fix)
**Hypothesis:** Force RPi kernel to work with Talos mounts
- Use RPi kernel 6.12.x with 16K pages (networking works)
- Debug/fix the EINVAL from `open_tree(OPEN_TREE_CLONE)`
- Talos already has fallback code in `internal/pkg/mount/v3/mount.go`

### Option D: Enable Debug Logging
**Hypothesis:** RP1/MACB driver is failing silently
- Boot with `loglevel=7 dyndbg="+p"`
- Identify where network initialization fails
- Use findings to determine fix

### Option E: Report and Wait
- File detailed issue to talos-rpi5 and/or siderolabs
- Monitor upstream for fixes

---

## Chosen Approach: Option C - 16K Kernel + Fix Mounts

### Why This Approach
- Networking is **proven to work** with 16K pages
- The mount fallback code already exists but isn't triggering correctly
- This fixes a known, specific issue rather than hoping for magic

### Implementation Plan

#### Phase 1: Reproduce with 16K Kernel
1. Modify kernel config to enable 16K pages:
   ```
   # In checkouts/pkgs/kernel/build/config-arm64
   # CONFIG_ARM64_4K_PAGES is not set
   CONFIG_ARM64_16K_PAGES=y
   ```
2. Rebuild kernel package and imager
3. Flash and boot - verify networking works (NIC lights on)
4. Capture exact error messages from shadow bind mount failures (via UART)

#### Phase 2: Debug Mount Fallback
1. Check where EINVAL is returned - `open_tree`, `MountSetattr`, or `MoveMount`?
2. The fallback in `internal/pkg/mount/v3/mount.go` catches EINVAL for each call
3. Identify why fallback isn't working:
   - Is EINVAL being returned but not caught?
   - Is another error code being returned?
   - Is the fallback itself failing?

#### Phase 3: Fix or Extend Fallback
Options:
1. **Add logging** to mount.go to trace exactly what's happening
2. **Check other mount call sites** - there may be places without fallback
3. **Fix the fallback logic** if it's broken
4. **Force fallback mode** for 16K kernels via detection

### Key Files
- `checkouts/talos/internal/pkg/mount/v3/mount.go` - existing fallback code
- `checkouts/pkgs/kernel/build/config-arm64` - kernel config
- `checkouts/pkgs/Pkgfile` - kernel version settings

### Verification
1. Boot RPi5 with 16K kernel
2. Talos completes boot without mount errors
3. Ethernet has link (NIC lights on)
4. DHCP obtains IP address
5. Node can join cluster
