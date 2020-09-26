# Build
To load NoirVisor on UEFI, you should firstly build NoirVisor for UEFI. There are two files: `bootx64.efi` and `NoirVisor.efi` <br>
The `bootx64.efi` is an EFI Application image that can be loaded by firmware. This image works as a loader of NoirVisor. It determines system capability and loads NoirVisor Runtime Driver. <br>
The `NoirVisor.efi` is an EFI Runtime Driver image that works as hypervisor, and remains existence after OS loads.

# Preparation
Get a USB flash stick and partition it using GPT to an FAT32 partition. Multiple Megabytes should be sufficient. <br>
Copy the EFI images to the partition. Place them to `\EFI\BOOT\bootx64.efi` and `\NoirVisor.efi` respectively. <br>
Please note that the EFI Runtime Driver, `NoirVisor.efi`, is in root directory.

# Boot
Enter your firmware and change the boot priority so that NoirVisor is loaded prior to OS boot. <br>
Alternatively, you may load the NoirVisor regardless of boot sequence on boot menu. After NoirVisor loaded exit to firmware, you may load OS in default priority. <br>
For virtual machines like VMware, you might have to manually add boot options for NoirVisor to the firmware.

# VMware
To load NoirVisor on VMware UEFI, you have to manually add your boot option for NoirVisor. Follow the steps to add boot option:
1. Enter `Enter Setup`.
2. Enter `Configure boot options`.
3. Enter `Add boot options`.
4. Locate your USB Flash Stick and enter it.
5. Enter `<EFI>`
6. Enter `<BOOT>`
7. Enter `bootx64.efi`
8. You should see `Input the description` and `Input optional data`. In the `Input the description` box, type whatever you want, but make sure you can distinguish this is the USB Flash Stick that NoirVisor image is located.
9. Enter `Commit changes and exit`.
10. Now return to the `Configure boot options`.
11. Enter `Change boot order`.
12. Enter `Change the order`. Use `uparrow` key to select the USB Flash Stick. Use `+` key and `-` key to change the order. Make sure NoirVisor will be loaded prior to OS boot.
13. Enter `Commit changes and exit`.
14. Enter `Exit the Boot Maintenance Manager`.
15. Enter `Boot normally`.

## Troubleshooting
The common issue is that you fail to locate your USB flash stick when adding boot options. To resolve this problem, go to your VM settings and configure your USB Controller. If your USB flash stick is based on USB3.0 and you inserted it onto USB3.x slot, while USB Controller is configured to USB2.0, VMware won't load your USB Flash Stick.