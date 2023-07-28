Welcome to the debian-livecd wiki!

Braindump

Create customize livecd  based on Debian 12 or latest SystemRescueCD-Arch Linux. (livecd is an example as essentially the same iso can be used for USB boot)

Bootup from USB/CD/mounted_iso.
During the start dhcp and tftp servers starting in order for the other machines to get ip address and pxe boot.
The control node is acting in this scenario as a central management point.
Bootup GPU servers from PXE.
Once all servers are running (PXE booted), use control node to manage GPU servers by ansible.

In ansible should be custom inventory with all servers, where couple roles inside main playbook will be preconfigured, to run tests and collect report after testing.

for example:
- icmp test
- iperf test (throughput test) from GPU node to management node
- GPU test
- whatever test we decide
- collect logs/reports to central node

Transfer reports to usb





https://www.willhaley.com/blog/custom-debian-live-environment/


HOWTO:
apt install \
    debootstrap \
    squashfs-tools \
    xorriso \
    isolinux \
    syslinux-efi \
    grub-pc-bin \
    grub-efi-amd64-bin \
    grub-efi-ia32-bin \
    mtools \
    dosfstools


debootstrap --arch=amd64 --variant=minbase bullseye /nexus/chroot http://ftp.us.debian.org/debian/


echo "debian-live" > /etc/hostname

apt update
apt install --no-install-recommends linux-image-amd64 live-boot systemd-sysv
apt clean

apt install --no-install-recommends network-manager net-tools wireless-tools wpagui \
    curl openssh-client blackbox xserver-xorg-core xserver-xorg xinit xterm nano vim-nox mc nmap fping tftpd isc-dhcp-server ansible procps iproute2 rsyslog -y
apt clean



mkdir -p /nexus/LIVE_BOOT/{staging/{EFI/BOOT,boot/grub/x86_64-efi,isolinux,live},tmp}


mksquashfs /nexus/chroot /nexus/LIVE_BOOT/staging/live/filesystem.squashfs -e boot


cp /nexus/chroot/boot/vmlinuz-* /nexus/LIVE_BOOT/staging/live/vmlinuz
cp /nexus/chroot/boot/initrd.img-* /nexus/LIVE_BOOT/staging/live/initrd

cat <<'EOF' >/nexus/LIVE_BOOT/staging/isolinux/isolinux.cfg
UI vesamenu.c32

MENU TITLE Boot Menu thales hw test
DEFAULT linux
TIMEOUT 600
MENU RESOLUTION 640 480
MENU COLOR border       30;44   #40ffffff #a0000000 std
MENU COLOR title        1;36;44 #9033ccff #a0000000 std
MENU COLOR sel          7;37;40 #e0ffffff #20ffffff all
MENU COLOR unsel        37;44   #50ffffff #a0000000 std
MENU COLOR help         37;40   #c0ffffff #a0000000 std
MENU COLOR timeout_msg  37;40   #80ffffff #00000000 std
MENU COLOR timeout      1;37;40 #c0ffffff #00000000 std
MENU COLOR msg07        37;40   #90ffffff #a0000000 std
MENU COLOR tabmsg       31;40   #30ffffff #00000000 std

LABEL linux
  MENU LABEL Debian Live [BIOS/ISOLINUX]
  MENU DEFAULT
  KERNEL /live/vmlinuz
  APPEND initrd=/live/initrd boot=live

LABEL linux
  MENU LABEL Debian Live [BIOS/ISOLINUX] (nomodeset)
  MENU DEFAULT
  KERNEL /live/vmlinuz
  APPEND initrd=/live/initrd boot=live nomodeset
EOF



cat <<'EOF' > /nexus/LIVE_BOOT/staging/boot/grub/grub.cfg
insmod part_gpt
insmod part_msdos
insmod fat
insmod iso9660

insmod all_video
insmod font

set default="0"
set timeout=30

# If X has issues finding screens, experiment with/without nomodeset.

menuentry "Debian Live [EFI/GRUB]" {
    search --no-floppy --set=root --label DEBLIVE
    linux ($root)/live/vmlinuz boot=live
    initrd ($root)/live/initrd
}

menuentry "Debian Live [EFI/GRUB] (nomodeset)" {
    search --no-floppy --set=root --label DEBLIVE
    linux ($root)/live/vmlinuz boot=live nomodeset
    initrd ($root)/live/initrd
}
EOF


cp /nexus/LIVE_BOOT/staging/boot/grub/grub.cfg /nexus/LIVE_BOOT/staging/EFI/BOOT/



cat <<'EOF' >/nexus/LIVE_BOOT/tmp/grub-embed.cfg
if ! [ -d "$cmdpath" ]; then
    # On some firmware, GRUB has a wrong cmdpath when booted from an optical disc.
    # https://gitlab.archlinux.org/archlinux/archiso/-/issues/183
    if regexp --set=1:isodevice '^(\([^)]+\))\/?[Ee][Ff][Ii]\/[Bb][Oo][Oo][Tt]\/?$' "$cmdpath"; then
        cmdpath="${isodevice}/EFI/BOOT"
    fi
fi
configfile "${cmdpath}/grub.cfg"
EOF



cp /usr/lib/ISOLINUX/isolinux.bin "/nexus/LIVE_BOOT/staging/isolinux/"
cp /usr/lib/syslinux/modules/bios/* "/nexus/LIVE_BOOT/staging/isolinux/"

cp -r /usr/lib/grub/x86_64-efi/* "/nexus/LIVE_BOOT/staging/boot/grub/x86_64-efi/"


grub-mkstandalone -O i386-efi \
    --modules="part_gpt part_msdos fat iso9660" \
    --locales="" \
    --themes="" \
    --fonts="" \
    --output="/nexus/LIVE_BOOT/staging/EFI/BOOT/BOOTIA32.EFI" \
    "boot/grub/grub.cfg=/nexus/LIVE_BOOT/tmp/grub-embed.cfg"


grub-mkstandalone -O x86_64-efi \
    --modules="part_gpt part_msdos fat iso9660" \
    --locales="" \
    --themes="" \
    --fonts="" \
    --output="/nexus/LIVE_BOOT/staging/EFI/BOOT/BOOTx64.EFI" \
    "boot/grub/grub.cfg=/nexus/LIVE_BOOT/tmp/grub-embed.cfg"



(cd /nexus/LIVE_BOOT/staging && \
    dd if=/dev/zero of=efiboot.img bs=1M count=20 && \
    mkfs.vfat efiboot.img && \
    mmd -i efiboot.img ::/EFI ::/EFI/BOOT && \
    mcopy -vi efiboot.img \
        /nexus/LIVE_BOOT/staging/EFI/BOOT/BOOTIA32.EFI \
        /nexus/LIVE_BOOT/staging/EFI/BOOT/BOOTx64.EFI \
        /nexus/LIVE_BOOT/staging/boot/grub/grub.cfg \
        ::/EFI/BOOT/
)


xorriso \
    -as mkisofs \
    -iso-level 3 \
    -o "/nexus/LIVE_BOOT/thales-hw-test-0_1.iso" \
    -full-iso9660-filenames \
    -volid "DEBLIVE" \
    --mbr-force-bootable -partition_offset 16 \
    -joliet -joliet-long -rational-rock \
    -isohybrid-mbr /usr/lib/ISOLINUX/isohdpfx.bin \
    -eltorito-boot \
        isolinux/isolinux.bin \
        -no-emul-boot \
        -boot-load-size 4 \
        -boot-info-table \
        --eltorito-catalog isolinux/isolinux.cat \
    -eltorito-alt-boot \
        -e --interval:appended_partition_2:all:: \
        -no-emul-boot \
        -isohybrid-gpt-basdat \
    -append_partition 2 C12A7328-F81F-11D2-BA4B-00A0C93EC93B /nexus/LIVE_BOOT/staging/efiboot.img \
    "/nexus/LIVE_BOOT/staging"
