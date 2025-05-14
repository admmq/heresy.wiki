# Why?
Hyper‐V is relatively popular solution for deploying a hypervisor. Especially in small companies. It happened I have to use it on my current (at the moment of writing this page) job. Wouldn't it be great to deploy a custom service on top of Guix (system) on such hypervisor? I thought so, but there were no clear instructions. That's why I wrote mine.

# Creating a bootable image
Creating an iso of Guix is trivial and described here in [Guix manual](https://guix.gnu.org/manual/devel/en/html_node/Building-the-Installation-Image.html). Unfortunately, such image will not boot on gen 2 hyper-v vm. It will not mount the virtual disk. This can be resolved by adding initrd modules hv_storvsc, hv_vmbus and hv_utils.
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

# Installing Guix

# Fixing screen resolution