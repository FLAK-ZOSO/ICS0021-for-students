# Linux Administration - Week 14 - Practice session

## Boot process

> [!NOTE]
> Part of the practice walkthroughs are in the [lecture material](./Lecture.md)

### Editing boot entries in GRUB

- https://www.freedesktop.org/software/systemd/man/latest/kernel-command-line.html

Use `grubby` to change the kernel arguments; [do not edit the generated GRUB configuration directly](https://unix.stackexchange.com/a/796843/508535).

#### An example of enabling and disabling

To disable SELinux at boot for experimentation, run:

```bash
sudo grubby --update-kernel ALL --args=selinux=0
sudo reboot
```
*This writes to the linux line in the GRUB entry that we have seen by pressing '`e`' in GRUB*

```bash
sudo grubby --update-kernel ALL --remove-args=selinux=0
```
*Removing the argument. You already know that this won't apply until boot.*

### Demonstration: emergency boot and troubleshooting

Walkthrough that, afraid of nothing as we should be, will be lead on my personal laptop.

1. At the GRUB menu, press `e` ("edit") on a boot entry. Append
   `systemd.unit=emergency.target` to the line beginning with `linux` (or
   `linuxefi`), then boot the edited entry with `Ctrl+x` or `F10`. This edit
   applies to this boot only.
2. At the emergency prompt, log in as root. Inspect the root mount:

   ```bash
   findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /
   ```

3. If its options include `ro`, remount it read-write and check again:

   ```bash
   mount -o remount,rw /
   findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /
   ```

4. Inspect the boot problem and repair the relevant configuration on disk.

> [!CAUTION]
> It is your real root filesystem that you are touching there: if you delete something data loss is permanent.

### Demonstration: break into the initramfs with `rd.break`

Unlike systemd emergency mode, this stops in dracut *before* it hands control to
the installed system.

1. At GRUB, press `e`, append `rd.break` to the `linux` line, and boot with
   `Ctrl+x` or `F10`. This edit lasts for one boot.
2. At the `switch_root` prompt, inspect the installed root filesystem, normally
   mounted read-only at `/sysroot`:

   ```bash
   mount | grep ' /sysroot '
   ls /sysroot
   ```

3. To repair files on it, remount it read-write and enter it:

   ```bash
   mount -o remount,rw /sysroot
   chroot /sysroot
   ```

   You are now using the installed system as `/`.
4. Run `exit` to leave the chroot, then `exit` again to leave the dracut shell
   and continue booting.

> [!TIP]
> If SELinux is enabled, schedule a relabel after changing files in this early environment:
>
>  ```bash
>  touch /.autorelabel
>  ```
> A full relabel can take time and trigger another reboot, but this breakpoint may not have the full, correct SELinux policy loaded.

See the [Red Hat recovery procedure](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups_configuring-basic-system-settings).

### Boot recovery in groups

Each group receives a VM with a different boot/access problem and console+root access.

Diagnose, repair and reboot. Briefly explain to the class the issue and how you fixed it.

After the group exercises, we will recover a fourth, more challenging VM together.

#### If you are joining remotely or deferred - Red Hat Academy labs

On RedHat Academy there are some boot troubleshooting labs; I recommend those that cover...

1. Reset root password
2. `debug-shell.service` and `emergency.target`
3. Fix broken `/etc/fstab` (or `/etc/crypttab` or `/etc/lvm/lvm.conf`, I don't recall)

...mainly because they are so likely to help you in real life.

### Practice exercise

No graded labs, 10 labs already gone. <!-- There will be bonus points for those who come in person and fix a VM -->

## Hometask on the VM

Follow [Homework.md](./Homework.md), which is the authoritative homework specification.
