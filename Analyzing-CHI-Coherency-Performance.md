Now that we can model CHI interconnects we want to analyze the performance of CHI cache coherency.

# Thrasher Test Program

In order to ensure that interesting coherency traffic occurs we need a multi-processor environment where cores share data in the same cachelines.  We created a multi-threaded test case that is designed to generate coherency traffic by inducing false-sharing.

Using the C++ std::threading interface we create a test program that allocates a thread for each CPU where each thread repeatedly increments a 32-bit value in memory.  A parameter is defined to control the placement of this data to either induce or avoid false-sharing.

## Invocation

The program accepts one argument which is the stride in memory for the respective 32-bit values.  A stride of 1 will pack the values together so that values shared by different CPUs will occupy one 64-byte cacheline.  (We can fit up to 16 CPUs worth of uint32/4-byte data in one 64-byte cacheline).

Alternatively, we can increase this stride to ensure that each CPU will access its own dedicated cacheline.  A stride value of 16 will pad the values to ensure that each 4B value will be spaced out 64B apart eliminating false sharing on the 64B-sized-cacheline architecture.  To verify proper placement, we print the address of each data element at the start of the test.

Here's a 4-core packed configuration with a stride of 1 to induce false sharing:
```
Running on 4 cores. with 10000 values and data stride of 1 uint32_t values
a[i] at address 0x 23c220
a[i] at address 0x 23c224
a[i] at address 0x 23c228
a[i] at address 0x 23c22c
```

And here's the padded config with a stride of 16 to avoid false sharing:
```
Running on 4 cores. with 10000 values and data stride of 16 uint32_t values
a[i] at address 0x 23c220
a[i] at address 0x 23c260
a[i] at address 0x 23c2a0
a[i] at address 0x 23c2e0
```

# Test Cases

## Configuration

We execute using gem5 Syscall Emulation (SE) using the CHI 2x4 mesh using 2 HN-Fs with caches.  Each CPU is a RiscvTimingSimpleCPU and each have their own L1 Data, L1 Instruction and Unified L2 caches.

TODO: get cache sizes
TODO: get model latencies and clock rates

## Permutations

We define 8 test permutations, varying the number number of processors, and across either packed (stride 1) or padded (stride 16) configurations.

|   Case      | Cores | Stride |
| ----------- | ----- | ------ |
| 1c-stride1  |   1   |   1    |
| 2c-stride1  |   2   |   1    |
| 4c-stride1  |   4   |   1    |
| 8c-stride1  |   8   |   1    |
| 1c-stride16 |   1   |   16   |
| 2c-stride16 |   2   |   16   |
| 4c-stride16 |   4   |   16   |
| 8c-stride16 |   8   |   16   |


# Data Collected

To analyze the effect of coherency on CPU performance we collect CPU cycles and cycles per instruction (CPI) as we expect the CPU performance to reduce (more cycles, higher CPI) as coherency traffic increases.

We also capture counters for CHI coherency traffic at the HN-Fs, snoops to L2 cache and snoops to L1 d-cache.

|    Stat      | Reason                                                           |
| ------------ | ---------------------------------------------------------------- |
| Cycles       | Compare processor performance reduction due to coherency traffic |
| CPI          | Compare processor performance reduction due to coherency traffic |
| L1/L2 Snoops | Compare amount of coherency traffic across different strides     |
| HNF Snoops   | Examine coherency traffic as well as HN-F SAM effects            |

