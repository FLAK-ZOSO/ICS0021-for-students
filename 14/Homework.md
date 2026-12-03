# Week 14 homework

> [!WARNING]
> This homework has to be finished by the evening of Sunday, December 13, because I need to delete your VMs to give you a fresh start at the exam.

> [!NOTE]
> It probably goes without saying but I am writing it here for simplicity just in case: bring your ID at the exam, be punctual or even early if you can, switch off and put away any personal devices upon entering.

## Disabling IPv6 at boot

> [!TIP]
> This is just an exercise, please don't oppose the transition to IPv6 in real life.

Disable IPv6 at boot using a kernel argument *and reboot* for it to apply.

> [!NOTE]
> A malformed boot configuration cannot be repaired over SSH after reboot, so just for this week we have a special offer: if you lock yourself out, write to me on Teams and I will give you temporary console access to fix it yourself without detracting points.

Verify that `ipv6.disable=1` appears in `/proc/cmdline`, that `/sys/module/ipv6/parameters/disable` contains `1`, and that `ip -6 addr` shows no IPv6 addresses.

## Unpack initramfs

Unpack the initramfs for the running kernel into `~/ics0021/14/initramfs-unpacked/` as a filesystem tree (you will have `~/ics0021/14/initramfs-unpacked/usr` and so on), and explore its contents.

> [!TIP]
> The image may contain multiple archives; look for a tool designed to unpack initramfs images.

Automated feedback is written to `/home/UNI_ID/ics0021/14/feedback.txt`.
