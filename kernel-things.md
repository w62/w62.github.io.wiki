## Debian

### Install the following packages:
build-essential bc python3 python-is-python3 bison flex libelf-dev libssl-dev libncurses-dev dwarves curl git clang lld

### Some kernel compilation issues:

Q: make[3]: *** No rule to make target 'debian/certs/benh@debian.org.cert.pem', needed by 'certs/x509_certificate_list'. Stop.

A: sed -ri '/CONFIG_SYSTEM_TRUSTED_KEYS/s/=.+/=""/g' .config

Q: BTF: .tmp_vmlinux.btf: pahole (pahole) is not available

A: sudo apt install dwarves

Q: usr/bin/ld: scripts/dtc/dtc-parser.tab.o:(.bss+0x10): multiple definition of 'yylloc'; scripts/dtc/dtc-lexer.lex.o:(.bss+0x0): first defined here

```
A: Remove YYLTYPE yylloc; in scripts/dtc/dtc-lexer.l

+++ b/scripts/dtc/dtc-lexer.l
@@ -38,7 +38,6 @@ LINECOMMENT "//".*\n
#include "srcpos.h"
#include "dtc-parser.tab.h"

-YYLTYPE yylloc;
extern bool treesource_error;
```

```
Error:
make[1]: *** [/home/utkarsh/Desktop/linux/Makefile:1919: .] Error 2
make: *** [Makefile:240: __sub-make] Error 2
```
https://forum.linuxfoundation.org/discussion/865005/facing-error-in-building-the-kernel
### Getting a default config

```
lsmod > /tmp/lsmod.now
cd ${LLKD_KSRC}
make LSMOD=/tmp/lsmod.now localmodconfig
```

### Running in qemu

minimum qemu command line to boot a kernel
```
 qemu-system-aarch64 -nographic -machine virt -m 512M -cpu max -smp 4  -kernel arch/arm64/boot/Image.gz
```
```
qemu-system-aarch64 -machine virt -cpu cortex-a57 -machine \ 
type=virt -nographic -smp 2 -m 4096 \ 
-kernel /boot/<kernel-image>
```

Debian tracking testing 

Install a minimal system

Update /etc/apt/sources.list to
```
deb http://deb.debian.org/debian/ testing main
deb-src http://deb.debian.org/debian/ testing main
```
Run apt full-upgrade
Reboot

Update /etc/default/locale to
```
LANG="en_US.UTF-8"
LANGUAGE="en_US.UTF-8"
LC_ALL="en_US.UTF-8"
LC_CTYPE="en_US.UTF-8"
```

```
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
GRUB_TIMEOUT_STYLE=menu
GRUB_CMDLINE_LINUX_DEFAULT=""
```

[Note: it seems that Ubuntu supplied kernels refused to boot in this way.](https://kasiviswanathanblog.wordpress.com/2020/05/03/arm64-vanilla-kernel-in-qemu/)


[Kernel courses](https://linux-kernel-labs.github.io/refs/heads/master/labs/arm_kernel_development.html)

### Some kernel videos

[LF Live Mentorship Session: Tracing with Ftrace: Critical Tooling for Linux Development](https://www.youtube.com/watch?v=mlxqpNvfvEQ)

[Kernel Recipes 2017 - Understanding the Linux Kernel via Ftrace - Steven Rostedt](https://www.youtube.com/watch?v=2ff-7UTg5rE)

[Steven Rostedt - Learning the Linux Kernel with tracing](https://www.youtube.com/watch?v=JRyrhsx-L5Y)
