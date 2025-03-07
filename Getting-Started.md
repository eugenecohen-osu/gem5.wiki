
## Environment
This flow has been tested under an Ubuntu 24.04 host.  Building uses docker, ensure you've installed docker with the commmand:

`sudo apt install docker.io pre-commit`

Clone the repo.

Verify your docker wrapper is working with:

`./docker-run uname -a`

you should see output from the uname command like:

Linux <hostname> 6.8.0-52-generic #53-Ubuntu SMP PREEMPT_DYNAMIC Fri Jan 10 23:39:43 UTC 2025 aarch64 aarch64 aarch64 GNU/Linux

## Build gem5

### ARM
Create a file like build-arm.sh which contains:
```python3 `which scons` build/ARM/gem5.opt -j `nproc` ```

and then invoke it under docker:
```./docker-run ./build-arm.sh```

This will do a parallel build across all cores and produce the gem5 binary at build/ARM/gem5.opt

Note that when the ARM build of gem5 is done the default coherence protocol is CHI (via Ruby):
```
BUILD_ISA=y
USE_ARM_ISA=y
RUBY=y
PROTOCOL="CHI"
RUBY_PROTOCOL_CHI=y
```
Since it's there by default, no additional configuration is needed to build in CHI when selecting the ARM architecture.

### RISC-V
Create a build-riscv.sh file:
```python3 `which scons` build/RISCV/gem5.opt -j `nproc` ```
and invoke it with docker-run:
```./docker-run ./bulid-riscv.sh```

This will do a parallel build across all cores and produce the gem5 binary at build/RISCV/gem5.opt

### RISC-V with CHI Coherency

We have to create a new gem5 configuration file, and place it at build_opts/RISCV_CHI which specifies that we want RISCV but also to use RUBY and the CHI coherency protocol:

```
RUBY=y
PROTOCOL="CHI"
RUBY_PROTOCOL_CHI=y
BUILD_ISA=y
USE_RISCV_ISA=y
```

Then create a build-riscv-chi.sh file:
```python3 `which scons` --verbose build/RISCV_CHI/gem5.opt -j `nproc` ```
and invoke it with docker:
```./docker-run ./build-riscv-chi.sh```


## Running Hello-World using Syscall Emulation

Gem5 can run in two modes: Syscall Emulation (SE) which only supports user space programs and Full System emulation (FS) which simulates an entire machine and boots it.  For a simple baseline, ensure you can get the SE hello world example working, by running:

### RISC-V
`./docker-run build/RISCV/gem5.opt configs/learning_gem5/part1/simple-riscv.py`

### ARM
`./docker-run build/ARM/gem5.opt configs/learning_gem5/part1/simple-arm.py`

### Output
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

And a lot of time will elapse while Ubuntu does its thing.  Booting a full distro like Ubuntu OS is sloooow.  After so much time has elapsed that you've had time re-evaluate your life choices, the Ubuntu boot will complete.  On my MacBook Pro using an M3 it took over an hour to only get to the Network Time Synchronization stage of the full Ubuntu boot at which point I stopped the simulation.  1 hour and 15 minutes of wall time corresponded to 2.9 seconds of simulation time (for the default 3.0 GHz RV64 processor).

```
---------- Begin Simulation Statistics ----------
simSeconds                                   2.898347                       # Number of seconds simulated (Second)
simTicks                                 2898347497587                       # Number of ticks simulated (Tick)
finalTick                                2898347497587                       # Number of ticks from beginning of simulation (restored from checkpoints and never reset) (Tick)
simFreq                                  1000000000000                       # The number of ticks per simulated second ((Tick/Second))
hostSeconds                                   4449.77                       # Real time elapsed on the host (Second)
hostTickRate                                651347361                       # The number of ticks simulated per host second (ticks/s) ((Tick/Second))
hostMemory                                    3436980                       # Number of bytes of host memory used (Byte)
simInsts                                   6526691850                       # Number of instructions simulated (Count)
```

It's clear from this that development should not rely on booting the full distro.  Either use bare-metal, firmware (OpenSBI), the linux kernel itself or a simple init executable in lieu of the distro's root filesystem.

The python-based configuration process in riscv_board.py builds up a system configuration but *also* builds a device tree source for use by linux.  You can inspect this device tree source by examining m5out/device.dts:

```

/ {
    #address-cells = <0x00000002>;
    #size-cells = <0x00000002>;
    compatible = "riscv-virtio";
    memory@80000000 {
        device_type = "memory";
        reg = <0x00000000 0x80000000 0x00000000 0xc0000000>;
    };
    chosen {
        bootargs = "console=ttyS0 root=/dev/vda1 disk_device=/dev/vda rw";
        stdout-path = "/uart@10000000";
    };
    cpus {
        #address-cells = <0x00000001>;
        #size-cells = <0x00000000>;
        timebase-frequency = <0x05f5e100>;
        cpu@0 {
            device_type = "cpu";
            reg = <0x00000000>;
            mmu-type = "riscv,sv48";
            riscv,cbom-block-size = <0x00000040>;
            riscv,cboz-block-size = <0x00000040>;
            status = "okay";
            riscv,isa = "rv64imafdcv_Zicbom_Zicboz_Zicntr_Zicsr_Zifencei_Zihpm_Zba_Zbb_Zbs";
            clock-frequency = <0xb2d05e00>;
            compatible = "riscv";
            phandle = <0x00000002>;
            interrupt-controller {
                #interrupt-cells = <0x00000001>;
                interrupt-controller;
                compatible = "riscv,cpu-intc";
                phandle = <0x00000001>;
            };
        };
        cpu@1 {
            device_type = "cpu";
            reg = <0x00000001>;
            mmu-type = "riscv,sv48";
            riscv,cbom-block-size = <0x00000040>;
            riscv,cboz-block-size = <0x00000040>;
            status = "okay";
            riscv,isa = "rv64imafdcv_Zicbom_Zicboz_Zicntr_Zicsr_Zifencei_Zihpm_Zba_Zbb_Zbs";
            clock-frequency = <0xb2d05e00>;
            compatible = "riscv";
            phandle = <0x00000004>;
            interrupt-controller {
                #interrupt-cells = <0x00000001>;
                interrupt-controller;
                compatible = "riscv,cpu-intc";
                phandle = <0x00000003>;
            };
        };
    };
    soc {
        #address-cells = <0x00000002>;
        #size-cells = <0x00000002>;
        ranges;
        compatible = "simple-bus";
        clint@2000000 {
            reg = <0x00000000 0x02000000 0x00000000 0x0000c000>;
            interrupts-extended = <0x00000001 0x00000003 0x00000001 0x00000007 0x00000003 0x00000003 0x00000003 0x00000007>;
            compatible = "riscv,clint0";
        };
        plic@c000000 {
            reg = <0x00000000 0x0c000000 0x00000000 0x04000000>;
            #address-cells = <0x00000000>;
            #interrupt-cells = <0x00000001>;
            phandle = <0x00000005>;
            riscv,ndev = <0x00000014>;
            interrupts-extended = <0x00000001 0x0000000b 0x00000001 0x00000009 0x00000003 0x0000000b 0x00000003 0x00000009>;
            interrupt-controller;
            compatible = "riscv,plic0";
        };
        pci {
            compatible = "pci-host-ecam-generic";
            device_type = "pci";
            #address-cells = <0x00000003>;
            #size-cells = <0x00000002>;
            #interrupt-cells = <0x00000001>;
            reg = <0x00000000 0x30000000 0x00000000 0x10000000>;
            ranges = <0x01000000 0x00000000 0x00000000 0x00000000 0x2f000000 0x00000000 0x00010000 0x02000000 0x00000000 0x00000000 0x00000000 0x40000000 0x00000000 0x40000000>;
            interrupt-map = <0x00000000 0x00000000 0x00000000 0x00000001 0x00000005 0x00000010 0x00000800 0x00000000 0x00000000 0x00000002 0x00000005 0x00000011 0x00001000 0x00000000 0x00000000 0x00000003 0x00000005 0x00000012 0x00001800 0x00000000 0x00000000 0x00000004 0x00000005 0x00000013>;
            interrupt-map-mask = <0x00001800 0x00000000 0x00000000 0x00000000>;
            dma-coherent;
        };
        uart@10000000 {
            reg = <0x00000000 0x10000000 0x00000000 0x00000008>;
            interrupts = <0x0000000a>;
            clock-frequency = <0x00384000>;
            interrupt-parent = <0x00000005>;
            compatible = "ns8250", "ns16550a";
        };
        virtio_mmio@10008000 {
            reg = <0x00000000 0x10008000 0x00000000 0x00001000>;
            interrupts = <0x00000008>;
            interrupt-parent = <0x00000005>;
            compatible = "virtio,mmio";
        };
        virtio_mmio@10007000 {
            reg = <0x00000000 0x10007000 0x00000000 0x00001000>;
            interrupts = <0x00000008>;
            interrupt-parent = <0x00000005>;
            compatible = "virtio,mmio";
        };
    };
};
```

Note how we have two cpu cores, a core local interrupt controller, a platform level interrupt controller, a simulated PCI(e) fabric, a console uart and two virtio instances (one for disk and one for RNG).

A curious thing about these disk images is that they are customized for execution on gem5.  An executable is placed on the target called `gem5-bridge` which will signal events to the simulator.  See the [after_boot.sh](https://github.com/gem5/gem5-resources/blob/44d407b75dcdd9e410de570d12aae37aea8e4bd3/src/riscv-ubuntu-22.04/files/after_boot.sh) script that is used to signal these vents.  The utility that provides this signaling is at util/m5 and has a nice [writeup](https://github.com/gem5/gem5/blob/stable/util/m5/README.md).  On RISC-V gem5 chose to use a pseudo-instruction to trap in the simulator.  There are a [number](https://github.com/eugenecohen-osu/hwcow-gem5/blob/186a913a48f13bdd484fcdef17ac3e28d2b8b4c9/include/gem5/asm/generic/m5ops.h#L44) of operations that can be sent over this pseudo-instruction interface.

Bi-directional UART Terminal Support

There is a small terminal utility that resides in the gem5 source tree at util/term.  When a simulation is running you can (in another terminal) run this tool and connect.  By default the gem5 simulator listens on port 3456 for connections to the simulated UART, so you can invoke the terminal tool thusly:

```
~/git/gem5/util/term$ ./m5term localhost 3456
==== m5 terminal: Terminal 0 ====

OpenSBI v1.3.1
```

For a config with init=/bin/bash you can have a poke around:

```
root@(none):/# mount -t proc proc /proc
root@(none):/# mount -t sysfs /sys /sys
root@(none):/# cat /proc/cpuinfo
processor       : 0
hart            : 0
isa             : rv64imafdcv_zicbom_zicboz_zicntr_zicsr_zifencei_zihpm_zba_zbb_zbs
mmu             : sv39
mvendorid       : 0x0
marchid         : 0x0
mimpid          : 0x0
root@(none):/# /usr/local/bin/gem5-bridge exit
```
