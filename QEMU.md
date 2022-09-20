
X86_64

The keyword is -nographic and -append "console=ttyS0" to get the kernel bootup message.
```
qemu-system-x86_64 \
        -kernel $WORKSPACE/build/linux-x86-basic/arch/x86_64/boot/bzImage \
        -initrd $WORKSPACE/build/initramfs-busybox-x86.cpio.gz \
        -nographic -append "console=ttyS0"
```

aarch64

qemu-system-aarch64 -machine virt -cpu cortex-a57 -nographic -kernel

for minimum kernel boot

https://cdn.kernel.org/pub/linux/kernel/people/will/docs/qemu/qemu-arm64-howto.html

https://futurewei-cloud.github.io/ARM-Datacenter/qemu/how-to-launch-aarch64-vm/

https://krinkinmu.github.io/2020/12/26/position-independent-executable.html