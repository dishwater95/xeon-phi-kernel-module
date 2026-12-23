# Overview #

This repository contains source code for the Intel kernel module distributed
with MPSS 3.8.6 for the Xeon Phi x100 family (Knights Corner). It has been
modified for compatibility with newer Linux kernels.


# Status #

Verified to build against Linux 7.3.10-gentoo-dist-hardened (GCC 16.2.1,
x86_64) in a machine with an Intel Xeon Phi 7210. `make` produces `mic.ko`
with no errors, `modpost` reports no unresolved symbols, and `modinfo` shows
`depends:` empty (everything the module needs comes from the kernel image).
Loading and exercising the module on that kernel has not been verified yet.

Previously this tree was verified to build and run on Debian 10.9 (buster)
with Linux kernel 4.19.181-1 and Intel Xeon Phi 5110P cards. Kernels that old
are no longer maintained here: the `LINUX_VERSION_CODE` compatibility
conditionals have been collapsed into their modern branches, so building
against a 4.19-era tree is expected to fail. Only the host driver (`mic.ko`,
`MIC_CARD_ARCH = k1om`) is built and checked; the card-side sources under
`ras/`, `vcons/`, `virtio/`, `ramoops/`, `mpssboot/` and `pm_scif/` are
updated for style but have not been compiled.


# Instructions #

The steps below were written for Debian 10 (buster) and are kept as a
reference. Use them as a reference, adapting them to your specific machine and
distribution. On Gentoo, install the sources for the running kernel (for
example `emerge --ask sys-kernel/gentoo-sources`) and check that
`/lib/modules/$(uname -r)/build` points at them before compiling; the sample
`uname -a` and `dpkg -l` output below is Debian-specific.

Before compiling the kernel module, verify that relevant kernel headers are
installed.

    % uname -a
    Linux frostburg 4.19.0-16-amd64 #1 SMP Debian 4.19.181-1 (2021-03-19) x86_64 GNU/Linux
    % dpkg -l | grep linux-header
    ii  linux-headers-4.19.0-16-amd64    4.19.181-1                        amd64        Header files for Linux 4.19.0-16-amd64
    ii  linux-headers-4.19.0-16-common   4.19.181-1                        all          Common header files for Linux 4.19.0-16
    ii  linux-headers-amd64              4.19+105+deb10u11                 amd64        Header files for Linux amd64 configuration (meta-package)

Now download and compile the updated version of the Intel kernel driver found
in this repository. Sample compilation output is included below.

    % git clone https://github.com/subgeniuskitty/xeon-phi-kernel-module
    % cd xeon-phi-kernel-module/
    % make clean all
    make -C /lib/modules/4.19.0-16-amd64/build M=xeon-phi-kernel-module modules \
            INSTALL_MOD_PATH=
    make[1]: Entering directory '/usr/src/linux-headers-4.19.0-16-amd64'
      CC [M]  xeon-phi-kernel-module/dma/mic_dma_lib.o
      CC [M]  xeon-phi-kernel-module/dma/mic_dma_md.o
      CC [M]  xeon-phi-kernel-module/host/acptboot.o
      CC [M]  xeon-phi-kernel-module/host/ioctl.o
      CC [M]  xeon-phi-kernel-module/host/linpm.o
      CC [M]  xeon-phi-kernel-module/host/linpsmi.o
      CC [M]  xeon-phi-kernel-module/host/linscif_host.o
      CC [M]  xeon-phi-kernel-module/host/linsysfs.o
      CC [M]  xeon-phi-kernel-module/host/linux.o
      CC [M]  xeon-phi-kernel-module/host/linvcons.o
      CC [M]  xeon-phi-kernel-module/host/linvnet.o
      CC [M]  xeon-phi-kernel-module/host/micpsmi.o
      CC [M]  xeon-phi-kernel-module/host/micscif_pm.o
      CC [M]  xeon-phi-kernel-module/host/pm_ioctl.o
      CC [M]  xeon-phi-kernel-module/host/pm_pcstate.o
      CC [M]  xeon-phi-kernel-module/host/tools_support.o
      CC [M]  xeon-phi-kernel-module/host/uos_download.o
      CC [M]  xeon-phi-kernel-module/host/vhost/mic_vhost.o
      CC [M]  xeon-phi-kernel-module/host/vhost/mic_blk.o
      CC [M]  xeon-phi-kernel-module/host/vmcore.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_api.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_debug.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_fd.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_intr.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_nm.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_nodeqp.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_ports.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_rb.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_rma_dma.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_rma_list.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_rma.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_select.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_smpt.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_sysfs.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_va_gen.o
      CC [M]  xeon-phi-kernel-module/micscif/micscif_va_node.o
      CC [M]  xeon-phi-kernel-module/vnet/micveth_dma.o
      CC [M]  xeon-phi-kernel-module/vnet/micveth_param.o
      LD [M]  xeon-phi-kernel-module/mic.o
      Building modules, stage 2.
      MODPOST 1 modules
      CC      xeon-phi-kernel-module/mic.mod.o
      LD [M]  xeon-phi-kernel-module/mic.ko
    make[1]: Leaving directory '/usr/src/linux-headers-4.19.0-16-amd64'

At this point you can manually load/install the new kernel module (`mic.ko`)
which is found in the current directory, or you can `make install`. The latter
command also installs the SCIF header file, as well as putting some config files
under `/usr/local/etc/`. The information in those config files won't be picked
up by the system (we will install configs in the correct location in a moment),
but it is useful as a reference. Sample `make install` output is shown below.

    # make install
    make -C /lib/modules/4.19.0-16-amd64/build M=/home/ataylor/xeon-phi-kernel-module modules_install \
            INSTALL_MOD_PATH=
    make[1]: Entering directory '/usr/src/linux-headers-4.19.0-16-amd64'
      INSTALL /home/ataylor/xeon-phi-kernel-module/mic.ko
      DEPMOD  4.19.0-16-amd64
    Warning: modules_install: missing 'System.map' file. Skipping depmod.
    make[1]: Leaving directory '/usr/src/linux-headers-4.19.0-16-amd64'
    install -d /usr/local/etc/sysconfig/modules
    install mic.modules /usr/local/etc/sysconfig/modules
    install -d /usr/local/etc/modprobe.d
    install -m644 mic.conf /usr/local/etc/modprobe.d
    install -d /usr/local/etc/udev/rules.d
    install -m644 udev-mic.rules /usr/local/etc/udev/rules.d/50-udev-mic.rules
    install -d /lib/modules/4.19.0-16-amd64
    install -m644 Module.symvers /lib/modules/4.19.0-16-amd64/scif.symvers
    install -d /usr/src/linux-headers-4.19.0-16-amd64/include/modules
    install -m644 include/scif.h /usr/src/linux-headers-4.19.0-16-amd64/include/modules

Create the file `/etc/modprobe.d/mic.conf` with the following contents,
intended to accomplish two things. First, blacklist the in-tree MIC kernel
module that shipped with our kernel, including all associated modules, and
second, configure the Intel MIC kernel module which we just built and installed.
The options shown are drawn from the defaults in
`/usr/local/etc/modprobe.d/mic.conf`.

    # Blacklist the in-tree kernel modules associated with the Knight's Corner Xeon
    # Phi so that we can load the Intel kernel module.
    
    # These two modules depend on the various bus modules that follow.
    blacklist mic_host
    blacklist mic_x100_dma
    
    blacklist cosm_bus
    blacklist vop_bus
    blacklist scif_bus
    blacklist mic_bus
    
    # ^^^------ Blacklisting the in-tree MIC kernel module.
    # ==============================================================================
    # vvv------ Configuring the Intel MIC kernel module.
    
    # The following options apply to the Intel Many Integrated Core (MIC) driver.
    # Unless otherwise noted, the value "1" enables the feature and "0" disables
    # it.
    #
    # Option:      p2p
    # Description: Enables use of SCIF interface peer to peer communication.
    #
    # Option:      p2p_proxy
    # Description: Enables use of SCIF P2P Proxy DMA which converts DMA
    #              reads into DMA writes for performance on certain Intel
    #              platforms.
    #
    # Option:      reg_cache
    # Description: Enables SCIF Registration Caching.
    #
    # Option:      huge_page
    # Description: Enables SCIF Huge Page Support.
    #
    # Option:      watchdog
    # Description: Enables SCIF watchdog for Lost Node detection.
    #
    # Option:      watchdog_auto_reboot
    # Description: Configures behavior of MIC host driver upon detection of a lost
    #              node. This option is a nop if watchdog=0. Setting value "1"
    #              allows host driver to reboot node back to "online" state,
    #              whereas value "0" only allows the host driver to reset the node
    #              back to "ready" state, leaving the user responsible for rebooting
    #              the node (or not).
    #
    # Option:      crash_dump
    # Description: Enables uOS Kernel Crash Dump Captures.
    #
    # Option:      ulimit
    # Description: Enables ulimit checks on max locked memory for scif_register.
    #
    options mic reg_cache=1 huge_page=1 watchdog=1 watchdog_auto_reboot=1 crash_dump=1 p2p=1 p2p_proxy=1 ulimit=0
    options mic_host reg_cache=1 huge_page=1 watchdog=1 watchdog_auto_reboot=1 crash_dump=1 p2p=1 p2p_proxy=1 ulimit=0

Finally, add the line `mic` to the file `/etc/modules-load.d/modules.conf`,
instructing the system to load this kernel module on boot, then run `depmod` to
ensure the system is aware of the new kernel module, followed by a reboot to
verify everything works.

After the system comes back up, verify that the module loaded with your desired
options using the `systool` command, sample output below.

    # systool -v -m mic
    Module = "mic"
    
      Attributes:
        coresize            = "741376"
        initsize            = "0"
        initstate           = "live"
        refcnt              = "0"
        taint               = "OE"
        uevent              = <store method only>
    
      Parameters:
        crash_dump          = "Y"
        huge_page           = "Y"
        msi                 = "Y"
        p2p_proxy           = "Y"
        p2p                 = "Y"
        pm_qos_cpu_dma_lat  = "-1"
        psmi                = "N"
        ramoops_count       = "4"
        reg_cache           = "Y"
        ulimit              = "N"
        vnet                = "dma"
        vnet_addr           = "0"
        vnet_num_buffers    = "62"
        watchdog_auto_reboot= "Y"
        watchdog            = "Y"
    
      Sections:
        <snip>


# Notes on modern kernel APIs #

Support for the 4.19-era kernels was dropped by collapsing the
`LINUX_VERSION_CODE` conditionals into their modern branches, so this tree now
expects a current kernel. The collapse covered every version conditional that
the host build sees: `include/mic_common.h`, the `include/mic/` headers it
pulls in, and the `host/`, `micscif/` and `dma/` sources. What went with it was
the `<= 2.6.34` PM QoS requirement registration, the `MODE_T` and `devnode`
guards, the pre-3.18 `__f_setown()` branch, the `sysfs_get_dirent()` sibling
argument that only the 3.14 to 3.17 kernels needed, the `simple_strtoul()`,
`wait->key`, `create_singlethread_workqueue()` and `struct sysfs_dirent`
spellings, and the RHEL conditionals in `host/vhost/mic_vhost.c` and
`host/linsysfs.c`. One conditional stays on purpose,
`include/mic/mic_virtio.h:52`: its `uint32_t unused` field is padding that
matched a pre-3.6 kernel's `struct virtio_blk_config`, and a card-side build
against the MPSS card kernel may still depend on that layout. The card-side
directories, `vnet/micveth.c` and `vnet/micveth_param.c` are not built by this
Kbuild, so edits there are not compile-verified.

The API moves that required work, with the header in the target kernel that
defines the new interface:

* Page order constants: `MAX_ORDER` is `MAX_PAGE_ORDER`/`NR_PAGE_ORDERS`
  (`include/linux/mmzone.h`).
* `mm_struct::mmap_sem` is `mmap_lock` and `pinned_vm` is an `atomic64_t`
  changed with `atomic64_*()` (`include/linux/mm_types.h`,
  `include/linux/mmap_lock.h`). There is no `mmap_write_trylock()`, so
  `include/mic/micscif_rma.h` still operates on the semaphore with
  `down_write_trylock()`.
* `get_user_pages()` takes `(start, nr_pages, gup_flags, pages)`; the old
  `write`/`force` booleans are `FOLL_WRITE`/`FOLL_FORCE` and the `vma` out
  argument is gone (`include/linux/mm.h`).
* `vma->vm_flags` is read-only, so flags are set with `vm_flags_set()`
  (`include/linux/mm_types.h`, `include/linux/mm.h`).
* `set_fs()`, `get_ds()` and `mm_segment_t` are gone
  (`arch/x86/include/asm/uaccess.h`); reading a file into a kernel buffer is
  `kernel_read()` (`include/linux/fs.h`), used by `mic_load_file()`.
* mmu notifier callbacks receive a `const struct mmu_notifier_range *`, and the
  `change_pte`/`invalidate_page` callbacks no longer exist
  (`include/linux/mmu_notifier.h`).
* proc files need a `const struct proc_ops` with `.proc_open`/`.proc_read`/
  `.proc_write`/`.proc_lseek`/`.proc_release`, and `PDE_DATA()` is `pde_data()`
  (`include/linux/proc_fs.h`). The kernel's crash dump `struct vmcore` is
  `struct vmcore_range`, and `read_from_oldmem()` is declared by that header,
  so `host/vmcore.c` renamed its private copy to `mic_read_from_oldmem()`
  (`include/linux/crash_dump.h`).
* Legacy PCI DMA wrappers are gone: `pci_map_*()` and `pci_dma_mapping_error()`
  became the `dma_*()` helpers that take `&pdev->dev`
  (`include/linux/dma-mapping.h`), `PCI_DMA_BIDIRECTIONAL` is
  `DMA_BIDIRECTIONAL`, and `dma_mapping_error()` returns `0` or `-ENOMEM`
  instead of a true/false bool.
* `class_create()` takes only the name and `device_create()` takes
  `const struct class *` (`include/linux/device/class.h`,
  `include/linux/device.h`); `struct class`'s `devnode` callback now gets a
  `const struct device *`.
* Sysfs binary attribute `read`/`write` callbacks take `struct file *` first
  and a `const struct bin_attribute *` (`include/linux/sysfs.h`).
* `eventfd_signal()` has one argument (`include/linux/eventfd.h`), and
  `smp_read_barrier_depends()`/`read_barrier_depends()` are replaced by
  `smp_rmb()` or `READ_ONCE()` (`include/asm-generic/barrier.h`).
* Timers: `init_timer`/`setup_timer`/`del_timer`/`del_timer_sync`/`from_timer`
  became `timer_setup`/`timer_delete`/`timer_delete_sync`/`timer_container_of`,
  and timer callbacks take `struct timer_list *` (`include/linux/timer.h`).
* Timekeeping: `TIME_T_MAX`, `getnstimeofday()`, `do_gettimeofday()` and
  `getrawmonotonic()` are gone; kernel code uses `struct timespec64` with
  `ktime_get_ts64()`, `ktime_get_raw_ts64()` and `ktime_get_real_ts64()`
  (`include/linux/time64.h`, `include/linux/timekeeping.h`). Kernel-space
  `struct timespec` and `struct timeval` no longer exist
  (`include/uapi/linux/time.h`), so `host/acptboot.c`'s time-of-day reply to
  the uOS is a `struct timespec64` now; on x86-64 that has the same size and
  layout as the kernel-space `struct timespec` the 4.19 build sent, so the
  wire format is unchanged.
* `strncpy()` is no longer declared in `include/linux/string.h`; `strscpy()`
  is the replacement. `strscpy()` terminates but does not zero-fill the
  destination the way `strncpy()` did, so the places that depended on the
  zero padding now pad explicitly.
* `struct file` reference counts moved to `f_ref` (`include/linux/file_ref.h`)
  and are read with `file_count()` (`include/linux/fs.h`); there is no
  `put_file()`.
* `struct block_device` has no `bd_inode`; the driver uses `file_bdev()` and
  `bdev_nr_bytes()` (`include/linux/blk_types.h`, `include/linux/blkdev.h`).
* `net_device::dev_addr` is const, so addresses go through `dev_addr_set()`,
  `eth_hw_addr_set()` or `eth_hw_addr_random()` (`include/linux/netdevice.h`,
  `include/linux/etherdevice.h`), `random_ether_addr()` is `eth_random_addr()`,
  and `net_device::destructor` is `priv_destructor` plus `needs_free_netdev`.
* `check_mem_region()` is gone (`include/linux/ioport.h`), `ioremap_nocache()`
  is plain `ioremap()` (`arch/x86/include/asm/io.h` says the default
  `ioremap()` behaviour is non-cached), and the character device interface is
  in its own header (`include/linux/cdev.h`). `kernel_thread()` takes a thread
  name argument (`include/linux/sched/task.h`).

Things that are worth checking at runtime, because they cannot be checked by
compiling alone:

* `host/vhost/vhost.h` is a copy of the old in-tree `drivers/vhost/vhost.h`,
  which modern kernels no longer export; the prototypes for
  `vhost_get_vq_desc()` and friends in it were written against kernel-doc for
  6.13+, because this kernel's `drivers/vhost/` directory is trimmed to
  `Kconfig` and `Makefile`. `modinfo mic.ko` reports no module dependencies,
  so the block/virtio path in `host/vhost/mic_blk.c` is the part to test.
* `host/vmcore.c` now sets `.proc_lseek = default_llseek`; whether a missing
  `.proc_lseek` would be rejected or would make `lseek(2)` on
  `/proc/mic_vmcore/micN` fail with `-ESPIPE` could not be checked in this
  kernel source tree.
* `dev_addr_set()` and friends are expected to be called with the RTNL or the
  netdev address lock held; `vnet/micveth_dma.c` calls them from device setup
  and `ndo_set_mac_address`, which is the pattern modern drivers use, but a
  lockdep-enabled kernel may complain.
* `host/uos_download.c` and `host/tools_support.c` copy the card SKU string
  with `strscpy()`; if any reader of `sysfs_info.sku_name` expects the trailing
  bytes to be zero rather than whatever was there before, it needs an explicit
  padding call.
* `pmd_set_huge()` and `pud_set_huge()` are not exported to modules in this
  kernel (`Module.symvers` has no entry for them); the driver does not call
  them, and the huge page code path (`huge_page=1`, `mic_huge_page_enable`)
  only chooses allocation sizes, so this is a note for future work rather than
  a current problem.

