# Wi-Fi and Bluetooth firmware

T2 Macs need Broadcom Wi-Fi and Bluetooth firmware that only Apple ships, inside
macOS. KaiT2en does not package it. The profiles turn on the patched Broadcom
drivers (`hardware.kait2en.wireless`), but you have to supply the firmware
yourself.

This page condenses the t2linux wiki's
[NixOS installation guide](https://wiki.t2linux.org/distributions/nixos/installation/#wi-fi-and-bluetooth-setup)
and its [Wi-Fi and Bluetooth guide](https://wiki.t2linux.org/guides/wifi-bluetooth/#setting-up).
If they disagree with this page, the wiki is right.

## 1. Get the firmware

Download the t2linux firmware script,
[`firmware.sh`](https://wiki.t2linux.org/tools/firmware.sh). On the t2linux
NixOS ISO it is already installed as `get-apple-firmware`. Wherever this page
says `get-apple-firmware`, you can run `bash /path/to/firmware.sh` instead.

Choose one method:

| Method | Needs macOS? | What you do |
|---|---|---|
| **1** | Yes | Run the script on macOS and choose "copy to the EFI partition". Then run it again on Linux and choose "retrieve the firmware from the EFI partition". |
| **2** | Yes | Run the script on macOS and choose "create a tarball". This writes `~/Downloads/firmware.tar`. Copy that file to Linux. Nothing has to run on Linux. |
| 3 | — | **Not supported on NixOS.** It builds a distro package, and NixOS doesn't use one. |
| **4** | Yes, on disk | Run the script on Linux and choose "retrieve the firmware directly from macOS". It reads the macOS partition and needs ISO v6.9.3 or later, or the `apfs` kernel module. |
| **5** | No | Run the script on Linux. It downloads a recovery image of about 650 MB from Apple and extracts the firmware from it. It needs internet access. |

Methods 4 and 5 don't work on the iMac19,1, iMac19,2 or iMacPro1,1.

## 2. Install it for the current boot (imperative)

Use this in the installer or to get online for the first time. It does not last
across rebuilds, so finish with step 3.

NixOS has no `/lib/firmware/brcm`, so create it first:

```sh
sudo mkdir -p /lib/firmware/brcm
```

Then follow your method:

```sh
# Method 1 or 4
sudo get-apple-firmware

# Method 2
sudo tar -xf /path/to/firmware.tar -C /lib/firmware/brcm
sudo modprobe -r brcmfmac_wcc; sudo modprobe -r brcmfmac; sudo modprobe brcmfmac
sudo modprobe -r hci_bcm4377; sudo modprobe hci_bcm4377

# Method 5
sudo nix shell nixpkgs#{dmg2img,curl} -c get-apple-firmware
```

To connect, run `systemctl start wpa_supplicant` and then use `wpa_cli`.

## 3. Install it permanently (declarative)

Put the firmware in your configuration directory and add it to
`hardware.firmware`.

**Methods 1, 4 and 5.** After step 2, the files are in `/lib/firmware/brcm`.
Copy `/lib/firmware` into your configuration directory, then add:

```nix
{ pkgs, ... }:
{
  hardware.firmware = [
    (pkgs.stdenvNoCC.mkDerivation (final: {
      name = "brcm-firmware";
      src = ./firmware/brcm;
      installPhase = ''
        mkdir -p $out/lib/firmware/brcm
        cp ${final.src}/* "$out/lib/firmware/brcm"
      '';
    }))
  ];
}
```

**Method 2.** Copy `firmware.tar` into your configuration directory, then add:

```nix
{ pkgs, ... }:
{
  hardware.firmware = [
    (pkgs.stdenvNoCC.mkDerivation (final: {
      name = "brcm-firmware";
      src = ./firmware.tar;
      dontUnpack = true;
      installPhase = ''
        mkdir -p $out/lib/firmware/brcm
        tar -xf ${final.src} -C $out/lib/firmware/brcm
      '';
    }))
  ];
}
```

Then run `nixos-rebuild switch`. The firmware is Apple's, so keep it out of
public repositories. If your configuration is a flake, `git add` the files
first. A flake only sees files that git tracks.
