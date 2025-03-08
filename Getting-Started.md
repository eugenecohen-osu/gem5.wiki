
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
