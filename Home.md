# Getting Started

## Environment
This flow has been tested under an Ubuntu 24.04 host.  Building uses docker, ensure you've installed docker with the commmand:

`sudo apt install docker.io pre-commit`

Clone the repo.

Verify your docker wrapper is working with:

`./docker-run uname -a`

you should see output from the uname command like:

Linux <hostname> 6.8.0-52-generic #53-Ubuntu SMP PREEMPT_DYNAMIC Fri Jan 10 23:39:43 UTC 2025 aarch64 aarch64 aarch64 GNU/Linux

## Build gem5 for RISC-V

`./docker-run ./b.sh`

This will do a parallel build across all cores and produce the gem5 binary at build/RISCV/gem5.opt

## Running Hello-World using Syscall Emulation

Gem5 can run in two modes: Syscall Emulation (SE) which only supports user space programs and Full System emulation (FS) which simulates an entire machine and boots it.  For a simple baseline, ensure you can get the SE hello world example working, by running:

`./docker-run build/RISCV/gem5.opt configs/learning_gem5/part1/simple-riscv.py`

you should see output like this:

```
Global frequency set at 1000000000000 ticks per second
src/mem/dram_interface.cc:690: warn: DRAM device capacity (8192 Mbytes) does not match the address range assigned (512 Mbytes)
src/arch/riscv/isa.cc:279: info: RVV enabled, VLEN = 256 bits, ELEN = 64 bits
src/base/statistics.hh:279: warn: One of the stats is a legacy stat. Legacy stat is a stat that does not belong to any statistics::Group. Legacy stat is deprecated.
system.remote_gdb: Listening for connections on port 7000
Beginning simulation!
src/sim/simulate.cc:199: info: Entering event queue @ 0.  Starting simulation...
src/sim/syscall_emul.hh:1117: warn: readlink() called on '/proc/self/exe' may yield unexpected results in various settings.
      Returning '/home/eugene/git/gem5/tests/test-progs/hello/bin/riscv/linux/hello'
src/sim/mem_state.cc:448: info: Increasing stack size by one page.
Hello world!
Exiting @ tick 493704000 because exiting with last active thread context
```

output is produced in the m5out directory which includes useful counter/statistics information in stats.txt and the exact configuration that was select in config.json/config.ini.

## Booting Ubuntu 24.04 in RISC-V Full System Emulation

Invoke the configuration script that configures a full system and boots it:

`./docker-run build/RISCV/gem5.opt configs/example/gem5_library/riscv-ubuntu-run.py`

On first run this will download boot firmware (on RISC-V this is OpenSBI), a linux kernel and an Ubuntu 24.04 root filesystem.

```
Resource 'riscv-linux-6.6.33-kernel' was not found locally. Downloading to '/home/ubuntu/.cache/gem5/riscv-linux-6.6.33-kernel'...
Finished downloading resource 'riscv-linux-6.6.33-kernel'.
Resource 'riscv-bootloader-opensbi-1.3.1' was not found locally. Downloading to '/home/ubuntu/.cache/gem5/riscv-bootloader-opensbi-1.3.1'...
Finished downloading resource 'riscv-bootloader-opensbi-1.3.1'.
Resource 'riscv-ubuntu-24.04-img' was not found locally. Downloading to '/home/ubuntu/.cache/gem5/riscv-ubuntu-24.04-img.gz'...
Finished downloading resource 'riscv-ubuntu-24.04-img'.
Decompressing resource 'riscv-ubuntu-24.04-img' ('/home/ubuntu/.cache/gem5/riscv-ubuntu-24.04-img.gz')...
```

subsequent runs will cache these images.

To see UART output during the boot look in m5out/board.platform.terminal.  You can tail this in real-time with `tail -f 5out/board.platform.terminal`

You will see output from OpenSBI, the kernel boot, and systemd startup.  Eventually you will reach a welcome banner

```
Welcome to Ubuntu 24.04 LTS!

[    0.189689] systemd[1]: Hostname set to <ubuntu>.
```

And a lot of time will elapse while Ubuntu does its thing.  Booting a full distro like Ubuntu OS is sloooow.  It's a good check that the simulator is intact but painful to use as part of a regular dev-test cycle.

After so much time has elapsed that you've had time re-evaluate your life choices, the Ubuntu boot will complete.  On my MacBook Pro using an M3 it took over 30 minutes to complete about 1.5 seconds simulated time for the 3GHz RV64 processor.

It's clear from this that development should not rely on booting the full distro.  Either use bare-metal, firmware (OpenSBI), the linux kernel itself (test code) or a simple init process in lieu of the distro's root filesystem.

A curious thing about these disk images is that they are customized for execution on gem5.  An executable is placed on the target called `gem5-bridge` which will signal events to the simulator.  See the [after_boot.sh](https://github.com/gem5/gem5-resources/blob/44d407b75dcdd9e410de570d12aae37aea8e4bd3/src/riscv-ubuntu-22.04/files/after_boot.sh) script that is used to signal these vents.  The utility that provides this signaling is at util/m5 and has a nice [writeup](https://github.com/gem5/gem5/blob/stable/util/m5/README.md).  On RISC-V gem5 chose to use a pseudo-instruction to trap in the simulator.  There are a [number](https://github.com/eugenecohen-osu/hwcow-gem5/blob/186a913a48f13bdd484fcdef17ac3e28d2b8b4c9/include/gem5/asm/generic/m5ops.h#L44) of operations that can be sent over this pseudo-instruction interface.
