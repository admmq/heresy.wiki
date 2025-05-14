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