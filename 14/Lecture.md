# Linux Administration - Week 14

## Boot process

We will mainly look at the UEFI boot process.

1. The machine is powered on
2. The processor fetches instructions from nonvolatile storage (that program is the firmware)
3. The firmware performs a POST (Power-On Self Test)
4. The firmware enumerates the bootable options (may be an EFI executable on a partition, as well as network boot or removable media) and boots from that of highest configured priority
5. The firmware reads the ESP (EFI System Partition, by default mounted at `/boot/efi` in Linux)
6. In the ESP is an EFI executable (such as `/boot/efi/EFI/redhat/shimx64.efi`\[5\]) that the firmware loads and passes the control to\[1\]
7. `shim` hands control to `/boot/efi/EFI/redhat/grubx64.efi`, the second stage bootloader
8. That second EFI program in our case is GRUB2 (GRand Unified Bootloader 2), that reads `/boot/efi/EFI/redhat/grub.cfg`
9. That first configuration tells GRUB where the real configuration is (`/boot/grub2/grub.cfg` most often\[2\])
10. GRUB selects a boot entry and loads its kernel (from `vmlinuz`) and `initramfs` (or `initrd`, see [here](https://stackoverflow.com/a/10603984/15888601)) into memory, then passes control to the kernel
11. The kernel initializes itself, unpacks the `initramfs` into a temporary root `/` filesystem and executes [`/init` from it](https://systemd.io/INITRD_INTERFACE/)
12. This early userspace starts executing systemd units and starts initrd.target [`[source]`](https://www.freedesktop.org/software/systemd/man/latest/bootup.html)
13. The real (from permanent storage) root is mounted at `/sysroot` and it then replaces the temporary one with a `switch_root` call\[3\]
14. The temporary initrd system now calls `execve("/sbin/init")`\[4\] on the real root, thus being replaced by the real init
15. Systemd starts `default.target`

At this point units such as `getty.target` are active and logging in is possible for users.

\[1\]
> _"Passing the control to a software" only means that the CPU is performing the fetch-execute cycle on the instructions given by said executable_

> _Pretty much any program that you can compile to Assembly and that doesn't need kernel syscalls can very well be executed at this stage. One guy translated [his videogames to run this way](https://github.com/linusbrogan/uefi-games/), and [this one](https://www.youtube.com/watch?v=ZFHnbozz7b4) is gold, for example._

\[2\]
During the practice session, we will look into such configuration and see how it reflects within the bootloader.

\[3\]
It is interesting, albeit out of scope, to look to the differences between `switch_root`, `pivot_root` and `chroot`. We will use the latter for our own administrative work as it does not destroy the former root.

\[4\]
`/sbin/init` is a symlink to `/usr/lib/systemd/systemd` in modern Linux distributions. It is the first process that the kernel executes and it is responsible for starting all other processes. There is [a whole history](https://wiki.debian.org/Init) behind the different init systems that have been used in Linux over the years.

\[5\]
The support for Secure Boot is achieved through the `shim` first stage boot loader that is cross signed by Microsoft for older hardware support. [`[source]`](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/considerations_in_adopting_rhel_9/index#ref_notable-changes-to-boot-loader_assembly_kernel)

> [!WARNING]
> Your VMs boot in "legacy mode (BIOS)" because their firmware is SeaBIOS by default and I cannot control it myself.

```mermaid
flowchart TD
    A["1. Machine powers on"]
    B["2. CPU starts executing firmware from flash"]
    C["3. Firmware performs POST"]
    D["4. UEFI selects a boot entry"]
    E["5. UEFI finds the EFI System Partition"]
    F["6. UEFI loads shim.efi"]
    G["7. shim loads grubx64.efi"]
    H["8. GRUB reads its configuration"]
    I["9. GRUB loads the selected kernel and initramfs"]
    J["10. Kernel initializes and unpacks the initramfs"]
    K["11. Kernel executes /init from the temporary root"]
    L["12. Early userspace starts systemd units"]
    M["13. The system root is mounted at /sysroot"]
    N["14. Early userspace switches root and starts the real init"]
    O["15. systemd starts default.target and its dependencies"]

    A --> B --> C --> D --> E --> F --> G --> H
    H --> I --> J --> K --> L --> M --> N --> O
```
*This diagram represents a typical RHEL UEFI boot with Secure Boot enabled, as described in the listing above; other configurations may not use shim.*

<!-- ### Questions

- Why do you think the initramfs is needed?
- If I tell you "Secure Boot is enabled", what do you think it means?

> *A RHEL machine boots successfully into GRUB, but afterward reports that it cannot find its root filesystem. How far have we gotten in the boot sequence? What to investigate?* -->

### On the trust chain

- https://eci.intel.com/docs/3.3/development/configure/secure_boot.html

### Systemd targets

```bash
systemctl status default.target
```

```bash
systemctl get-default
systemctl set-default graphical.target
```

```bash
systemctl list-dependencies default.target
```

### Building initramfs

You may need to rebuild the initramfs when adding drivers (more generally: modules) needed before the real root is mounted.

```bash
update-initramfs -u
```
_Still worth giving a look at `man update-initramfs`_

```bash
dracut --force
```
_Just a Red Hat native alternative, better because modular_

> [!NOTE]
> When the kernel is upgraded, most often the package manager takes care of rebuilding the initramfs itself.

```bash
ls -lh /boot/initramfs-*
lsinitrd
```

> [!NOTE]
> From this point onwards, we will postpone to the practice what we don't have the time to cover.

### Post factum boot analysis

In order to troubleshoot a suspiciously slow boot process, here are some useful tools.

```bash
systemd-analyze time
systemd-analyze critical-chain
```
*More at [`systemd-analyze(1)`](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html), but they time the stages and some relevant units*

```bash
journalctl -b
```
*Logs since the last boot*

### Inspecting boot entries

```bash
grubby --info=ALL
ls /boot/loader/entries/
```

The GRUB configuration variables live in `/etc/default/grub`.

### Inspecting running kernel's boot parameter

```bash
cat /proc/cmdline
```

You generally care about *unusual* boot options and not about those defaults, but by now you should understand what `root=` is, and you should ask me what `console=` is.

### Inspecting EFI boot entries

> [!NOTE]
> It won't work on your VM for the SeaBIOS factor given above.

```bash
efibootmgr -v
```

```bash
ls /sys/firmware/efi
```
*If this file does not exist, then boot happened in legacy mode*

### Interesting related resources
- https://unix.stackexchange.com/questions/798386/explanation-of-all-linuxs-boot-efi-efi-files
- https://askubuntu.com/a/342382/1559059

## Installing RHEL

- boot ISO vs minimal ISO vs DVD ISO
- Anaconda's Kickstart files for automation, and what you can define
    - packages, modules
    - users
    - boot source
    - custom scripts
    - partitions and filesystems
    - network devices
    - firewall
    - logging server
    - location, locale

---

## [Practice session](./Practice.md)
