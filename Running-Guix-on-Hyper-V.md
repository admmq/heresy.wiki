# Why?
Hyper‐V is relatively popular solution for deploying a hypervisor. Especially in small companies. It happened I have to use it on my current (at the moment of writing this page) job. Wouldn't it be great to deploy a custom service on top of Guix (system) on such hypervisor? I thought so, but there were no clear instructions. That's why I wrote mine.

# Creating a bootable image
Creating an iso of Guix is trivial and described here in [Guix manual](https://guix.gnu.org/manual/devel/en/html_node/Building-the-Installation-Image.html). Unfortunately, such image will not boot on gen 2 hyper-v vm. It will not mount the virtual disk. This can be resolved by adding initrd modules hv_storvsc, hv_vmbus and hv_utils to installation-os definition in gnu/system/install.scm.
```scheme
...
(define installation-os
  ;; The operating system used on installation images for USB sticks etc.
  (operating-system
    (initrd-modules (append (list "hv_storvsc" "hv_vmbus" "hv_utils")
                            %base-initrd-modules))
    (host-name "gnu")
...
```
After that run
```bash
guix system image --image-type=iso9660 gnu/system/install.scm
```
This will generate an installation image which will successfully run on gen 2 hyper-v vm.

# Installing Guix
After booting Guix, I choose manual installation using command line. There you can create (or copy one of many examples from /etc/configuration/) config file. Don't forget to include hv_storvsc, hv_vmbus, hv_utils the same way you did for the installation image.

# Fixing screen resolution
My original goal was to deploy a headless Guix (system) instance. But for some reason the thought appeared in my head - "why not install x11"? So I installed my favorite window manager and found out that my vm screen is running in 1024x768 pixels. This vm can do better. Especially knowing that it's default resolution is 1920x1200. This information can be viewed by running this powershell command.
```powershell
Get-VMVideo -VMName "my vm name"
```
After some investigation I found out that I can set resolution using hyperv_fb. There are two options.
## Set resolution in GRUB menu
Boot the vm, choose the desired Guix boot entry and press 'e' to edit the boot parameters. You need to add "video=hyperv_fb:1920x1200". Modify the "linux" line to include new resolution. Originally this line looks something like this.
```grub
linux /gnu/store/...-linux.../bzImage root=/dev/sdX quiet
```
Make it look like this
```grub
linux /gnu/store/...-linux.../bzImage root=/dev/sdX quiet video=hyperv_fb:1920x1200
```
Then press Ctr+x and boot the vm. Unfortunately, it didn't work and I don't know why. But setting resolution to 1920x1080 worked. Which is better but this vm resolution will reset after a reboot.
## Set resolution in the system configuration file
Just append kernel-arguments with described above parameter.
```scheme
...
(operating-system
  (initrd-modules (append (list "hv_storvsc" "hv_vmbus" "hv_utils")
                          %base-initrd-modules))
  (kernel-arguments
   (append
    '("video=hyperv_fb:1920x1080")
    %default-kernel-arguments))
...
```