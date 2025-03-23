So, there is ```customize-linux``` procedure in guix which can be used to produce a kernel package with a custom kernel config. It is located in ```gnu/packages/linux.scm```:
```
(define* (customize-linux #:key name
                          (linux linux-libre)
                          source
                          defconfig
                          (configs "")
                          extra-version)
```
As you can see it requires a ````defconfig``` (not a ```.config``` we usually use in other distros). To produce such file you need to get Linux source code. Then, as always, make a ```.config``` (or provide one you have). Then run ```make savedefconfig```. This command will created the ```defconfig``` file. It can be located using guile ```local-file``` procedure.
Here is an example of my linux package:
```
(define-module (my-local-packages)
  #:use-module (guix)
  #:use-module (nongnu packages linux)
  #:use-module (gnu packages linux)
  #:use-module (guix git-download))

(define-public my-linux-package
  (package
    (inherit (customize-linux
              #:linux linux-6.13
              #:defconfig (local-file "defconfig")))
    (name "my-linux-package")
    (version "v6.13")
    (source
     (origin
       (method git-fetch)
       (uri (git-reference
             (url "https://github.com/torvalds/linux")
             (commit version)))
       (file-name (git-file-name name version))
       (sha256
        (base32 "0ba4cik4aag1l9rvv2mmx987b2sfrz4avxwm1x28ib65chmbcg8l"))))))

my-linux-package
```
It is the content of ```linux.scm``` file. In the same directory I have ```defconfig```. As you can see I inherit customized linux package with my custom config. Then I redefine name, version and source fields.
This package can be built with:
```
guix build --file=./linux.scm
```
Well, now I have the package. How can I use it in my system configuration?
```
(load "../path/to/linux.scm")
(use-modules ...
             ((my-local-packages)  #:prefix local:))
             ...)

(operating-system
  ...
  
  (kernel local:my-linux-package)
  
  ...)
```
I replaced other code with ```...```. And I use ```#:prefix``` to clarify where I get variables from (It's not required but I like it :)).