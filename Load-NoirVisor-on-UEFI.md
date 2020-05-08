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