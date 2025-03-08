There is a multi-threaded test in the gem5 source tree already at tests/test-progs/threads/src/threads.cpp .  This uses C++ standard threading (std::thread).

# Building Thread Test
By default this is only built for x86 but the makefile at tests/test-progs/threads/src/Makefile can be adjusted to add other architectures:

```
../bin/x86/linux/threads: threads.cpp
	g++ -o ../bin/x86/linux/threads threads.cpp -pthread -std=c++11

../bin/arm/linux/threads: threads.cpp
	aarch64-linux-gnu-g++ -static -o ../bin/arm/linux/threads threads.cpp -pthread -std=c++11

../bin/riscv/linux/threads: threads.cpp
	riscv64-linux-gnu-g++ -static -o ../bin/riscv/linux/threads threads.cpp -pthread -std=c++11
```

Note the -static switch - without this a dynamic library will be built and if you are running cross-architecture some difficult dynamic library path fixups will be required.

## Note about Syscall Emulation on ARM

The ARM SE support has fallen behind both X86 and RISC-V.  For example the clone3 syscall is not supported on ARM even though it is on X86 and RISC-V.  This seems to indicate that gem5 ARM support is not getting the same level of attention as other architectures.

Even porting clone3 syscall support to ARM there are other defects like handling of special files such as handling of special filesystem devices like `/sys/devices/system/cpu/online` which is used by std::threading to detect number of cores.

So until ARM gets updated it's probably best to focus on a better supported architecture like RISC-V.


## Note About Deprecation Warnings for se.py 

Note: The gem5 scripts will warn that se.py is deprecated.  However for many configurations there are no alternatives in-tree that don't use se.py, specifically the CHI.py module which requires the command-line options and system construction from se.py.  If you try to avoid this you end up going on a wild goose chase and end up back to realizing that se.py is the only way to go until the in-tree configurations are rewritten.  The [explanation](https://www.mail-archive.com/gem5-users@gem5.org/msg21888.html) from Bobby Bruce is that the file is messy therefore everyone should go and write their own separate configurations instead (while citing the most trivial example of a system, thanks).

Since some of us don't have a PhD in gem5 configuration scripting, we willfully disregard this deprecation warning and continue using se.py for CHI configuration until something just as easy comes along.

# Defining the CHI Configuration

Since we're using se.py we pass parameters specifying the processor, interconnect and memory topology and these get mapped to CHI constructs behind the scenes, specifically the system address -> HNF mappings and the HNF

We can interpret the result of the CHI mappings in the form of the generated config.ini and to some extend in the graphical format dot/svg/pdf files.  The auto-generated topologies are unwieldy but can at least be used to verify understanding.

![image](https://github.com/user-attachments/assets/2c115f84-ed9c-45ec-bb9f-c213faeef3c8)


# Running Tests
We can then invoke the threaded test against our RISCV_CHI simulator variant and specify SE configuration accordingly:

In a file called r-riscv.sh:
```
./build/RISCV_CHI/gem5.opt configs/deprecated/example/se.py --ruby --topology=Pt2Pt \
    --cpu-type=RiscvTimingSimpleCPU \
    --num-cpus=4 \
    --num-dirs=2 \
    --num-l3caches=2 \
    --cmd=tests/test-progs/threads/bin/riscv/linux/threads
```
we then invoke:
```./docker-run r-riscv.sh```
which produces the output:
```
Global frequency set at 1000000000000 ticks per second
src/arch/riscv/isa.cc:279: info: RVV enabled, VLEN = 256 bits, ELEN = 64 bits
src/base/statistics.hh:279: warn: One of the stats is a legacy stat. Legacy stat is a stat that does not belong to any statistics::Group. Legacy stat is deprecated.
src/arch/riscv/isa.cc:279: info: RVV enabled, VLEN = 256 bits, ELEN = 64 bits
src/arch/riscv/isa.cc:279: info: RVV enabled, VLEN = 256 bits, ELEN = 64 bits
src/arch/riscv/isa.cc:279: info: RVV enabled, VLEN = 256 bits, ELEN = 64 bits
board.remote_gdb: Listening for connections on port 7000
src/sim/simulate.cc:199: info: Entering event queue @ 0.  Starting simulation...
src/mem/ruby/system/Sequencer.cc:704: warn: Replacement policy updates recently became the responsibility of SLICC state machines. Make sure to setMRU() near callbacks in .sm files!
Running on 4 cores. with 100 values
src/sim/power_state.cc:105: warn: PowerState: Already in the requested power state, request ignored
Waiting for other threads to complete
src/sim/syscall_emul.cc:86: warn: ignoring syscall madvise(...)
Validating...Success!
```
(some warnings removed for readability)


