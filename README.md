# Fortnite on Artix Linux (OpenRC + Limine)

Keep **Limine** as your normal bootloader and add a **Fortnite Mode** button that reboots once into CachyOS's signed EAC kernel.

> [!WARNING]
> - This is an **unofficial community guide**. Artix is not on Epic's list of tested distros, and an update can break it at any time.
> - It was written from one working setup (MSI board, XFS root, ESP at `/boot/efi`, KDE Plasma). Some commands were made generic afterwards and have not all been re-tested.
> - Changing Secure Boot keys can leave a PC unbootable, and can trigger BitLocker or LUKS TPM recovery prompts. **Have your recovery keys and a live USB ready.**

## How it works

```
Normal boot:    UEFI -> Limine -> your normal kernel
Fortnite Mode:  UEFI -> CachyOS-signed systemd-boot -> linux-cachyos-eac   (one boot only)
```

Limine also lists the EAC kernel in its menu. **Don't use that entry for Fortnite.** It boots, but it does not pass EAC's boot checks.

## Requirements

- Artix with **OpenRC**, installed in UEFI mode
- **Limine** with `limine-mkinitcpio-hook` / `limine-entry-tool` (provides `limine-update`)
- **TPM 2.0** and **IOMMU** (VT-d / AMD-Vi) enabled in the BIOS
- An **x86-64-v3** CPU (roughly Intel Haswell or AMD Zen and newer)

Run everything in **bash**

```bash
/lib/ld-linux-x86-64.so.2 --help | grep 'x86-64-v3'    # should say "supported"
ls /sys/class/tpm/                                     # should show tpm0
cat /sys/class/tpm/tpm0/tpm_version_major              # should show 2
```

---

## 1. Install tools and set up a workspace

```bash
sudo pacman -S --needed curl gnupg libarchive efibootmgr sbctl sbsigntools python iproute2

mkdir -p ~/eac-artix-setup && cd ~/eac-artix-setup
mkdir -p -m 700 gnupg

cat > env.sh <<'EOF'
stage="$HOME/eac-artix-setup"
ESP=/boot/efi    # change this if your EFI partition is mounted elsewhere
mirror=https://cdn.cachyos.org/repo
cachy_fpr=882DCFE48E2051D48E2562ABF3B607488DB35A47
arch_fpr=02FD1C7A934E614545849F19A6234074498E9CEE

latest() {  # latest <repo-dir> <regex>
    curl -fsSL "$mirror/$1/" | grep -oE "$2" | sort -Vu | tail -1
}

verify_package() {  # verify_package <file> <fingerprint>
    gpg --homedir "$stage/gnupg" --batch --status-fd 1 --verify "$1.sig" "$1" |
        awk -v f="$2" '$2 == "VALIDSIG" && $NF == f {ok=1} END {exit !ok}'
}
EOF

source ./env.sh
findmnt "$ESP"    # must show a vfat partition
```

If you open a new terminal or reboot, run this again first:

```bash
cd ~/eac-artix-setup && source ./env.sh
```

## 2. Download and verify the CachyOS packages

```bash
kernel=$(latest x86_64_v3/cachyos-v3 'linux-cachyos-eac-[0-9][0-9.]*-[0-9]+-x86_64\.pkg\.tar\.zst')
loader=$(latest x86_64/cachyos 'systemd-boot-cachyos-signed-[0-9][0-9._]*-[0-9]+-x86_64\.pkg\.tar\.zst')
ca=$(latest x86_64/cachyos 'cachyos-eac-signing-key-[0-9]+-[0-9]+-any\.pkg\.tar\.zst')
printf '%s\n' "$kernel" "$loader" "$ca"    # you must see three filenames

curl -fSLO "$mirror/x86_64_v3/cachyos-v3/$kernel"
curl -fSLO "$mirror/x86_64_v3/cachyos-v3/$kernel.sig"
for f in "$loader" "$ca"; do
    curl -fSLO "$mirror/x86_64/cachyos/$f"
    curl -fSLO "$mirror/x86_64/cachyos/$f.sig"
done

curl -fsSL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x$cachy_fpr" -o cachyos.asc
gpg --homedir "$stage/gnupg" --import cachyos.asc

verify_package "$kernel" "$cachy_fpr" &&
verify_package "$loader" "$cachy_fpr" &&
verify_package "$ca" "$cachy_fpr" &&
echo "ALL SIGNATURES OK"
```

**Stop if you don't see `ALL SIGNATURES OK`.** A GPG "key is not certified" warning is normal.

---

## 3. Secure Boot signing keys

### In my case, i have copied the signing keys from cachyos, which worked perfectly (which is option A) 

Check where you are:

```bash
sudo sbctl status
sudo sbctl list-enrolled-keys
```

Then follow **one** option:

| Your situation | Option |
|---|---|
| Secure Boot already works on Artix with your keys | Skip to step 4 |
| You have a CachyOS install whose keys are already in your firmware | **A** |
| You have never set up your own keys | **B** |

<!-- OPTIONAL START: Option A. Safe to delete if you don't reuse CachyOS keys. -->
<details>
<summary><b>Option A (optional): reuse the keys from your CachyOS partition</b></summary>

This is how the original setup was done. The CachyOS keys are already trusted by the firmware, so Artix only needs a copy of them.

Find your CachyOS root partition:

```bash
lsblk -f
```

Mount it read-only (**change `/dev/nvme0n1pX`**):

```bash
CACHY=/dev/nvme0n1pX
sudo mkdir -p /mnt/cachyos

# Btrfs (CachyOS default):
sudo mount -o ro,subvol=@ "$CACHY" /mnt/cachyos
# ext4 / XFS: use this line instead
# sudo mount -o ro "$CACHY" /mnt/cachyos

sudo ls /mnt/cachyos/var/lib/sbctl/keys    # should list PK, KEK, db
```

If that folder is listed, copy the keys (any existing Artix keys are backed up first):

```bash
sudo test -e /var/lib/sbctl && sudo mv /var/lib/sbctl "/var/lib/sbctl.backup-$(date +%F-%H%M)"
sudo mkdir -p /var/lib/sbctl
sudo cp -a /mnt/cachyos/var/lib/sbctl/keys /mnt/cachyos/var/lib/sbctl/GUID /var/lib/sbctl/
sudo umount /mnt/cachyos
```

Sign your Artix boot files with them:

```bash
source ~/eac-artix-setup/env.sh
sudo sbctl sign -s "$ESP/EFI/limine/limine_x64.efi"
sudo sbctl sign -s "$ESP/EFI/BOOT/BOOTX64.EFI"    # only if this fallback is Limine
sudo sbctl sign "/usr/lib/modules/$(uname -r)/vmlinuz"
sudo limine-update
sudo sbctl list-files
```

> Your private keys can sign anything your PC will boot. **Never upload `/var/lib/sbctl` to GitHub or share it.**

</details>
<!-- OPTIONAL END: Option A -->

<!-- OPTIONAL START: Option B. Safe to delete if you already have keys. -->
<details>
<summary><b>Option B (optional): create new keys</b></summary>

1. In the BIOS, put Secure Boot into **Setup Mode** and leave Secure Boot **disabled** for now.
2. Boot Artix, then install the CachyOS certificate and enroll everything:

```bash
cd ~/eac-artix-setup && source ./env.sh
ca=$(ls cachyos-eac-signing-key-*.pkg.tar.zst | sort -V | tail -1)
sudo pacman-key --recv-keys "$cachy_fpr" --keyserver keyserver.ubuntu.com
sudo pacman-key --lsign-key "$cachy_fpr"
sudo pacman -U "./$ca"

sudo sbctl create-keys
sudo sbctl enroll-keys --microsoft --firmware-builtin --custom
```

On **ASUS and Gigabyte** boards, leave out `--firmware-builtin`, as CachyOS warns it can cause a Secure Boot Violation.

3. Sign your boot files:

```bash
sudo sbctl sign -s "$ESP/EFI/limine/limine_x64.efi"
sudo sbctl sign -s "$ESP/EFI/BOOT/BOOTX64.EFI"    # only if this fallback is Limine
sudo sbctl sign "/usr/lib/modules/$(uname -r)/vmlinuz"
sudo limine-update
```

4. Continue with step 4. Enable Secure Boot in the BIOS before step 6.

</details>
<!-- OPTIONAL END: Option B -->

## 4. Trust the CachyOS EAC certificate, then install the kernel

Install the certificate package **before** the kernel. It also stops `sbctl` from adding your own signature to the EAC kernel.

```bash
cd ~/eac-artix-setup && source ./env.sh
ca=$(ls cachyos-eac-signing-key-*.pkg.tar.zst | sort -V | tail -1)
kernel=$(ls linux-cachyos-eac-[0-9]*.pkg.tar.zst | sort -V | tail -1)

sudo pacman-key --recv-keys "$cachy_fpr" --keyserver keyserver.ubuntu.com
sudo pacman-key --lsign-key "$cachy_fpr"

sudo pacman -U "./$ca"
```

Add the certificate to the firmware, **only if it isn't there yet**:

```bash
if sudo sbctl list-enrolled-keys | grep -q 'CachyOS EAC CA'; then
    echo "Already enrolled, nothing to do"
else
    sudo sbctl enroll-keys --append --partial db --custom --ignore-immutable
fi
sudo sbctl list-enrolled-keys    # db must list: CachyOS EAC CA
```

Install the kernel:

```bash
sudo pacman -U "./$kernel"
sudo limine-update
```

Do **not** install `linux-cachyos-eac-headers`.

<details>
<summary><b>NVIDIA users only (optional)</b></summary>

The EAC kernel can't load DKMS modules. You need CachyOS's matching `linux-cachyos-eac-nvidia-open` (GTX 16 / RTX 20 and newer) or `linux-cachyos-eac-nvidia-580xx` (Maxwell, Pascal, Volta) package, with the **same version as the kernel**. Download it from the same folder as the kernel, verify it the same way and install it with `pacman -U`. Your NVIDIA userspace driver version must match it too.

This part was **not tested** in the original setup.

</details>

Check the signature:

```bash
sbverify --list "$ESP/$(cat /etc/machine-id)/linux-cachyos-eac/vmlinuz-linux-cachyos-eac"
```

You want **one** signature, from `CachyOS EAC CA`. If you also see `Database Key`, check `sudo sbctl list-files`, then repeat the `pacman -U "./$kernel"` and `limine-update` commands.

## 5. Add the signed systemd-boot (Limine stays default)

> [!CAUTION]
> **Do not run `bootctl install`** and do not `sbctl sign` this file. It must keep only the CachyOS signature.

Install it into its own folder:

```bash
cd ~/eac-artix-setup && source ./env.sh
loader=$(ls systemd-boot-cachyos-signed-*.pkg.tar.zst | sort -V | tail -1)

bsdtar -xOf "$loader" usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed > systemd-bootx64.efi
sbverify --list systemd-bootx64.efi    # issuer: CachyOS EAC CA
sudo install -Dm644 systemd-bootx64.efi "$ESP/EFI/cachyos-eac/systemd-bootx64.efi"
```

Create the boot entry. Run this **from your normal kernel**, because it copies your current kernel options:

```bash
EAC_REQ="lockdown=integrity lsm=landlock,lockdown,yama,integrity,bpf iommu.passthrough=0 intel_iommu=on module.sig_enforce=1 sysctl.kernel.kexec_load_disabled=1"
BASE=$(tr ' ' '\n' < /proc/cmdline |
  grep -vE '^(BOOT_IMAGE|initrd|lockdown|lsm|iommu\.passthrough|intel_iommu|module\.sig_enforce|sysctl\.kernel\.kexec_load_disabled)=' |
  tr '\n' ' ')
K="/$(cat /etc/machine-id)/linux-cachyos-eac"
echo "$BASE$EAC_REQ"    # must contain your root= option
```

If the output looks right:

```bash
sudo mkdir -p "$ESP/loader/entries"
printf 'title   Fortnite (CachyOS EAC)\nlinux   %s/vmlinuz-linux-cachyos-eac\ninitrd  %s/initramfs-linux-cachyos-eac\noptions %s\n' "$K" "$K" "$BASE$EAC_REQ" |
  sudo tee "$ESP/loader/entries/cachyos-eac.conf" >/dev/null

printf 'default cachyos-eac.conf\ntimeout 0\n' | sudo tee "$ESP/loader/loader.conf" >/dev/null
cat "$ESP/loader/entries/cachyos-eac.conf"
```

This replaces `loader/loader.conf`. If you already use systemd-boot for something else, back it up first.

Register it with the firmware without changing your boot order:

```bash
DEV=$(findmnt -no SOURCE "$ESP")
DISK="/dev/$(lsblk -no PKNAME "$DEV")"
PART=$(cat "/sys/class/block/$(basename "$DEV")/partition")

efibootmgr | grep -q 'CachyOS EAC' ||
  sudo efibootmgr --create-only --disk "$DISK" --part "$PART" \
    --label "CachyOS EAC" --loader '\EFI\cachyos-eac\systemd-bootx64.efi'

efibootmgr    # BootOrder should still start with Limine
```

## 6. Test the EAC boot

```bash
N=$(efibootmgr | sed -n 's/^Boot\([0-9A-F]\{4\}\)\*\? CachyOS EAC.*/\1/p' | head -1)
sudo efibootmgr --bootnext "$N" && sudo reboot
```

After logging in:

```bash
uname -r                             # ends in -cachyos-eac
cat /sys/kernel/security/lockdown    # [integrity] is selected
efibootmgr | grep BootCurrent        # matches the CachyOS EAC number
```

A normal reboot afterwards goes back to Limine.

---

## 7. Install the EAC service for OpenRC

This uses the listener from [kawaiiepic/EACv2-Void-Linux](https://github.com/kawaiiepic/EACv2-Void-Linux), pinned to one revision. The `eac-dinit` folder name is inherited from that adaptation; OpenRC is what runs it.

### 7.1 Download

```bash
cd ~/eac-artix-setup && source ./env.sh

curl -fsSL https://modules-cdn.eac-prod.on.epicgames.com/service/linux_x64/easyanticheat_eos_setup \
  -o easyanticheat_eos_setup

# Private copy of libsystemd (NOT installed system-wide)
libpkg=systemd-libs-262.2-1-x86_64.pkg.tar.zst
archive=https://archive.archlinux.org/packages/s/systemd-libs
curl -fSLO "$archive/$libpkg"
curl -fSLO "$archive/$libpkg.sig"
curl -fsSL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x$arch_fpr" -o arch.asc
gpg --homedir "$stage/gnupg" --import arch.asc

verify_package "$libpkg" "$arch_fpr" && echo "LIBRARY SIGNATURE OK"
```

**Stop if the signature is not OK.** Then:

```bash
member=$(bsdtar -tf "$libpkg" | grep -E '^usr/lib/libsystemd\.so\.0\.[0-9]+\.[0-9]+$')
bsdtar -xOf "$libpkg" "$member" > libsystemd.so.0

revision=058dcd4ea27dc6feb247531616288546ab7a32bd
curl -fsSL "https://raw.githubusercontent.com/kawaiiepic/EACv2-Void-Linux/$revision/run" -o void-run-reference
echo "532ee4241e766c3e334c61a57ced7a30fae44d4c346f92d3b374e462f1bffade  void-run-reference" | sha256sum -c -
```

**Stop if the checksum is not OK.** Then:

```bash
sed 's#/usr/local/libexec/eac-runit/lib#/usr/local/libexec/eac-dinit/lib#g' \
  void-run-reference > eac-listener
python3 -m py_compile eac-listener && echo "LISTENER OK"
```

### 7.2 Create the service files

```bash
cat > systemctl-alt <<'EOF'
#!/bin/sh
set -eu

service=easyanticheat_eos

if [ "$#" -eq 1 ] && [ "$1" = --version ]; then
    printf '%s\n' 'systemd 262 (client library, Artix service adapter)'
    exit 0
fi

while [ "$#" -gt 0 ]; do
    case "$1" in
        --quiet|-q) shift ;;
        *) break ;;
    esac
done

operation=${1:-}
[ "$#" -gt 0 ] && shift

if [ "$operation" = daemon-reload ] && [ "$#" -eq 0 ]; then
    exit 0
fi

unit=
for argument in "$@"; do
    case "$argument" in
        --quiet|-q) ;;
        easyanticheat_eos.service|easyanticheat_eos.socket|easyanticheat_eos.\*)
            [ -z "$unit" ] || exit 2
            unit=$argument ;;
        *) printf 'Unsupported EAC service argument: %s\n' "$argument" >&2; exit 2 ;;
    esac
done
[ -n "$unit" ] || exit 2

backend=$(cat /usr/local/libexec/eac-dinit/backend)

socket_is_listening() {
    awk '$4 == "00010000" && $5 == "0005" && $6 == "01" &&
         $8 == "@easyanticheat_eos" { ready=1 } END { exit !ready }' /proc/net/unix
}

wait_for_listener() {
    attempt=0
    while [ "$attempt" -lt 100 ]; do
        if socket_is_listening; then return 0; fi
        sleep 0.1
        attempt=$((attempt + 1))
    done
    printf '%s\n' 'Timed out waiting for the EAC activation socket' >&2
    return 1
}

start_listener() {
    case "$backend" in
        openrc) rc-service "$service" start ;;
        *) printf 'Unknown EAC service backend: %s\n' "$backend" >&2; return 2 ;;
    esac
}

stop_listener() {
    case "$backend" in
        openrc) rc-service "$service" stop ;;
        *) printf 'Unknown EAC service backend: %s\n' "$backend" >&2; return 2 ;;
    esac
}

case "$operation" in
    start) start_listener && wait_for_listener ;;
    restart) stop_listener && start_listener && wait_for_listener ;;
    stop)
        if [ "$unit" = easyanticheat_eos.service ]; then
            if socket_is_listening; then
                stop_listener && start_listener && wait_for_listener
            fi
        else
            stop_listener
        fi ;;
    is-active|status) socket_is_listening ;;
    *) printf 'Unsupported EAC service operation: %s\n' "$operation" >&2; exit 2 ;;
esac
EOF

cat > eac-openrc <<'EOF'
#!/sbin/openrc-run
description="Easy Anti-Cheat socket listener"
command=/usr/local/libexec/eac-dinit/bin/eac-listener
supervisor=supervise-daemon
respawn_delay=1
respawn_max=0

depend() {
    need localmount
}
EOF

sh -n systemctl-alt && sh -n eac-openrc && echo "SCRIPTS OK"
```

### 7.3 Install and enable

```bash
target=/usr/local/libexec/eac-dinit

sudo install -Dm755 eac-listener "$target/bin/eac-listener"
sudo install -Dm755 systemctl-alt "$target/bin/systemctl"
sudo install -Dm755 easyanticheat_eos_setup "$target/bin/easyanticheat_eos_setup"
sudo install -Dm644 libsystemd.so.0 "$target/lib/libsystemd.so.0"
echo openrc | sudo tee "$target/backend" >/dev/null
sudo install -Dm755 eac-openrc /etc/init.d/easyanticheat_eos
sudo mkdir -p /usr/lib/systemd/system

sudo env PATH="$target/bin:/usr/bin" LD_LIBRARY_PATH="$target/lib" \
  "$target/bin/easyanticheat_eos_setup" install standalone --uid="$(id -u)"

sudo rc-update add easyanticheat_eos default
sudo rc-service easyanticheat_eos start
```

## 8. Install Fortnite

Epic's official route is the Linux version of the **Epic Games Launcher**, which runs Fortnite through Proton. See [Epic's help page](https://www.epicgames.com/help/c-34254770/a22610900). Packaging for Artix is not covered here.

## 9. Add the "Fortnite Mode" start menu button

```bash
mkdir -p ~/.local/bin ~/.local/share/applications

cat > ~/.local/bin/fortnite-mode <<'EOF'
#!/bin/sh
N=$(efibootmgr | sed -n 's/^Boot\([0-9A-F]\{4\}\)\*\? CachyOS EAC.*/\1/p' | head -1)
[ -n "$N" ] || { echo "CachyOS EAC boot entry not found" >&2; exit 1; }
exec pkexec /bin/sh -c "/usr/bin/efibootmgr --bootnext $N && /usr/bin/reboot"
EOF
chmod +x ~/.local/bin/fortnite-mode

cat > ~/.local/share/applications/fortnite-mode.desktop <<EOF
[Desktop Entry]
Type=Application
Name=Fortnite Mode
Comment=Reboot into the CachyOS EAC kernel
Exec=$HOME/.local/bin/fortnite-mode
Icon=applications-games
Terminal=false
Categories=Game;System;
EOF
```

Search for **Fortnite Mode** in your app menu. **Save your work first:** after the password prompt it reboots immediately.

## 10. Optional: an `eac-status` command

```bash
sudo tee /usr/local/bin/eac-status >/dev/null <<'EOF'
#!/bin/sh
echo "Kernel:    $(uname -r)"
echo "Lockdown:  $(cat /sys/kernel/security/lockdown)"
echo "Booted:    $(efibootmgr | grep BootCurrent)"
echo "EAC entry: $(efibootmgr | grep 'CachyOS EAC' | cut -c1-30)"
rc-service easyanticheat_eos status
if ss -xl | grep -q '@easyanticheat_eos'; then
    echo "EAC socket: LISTENING"
else
    echo "EAC socket: NOT LISTENING"
fi
EOF
sudo chmod +x /usr/local/bin/eac-status
```

This checks your setup. It can't promise that Fortnite will accept it.

---

## Updating

The CachyOS packages were installed by hand, so **`pacman -Syu` will not update them**. If Fortnite stops working after an update:

1. Boot your normal kernel.
2. Repeat step 2.
3. Repeat the two `pacman -U` commands in step 4, then `sudo limine-update`.
4. Repeat the "Install it into its own folder" block in step 5.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Secure Boot keys are not among them" | You probably booted the EAC kernel from Limine. Use Fortnite Mode, and check that `CachyOS EAC CA` is enrolled. |
| Reboot lands in Limine | Check that the `CachyOS EAC` entry still exists in `efibootmgr`. BIOS updates can remove it. |
| Still rejected on an MSI board | Run `sudo sbctl status`. For the FQ0001 quirk, CachyOS advises setting Image Execution Policy to **Deny Execute**. Sign all your normal boot files first, and don't restore factory keys. |
| EAC service is stopped | `sudo rc-service easyanticheat_eos start` |

## Removing everything (optional)

```bash
source ~/eac-artix-setup/env.sh

sudo rc-service easyanticheat_eos stop
sudo rc-update del easyanticheat_eos default
sudo rm -rf /etc/init.d/easyanticheat_eos /usr/local/libexec/eac-dinit
sudo rm -f /usr/local/bin/eac-status
rm -f ~/.local/bin/fortnite-mode ~/.local/share/applications/fortnite-mode.desktop

N=$(efibootmgr | sed -n 's/^Boot\([0-9A-F]\{4\}\)\*\? CachyOS EAC.*/\1/p' | head -1)
[ -n "$N" ] && sudo efibootmgr -b "$N" -B
sudo rm -rf "$ESP/EFI/cachyos-eac"
sudo rm -f "$ESP/loader/entries/cachyos-eac.conf" "$ESP/loader/loader.conf"    # keep loader.conf if you use systemd-boot elsewhere

sudo pacman -R linux-cachyos-eac    # run this from your normal kernel
sudo limine-update
```

Your Secure Boot keys stay as they are. Keep `cachyos-eac-signing-key` if you also run CachyOS.

## Credits and sources

- [CachyOS wiki: Easy Anti-Cheat (Linux v2)](https://wiki.cachyos.org/configuration/easy_anti_cheat/)
- [kawaiiepic/EACv2-Void-Linux](https://github.com/kawaiiepic/EACv2-Void-Linux)
- [Epic: Fortnite on Linux](https://www.epicgames.com/help/c-34254770/a22610900)
