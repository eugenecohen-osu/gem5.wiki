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


# Defining a Basic CHI Multiprocessor Config

There's a basic CHI test in the gem5 tree at tests/gem5/chi_protocol/configs/chi-with-isa.py .  This is designed to test basic CHI protocol support across some number of processors a single crossbar interconnect and one dram controller.  Interestingly X86, ARM and RISC-V architecture are all supported.  The upstream test only runs a single-threaded matrix-multiple executable which is not particularly interesting for multiprocessor and coherency traffic.

Using this config as a baseline we can specialize this case for our RISCV system and employ a multi-threaded workload.  We create a new python config, called chi-riscv-thread.py which at its core is still the simple one-interconnect, one-dram config:

```
requires(
    isa_required=ISA.RISCV, coherence_protocol_required=CoherenceProtocol.CHI
)

cache_hierarchy = PrivateL1CacheHierarchy(size="512KiB", assoc=8)

memory = SingleChannelDDR3_1600(size="32MiB")

processor = SimpleProcessor(
    cpu_type=CPUTypes.TIMING,
    isa=ISA.RISCV,
    num_cores=args.num_cores,
)

board = SimpleBoard(
    clk_freq="3GHz",
    processor=processor,
    memory=memory,
    cache_hierarchy=cache_hierarchy,
)

thispath = os.path.dirname(os.path.realpath(__file__))
bin_path = os.path.join(
    thispath,
    "../../..",
    "test-progs/threads/bin/riscv/linux/threads",
)

# construct the binary resource for the threads app
binary_res = BinaryResource(local_path=bin_path)

# SimpleBoard inhereits from SEBinaryWorkload
board.set_se_binary_workload(binary=binary_res, arguments=args.arguments)

simulator = Simulator(board=board)
simulator.run()
```

# Running Tests
We can then invoke the threaded test against our RISCV_CHI simulator variant and specify the # of CPU cores on the command line:

In a file called r-riscv.sh:
```
build/RISCV_CHI/gem5.opt \
    tests/gem5/chi_protocol/configs/chi-riscv-thread.py \
    --num-cores 4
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


