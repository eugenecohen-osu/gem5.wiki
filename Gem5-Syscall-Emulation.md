When running in Syscall Emulation (SE) mode, gem5 must intercept syscalls from applications and handle them in a manner compatible with the OS they are emulating.  This means that as the OS kernel ABI evolves the gem5 SE must be updated to keep up with changes.

# Missing Syscalls

When a syscall is not implemented gem5 will display an error like:

```fatal: Syscall 435 out of range```

You can inspect the syscalls supported in the gem5 source.  You will need to know a) the OS you're emulating (hopefully Linux) and b) the processor architecture (e.g. RISC-V 32 or ARM 64).  So for ARM Linux you would examine `src/arch/arm/linux/se_workload.cc`.

So for our example of syscall 435 we can look at the syscall emulation table for 64-bit ARM linux:

```
class SyscallTable64 : public SyscallDescTable<EmuLinux::SyscallABI64>
...
        {  base + 292, "io_pgetevents"},
        {  base + 293, "rseq", ignoreWarnOnceFunc },
        {  base + 294, "kexec_file_load"},
        { base + 1024, "open", openFunc<ArmLinux64> },
        { base + 1025, "link" },
        { base + 1026, "unlink", unlinkFunc },
        { base + 1027, "mknod", mknodFunc },
```

and as we see there's a big jump that skips over 435.

How do we know what 435 is?  We could just look at glibc or linux kernel source code or through searching we can find a [quick reference](https://www.chromium.org/chromium-os/developer-library/reference/linux-constants/syscalls/#aarch64_435) from the chromium project (chromium runs on the linux kernel, so that's ok).

From this reference we see this is the clone3 syscall.  This is a series of syscalls that implements fork-like functionality as we can see from the [clone3 man page](https://man.archlinux.org/man/clone3.2.en).  Now we can look in search the gem5 source and see if clone3 was implemented for other processor architectures, and lo and behold we see it in place for both X86 and RISC-V already:

```
src/arch/x86/linux/syscall_tbl64.cc:    { 435, "clone3", clone3Func<X86Linux64> },
src/arch/riscv/linux/se_workload.cc:    { 435,  "clone3", clone3Func<RiscvLinux64> },
src/sim/syscall_emul.hh:clone3Func(SyscallDesc *desc, ThreadContext *tc,
```

So in this case it could be as simple as just following the same pattern to add support for 64-bit arm.  

## Analyzing Syscalls Used by a Program

We can use strace under linux (a real linux) to trace syscall usage.  On a host/vm/qemu just launch the command under strace:

```strace -n -o strace.txt ./threads```

and thanks to the -n switch we can see the syscalls including syscall number:

```
[ 134] rt_sigaction(SIGRT_1, {sa_handler=0xfd15ae0c2840, sa_mask=[], sa_flags=SA_ONSTACK|SA_RESTART|SA_SIGINFO}, NULL, 8) = 0
[ 135] rt_sigprocmask(SIG_UNBLOCK, [RTMIN RT_1], NULL, 8) = 0
[ 222] mmap(NULL, 8454144, PROT_NONE, MAP_PRIVATE|MAP_ANONYMOUS|MAP_STACK, -1, 0) = 0xfd15ad600000
[ 226] mprotect(0xfd15ad610000, 8388608, PROT_READ|PROT_WRITE) = 0
[ 135] rt_sigprocmask(SIG_BLOCK, ~[], [], 8) = 0
[ 435] clone3({flags=CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD|CLONE_SYSVSEM|CLONE_SETTLS|CLONE_PARENT_SETTID|CLONE_CHILD_CLEARTID, child_tid=0xfd15ade0f230, parent_tid=0xfd15ade0f230, exit_signal=0, stack=0xfd15ad600000, stack_size=0x80ea20, tls=0xfd15ade0f8a0} => {parent_tid=[36110]}, 88) = 36110
[ 135] rt_sigprocmask(SIG_SETMASK, [], NULL, 8) = 0
[ 222] mmap(NULL, 8454144, PROT_NONE, MAP_PRIVATE|MAP_ANONYMOUS|MAP_STACK, -1, 0) = 0xfd15acc00000
[ 226] mprotect(0xfd15acc10000, 8388608, PROT_READ|PROT_WRITE) = 0
[ 135] rt_sigprocmask(SIG_BLOCK, ~[], [], 8) = 0
```

and cross-reference this to gem5's syscall emulation table

### Tracing Syscals when Running Cross-Architecdture

It's possible to run non-native binaries on Linux use QEMU User Mode emulation.  In this case, strace can't be used but something similar in QEMU can by setting an environment variable first:

```
QEMU_STRACE=1 ./threads
```

Interestingly qemu does not implement syscall 435 either although it does not cause an error and the target libc falls about to original clone:

```
87009 rt_sigprocmask(SIG_UNBLOCK,0x00002aaaab2aa978,NULL,8) = 0
87009 mmap(NULL,8392704,PROT_NONE,MAP_PRIVATE|MAP_ANONYMOUS|MAP_STACK,-1,0) = 0x00002aaaab745000
87009 mprotect(0x00002aaaab746000,8388608,PROT_READ|PROT_WRITE) = 0
87009 rt_sigprocmask(SIG_BLOCK,0x00002aaaab6703b8,0x00002aaaab2aa968,8) = 0
87009 Unknown syscall 435
87009 clone(CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD|CLONE_SYSVSEM|CLONE_SETTLS|CLONE_PARENT_SETTID|CLONE_CHILD_CLEARTID,child_stack=0x00002aaaabf44a10,parent_tidptr=0x00002aaaabf45230,tls=0x00002aaaabf458c0,child_tidptr=0x00002aaaabf45230) = 87012
87009 rt_sigprocmask(SIG_SETMASK,0x00002aaaab2aa968,NULL,8) = 0
87009 rt_sigprocmask(SIG_SETMASK,0x00002aaaabf45850,NULL,8) = 0
87009 mmap(NULL,8392704,PROT_NONE,MAP_PRIVATE|MAP_ANONYMOUS|MAP_STACK,-1,0) = 0x00002aaaabf46000
```

