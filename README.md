# linux-mauri870

My personal Linux kernel, tuned for gaming on modern hardware. Built with the latest LLVM toolchain targeting native compilation, configured with a 1000Hz tick rate, NTSYNC for low-latency synchronization, Transparent Hugepages, full preemption, sched_ext, and NOHZ_FULL tickless support. Patched with BORE scheduling, HDMI 2.1 48Gbps with ALLM(auto low-latency) and VRR(FreeSync) for AMD GPUs, Google's BBRv3 TCP congestion control, increased power limit for AMD GPUs and various desktop-focused tweaks.

- Linux mainline v7.4
- Config
  - `PREEMPT_FULL`
  - `sched_ext`
  - `TRANSPARENT_HUGEPAGE_MADVISE`
  - `NTSYNC`
  - `NOHZ_FULL` for optional tickless
  - 1000 Hz tick rate
  - LLVM/Clang + -O3 + ThinLTO + `-march=native`
- Patches
  - `drm:` [HDMI FRL (HDMI 2.1(48 Gbps), VRR(FreeSync), ALLM (Auto Low Latency Mode), 10-bit 4:4:4 support for AMD GPUs)](https://lore.kernel.org/dri-devel/20260910213040.826425-1-alexander.deucher@amd.com/)
  - `sched:` [BORE (Burst-Oriented Response Enhancer) scheduler](https://github.com/firelzrd/bore-scheduler)
  - `compiler:` [LLVM Polly (polyhedral loop optimizer for better cache locality and parallelism)](https://github.com/CachyOS/kernel-patches/blob/master/7.0/misc/0001-clang-polly.patch)
  - `mm:` [Lazy RSS stat percpu counters (faster fork/exec for single-threaded tasks)](https://lore.kernel.org/lkml/20251127233635.4170047-2-krisman@suse.de/)
  - `compiler:` CONFIG_CC_OPTIMIZE_FOR_PERFORMANCE uses -O3
  - `x86:` Disable Split Lock mitigation
  - `net:` [Google's BBR3 for TCP congestion control](https://github.com/google/bbr/tree/v3)
  - `time:` [tick/nohz: Fix wrong NOHZ idle CPU state](https://lore.kernel.org/lkml/20260203-fix-nohz-idle-v1-1-ad05a5872080@os.amperecomputing.com/)
  - `drm/ttm:` [VRAM pressure: keep protected workloads in VRAM when GPU memory runs low](https://pixelcluster.github.io/VRAM-Mgmt-fixed/)
  - `sched:` more aggressive idle load balancing (halved avg_idle threshold)
  - `mm:` raise default max_map_count to INT_MAX (prevents game crashes from VMA exhaustion)
  - `net:` increase default socket buffer size by 4x
  - `sched:` rate-limit `sched_yield` to once per jiffy (fixes Proton/Wine games that spam yield)
  - `mm:` place shared libraries below PIE binary in address space (better code/library cache locality)
  - `mm:` use `mmput_async` on process exit (avoids blocking mm teardown under memory pressure)
  - `locking/rwsem:` spin faster on rwsem owner (reduces contention on mixed read/write workloads)
  - `time:` reduce default `timer_slack_ns` from 50µs to 50ns (tighter hrtimer coalescing window for nanosleep/select/futex; inherited by all processes from PID 1)
  - `sched/wait`: do accept() in LIFO order for cache efficiency
  - `boot:` parallelize ATA and GPU initialization
  - `net:` increase TCP write buffer limit from 4MB to 16MB
  - `drm/amdgpu:` raise SMU maximum power limit by 15% ([capped by the driver](https://github.com/torvalds/linux/commit/1958946858a62b6b5392ed075aa219d199bcae39) since v6.7).

## Build & Install

Compiling the kernel takes around 15-20min on a 9950X3D with the default `-j$(nproc)`.

```sh
makepkg -si -f
```

## Recommendations

### Optional packages

Install `dmemcg-booster` and `plasma-foreground-booster-dmemcg` to make use of the cgroup vram patch.

###  Kernel Boot Args

Add these to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, then run `sudo grub-mkconfig -o /boot/grub/grub.cfg`.

#### General

- `mitigations=off` turns off CPU vulnerability mitigations, trading security for performance.
- `nowatchdog` turns off the lockup detectors.
- `zswap.enabled=0` if you swap to zram, so pages are not compressed twice.

#### amdgpu

- `amdgpu.ppfeaturemask=0xffffffff` enables OverDrive (clock and voltage controls), which is off by default.
- `amdgpu.ignore_min_pcap=1` allows a power limit below the card's minimum. The 15% higher maximum needs no boot arg.
- `amdgpu.dcfeaturemask=0x402` enables HDMI FRL on 7.3 and older. It is on by default since 7.4.

#### nohz

These are optional. They only help if you pin the game or another latency sensitive task to the tickless CPUs, for example with `taskset`, and `nohz_full` adds some cost to every kernel entry and exit, so measure before keeping them.

For dual-CCD asymmetric CPUs such as 9950X3D/9900X3D, the [kernel boot args](https://wiki.archlinux.org/title/Kernel_parameters) below make the X3D cores run tickless and move IRQs to CCD1. `rcu_nocbs` is not needed, `nohz_full` already offloads RCU callbacks from those CPUs.

```bash
C=$(nproc); Q=$((C/4)); H=$((C/2)); echo "nohz_full=1-$((Q-1)),${H}-$((H+Q-1)) irqaffinity=${Q}-$((H-1)),$((H+Q))-$((C-1))"
# cpu 0 can't be tickless
nohz_full=1-7,16-23 irqaffinity=8-15,24-31
```

For a 9950X3D2 I advise to set CCD1 cores as nohz_full and move system tasks to CCD0. Since cpu0 is the BSP it cannot be made tickless, so you might as well isolate CCD1 for gaming instead.

