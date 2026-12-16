# VTune Profiling Tutorial: Matrix Multiplication Optimization

## Table of Contents
1. [Tutorial Overview](#1-tutorial-overview)
2. [Prerequisites](#2-prerequisites)
3. [Building the Programs](#3-building-the-programs)
4. [Understanding the Implementations](#4-understanding-the-implementations)
5. [VTune Profiling Workflow](#5-vtune-profiling-workflow)
6. [Analysis Types](#6-analysis-types)
7. [Step-by-Step Tutorial](#7-step-by-step-tutorial)
8. [Interpreting Results](#8-interpreting-results)
9. [Advanced Topics](#9-advanced-topics)
10. [Quick Reference](#10-quick-reference)
11. [Next Steps](#11-next-steps)
12. [Additional Resources](#12-additional-resources)

## 1. Tutorial Overview

### What is VTune?
**Intel VTune Profiler** is a performance analysis tool developed by Intel. VTune runs alongside
your program and collects profiling data while the CPU executes program instructions. Data is collected either by
**sampling** (periodically interrupting the program using OS timers) or by reading the CPU's
**hardware performance-monitoring counters (PMCs)**. The results are mapped back to your functions,
source code lines, and assembly.

The analyses used in this tutorial are:

1. **Hotspots**: measures in which functions, loops, or source code lines the program spends most
   of its execution time.
2. **Memory Access**: measures how many clock cycles the CPU is stalled waiting on each level of the
   memory hierarchy (L1, L2, L3, DRAM), along with LLC miss counts, average load latency, and
   memory bandwidth.
3. **Threading**: measures how evenly work is distributed across cores (load imbalance), how many
   cores are used (CPU utilization), and how much time threads spend waiting, either blocked
   (sleeping) or busy-waiting (spinning in a loop while consuming CPU time).
4. **Microarchitecture Exploration**: primarily used to apply the
   **Top-down Microarchitecture Analysis Method (TMAM)**, which breaks down the CPU's pipeline slots into four categories: Retiring, Bad Speculation,
   Front-End Bound, and Back-End Bound. It is used to find the cause of the pipeline stalls.
   Reference: A. Yasin, ISPASS 2014, [doi:10.1109/ISPASS.2014.6844459](https://doi.org/10.1109/ISPASS.2014.6844459).

VTune is built for and optimized for Intel processors. Hardware event-based analyses (Memory
Access, Microarchitecture Exploration) require a supported Intel CPU (4th-generation Core / Xeon v3
or newer). Other processors are not officially supported.

VTune is free to use and is part of the Intel oneAPI toolkit, but it can also be downloaded and
used as a standalone package. It is available for both Windows and Linux. Linux is the more
commonly used platform for computer architecture and performance evaluation research, because it
offers a wide range of advanced tools and full control over the experimental environment (CPU
frequency, energy measurements, perf, Pin). For that reason, this tutorial focuses on using
VTune on Linux.

### What We Will Do
In this tutorial we profile three implementations of matrix multiplication, each one
fixing a bottleneck that VTune reveals in the previous one:

1. **Naive Implementation** (`src/matrix_naive.c`)
   - Simple triple-nested loop: O(n³).
   - Poor cache locality.
   - Baseline for comparison.

2. **Blocked Implementation** (`src/matrix_blocked.c`)
   - Cache-aware blocking/tiling.
   - Improved memory access patterns.
   - Better cache utilization.

3. **Parallel Blocked Implementation** (`src/matrix_parallel.c`)
   - OpenMP parallelization.
   - Multi-threaded execution.
   - Combined blocking + parallelism.

For each version we build it, profile it with VTune, interpret the results, and compare it
against the previous version.

### Learning Objectives
After this tutorial, you should be able to:

1. Explain what VTune is, why it is useful, and what profiling analysis you can perform.
2. Install VTune, setup your environmental variables and run VTune alongside your program.
3. Use different type of profiling analysis.
4. Identify performance bottlenecks from your measurements.
5. Understand cache behavior and memory access patterns.
6. Analyze thread parallelism and load balancing.
7. Compare performance metrics across different matrix multiplication implementations.

## 2. Prerequisites

### Required Software
- Linux operating system. This tutorial was tested on Ubuntu 26.04.1 and kernel 7.0.0-48-generic.
- **Git**, to clone this repository.
- **C Compiler** with C17 support and **Make** (`gcc` and `make` from `build-essential`).
- **OpenMP** support for the parallel implementation (included with `gcc`).
- **Intel VTune Profiler** (part of Intel oneAPI Toolkit or standalone).

**Tested environment:** Ubuntu 26.04.1, kernel 7.0.0-48-generic, GCC (`build-essential`),
Intel oneAPI Toolkit 2026.2.0.667, Intel VTune Profiler 2026.6.0 (build 633341),
Dell XPS 8950 (Intel Alder Lake).

### Installing Git and Build Tools
```bash
sudo apt update
sudo apt install -y git build-essential

# Verify
git --version
gcc --version
make --version
```

### Cloning the Tutorial Repository
Clone the repository into your home directory:
```bash
cd ~
git clone https://github.com/triplethreadinggh/vtune_tutorial.git
cd ~/vtune_tutorial
```

### Installing VTune

**Option 1: Intel oneAPI Toolkit (Recommended)**

1. Go to the [Intel oneAPI Toolkit download page](https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html).
   Select **Linux** as the operating system and **Offline Installer**, then copy the `wget` URL
   from the [Installation from the Command Line](https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html?packages=oneapi-toolkit&oneapi-toolkit-os=linux&oneapi-lin=offline#collapseCollapsible1783083005765)
   section. The URL and version change with every release. The commands below use the version
   this tutorial was tested with.

2. Download the installer (~2.2 GB) into `~/Downloads`:
   ```bash
   cd ~/Downloads
   wget https://registrationcenter-download.intel.com/akdlm/IRC_NAS/902d3dfc-ece4-4282-9a4a-48020ca454e6/intel-oneapi-toolkit-2026.2.0.667_offline.sh
   ```

3. Run the installation. The default directory is `/opt/intel/oneapi`:
   ```bash
   sudo sh ./intel-oneapi-toolkit-2026.2.0.667_offline.sh -a --silent --cli --eula accept
   ```
   After a successful install, the `.sh` file can be deleted.

4. Load the oneAPI environment into the current terminal session:
   ```bash
   source /opt/intel/oneapi/setvars.sh
   ```

5. Verify the installation:
   ```bash
   vtune --version
   ```

**Option 2: Standalone VTune**

Installs only VTune (smaller download than the full oneAPI Toolkit).

1. Go to the [Intel VTune Profiler download page](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler-download.html?operatingsystem=linux&linux-install-type=offline)
   and copy the `wget` URL from the **Command Line Download** section. The commands below use the
   version this tutorial was tested with.

2. Download the installer into `~/Downloads`:
   ```bash
   cd ~/Downloads
   wget https://registrationcenter-download.intel.com/akdlm/IRC_NAS/378a1602-42a5-46eb-8a8b-8de2e183a3b1/intel-vtune-2026.6.0.144_offline.sh
   ```

3. Run the installation. The default directory is `/opt/intel/oneapi`:
   ```bash
   sudo sh ./intel-vtune-2026.6.0.144_offline.sh
   ```

4. Load the VTune environment into the current terminal session:
   ```bash
   source /opt/intel/oneapi/vtune/latest/env/vars.sh
   ```

5. Verify the installation:
   ```bash
   vtune --version
   ```

**Automatic Intel oneAPI Environment Setup**

`setvars.sh` only applies to the current terminal session. To load it automatically in every new
interactive terminal session, add it to `~/.bashrc`:
```bash
vi ~/.bashrc
```
Paste the following at the end of the file:
```bash
# Intel oneAPI environment
if [[ $- == *i* ]]; then
    source /opt/intel/oneapi/setvars.sh > /dev/null
fi
```
Save, then open a new terminal for the change to take effect.

### System Configuration for VTune

**1. Enable process tracing with ptrace**

Allows VTune to attach to running processes.
```bash
# Check the current value
sysctl kernel.yama.ptrace_scope

# If the output is 1 or 2, set it to 0 (until reboot)
sudo sysctl -w kernel.yama.ptrace_scope=0

# Optional: make it permanent
echo 'kernel.yama.ptrace_scope=0' | sudo tee -a /etc/sysctl.d/99-sysctl.conf
```

**2. Raise the file descriptor limit**

VTune opens many file descriptors (one per counter per CPU) during collection.
```bash
# Check the current value
ulimit -n
# 1024

# If the output is lower than 65536, raise it (current terminal only)
ulimit -n 65536

# Optional: make it permanent for all user sessions (requires logout/login or reboot)
echo 'DefaultLimitNOFILE=65536' | sudo tee -a /etc/systemd/user.conf
```

**3. Enable kernel symbol access**

Allows VTune to show kernel function names in profiles.
```bash
# Check the current value
sysctl kernel.kptr_restrict
# kernel.kptr_restrict = 1

# If the output is 1 or 2, set it to 0 (until reboot)
sudo sysctl -w kernel.kptr_restrict=0

# Optional: make it permanent
echo 'kernel.kptr_restrict=0' | sudo tee -a /etc/sysctl.d/99-sysctl.conf
```

**4. Enable performance event collection**

Allows VTune access to hardware performance counters without requiring root privileges.
```bash
# Check the current value
sysctl kernel.perf_event_paranoid

# If the output is higher than -1, set it to -1 (until reboot)
sudo sysctl -w kernel.perf_event_paranoid=-1

# Optional: make it permanent
echo 'kernel.perf_event_paranoid=-1' | sudo tee -a /etc/sysctl.d/99-sysctl.conf
```

**5. Disable watchdog timer**

Modern CPUs have only a few hardware performance-monitoring counters (PMCs) per core, often 4 to 8,
and VTune needs as many as possible. The NMI watchdog timer usually claims one of them.
```bash
# Check the current value
sysctl kernel.nmi_watchdog

# If the output is 1, set it to 0 (until reboot)
sudo sysctl -w kernel.nmi_watchdog=0

# Optional: make it permanent
echo 'kernel.nmi_watchdog=0' | sudo tee -a /etc/sysctl.d/99-sysctl.conf
```

**Verify configuration:**
```bash
vtune-self-checker.sh
```

**6. Advanced: VTune sampling driver**\
VTune has two ways to collect hardware event-based samples (EBS):

- **Driverless (perf) mode** - VTune drives the Linux `perf_event_open`
  interface. No kernel module required; it's governed by the
  `perf_event_paranoid` setting you configured above. This works out of the
  box but can't fully reach uncore events or some system-wide analyses.
- **Driver mode** - Intel's SEP kernel driver (`sep5`) talks to the PMU
  directly. Lower overhead, finer granularity, and required for advanced
  collection (uncore events, full Microarchitecture Exploration, etc.).

As of now, **perf mode is ready** thanks to the earlier steps - you can start
profiling immediately. But for full capabilities, set up **driver mode** below.

```bash
# Navigate to the driver source directory
cd /opt/intel/oneapi/vtune/latest/sepdk/src/

# Build the drivers
sudo ./build-driver

# Load the drivers
sudo ./insmod-sep -g vtune

# Verify drivers are loaded, you should see sep5
lsmod | grep sep

# Check driver permissions
ls -l /dev/sep*

# Add your user to vtune group. Requires re-login
sudo usermod -a -G vtune $USER
```

**Verify configuration:**
```bash
vtune-self-checker.sh
```


## 3. Building the Programs

### Quick Build
```bash
cd ~/vtune_tutorial
make all
```

### Manual Build
```bash
# Create build directory
mkdir -p build

# Compile naive version
gcc -O3 -g -fno-omit-frame-pointer -std=c17 src/matrix_naive.c -o build/matrix_naive

# Compile blocked version
gcc -O3 -g -fno-omit-frame-pointer -std=c17 src/matrix_blocked.c -o build/matrix_blocked

# Compile parallel version
gcc -O3 -g -fno-omit-frame-pointer -std=c17 -fopenmp src/matrix_parallel.c -o build/matrix_parallel
```

### Test the Programs
```bash
make test

# Or manually:
./build/matrix_naive 512
./build/matrix_blocked 512 64
./build/matrix_parallel 512 64 4
```

### Compilation Flags Explained
- `-O3`: Enable aggressive optimization.
- `-g`: Include debug symbols so vTune can map assembly back to C code.
- `-fno-omit-frame-pointer`: Keep the frame pointer register so VTune can reliably reconstruct call stack.
- `-std=c17`: Use C17 standard.
- `-fopenmp`: Enable OpenMP support (GCC). Links GCC's OpenMP runtime (`libgomp`).
- `-qopenmp`: Enable OpenMP support (Intel `icx`). Links Intel's OpenMP runtime (`libiomp5`).

## 4. Understanding the Implementations

### Naive Implementation

**Algorithm:**
```
for i = 0 to N-1:
    for j = 0 to N-1:
        for k = 0 to N-1:
            C[i][j] += A[i][k] * B[k][j]
```

**Performance Characteristics:**
- ❌ Poor cache locality (accesses B column-wise).
- ❌ High cache miss rate.
- ❌ Memory latency bottleneck.
- ✅ Simple to understand.

### Blocked Implementation

**Algorithm:**
```
for ii = 0 to N-1 step BLOCK_SIZE:
    for jj = 0 to N-1 step BLOCK_SIZE:
        for kk = 0 to N-1 step BLOCK_SIZE:
            for i = ii to min(ii+BLOCK_SIZE, N)-1:
                for j = jj to min(jj+BLOCK_SIZE, N)-1:
                    for k = kk to min(kk+BLOCK_SIZE, N)-1:
                        C[i][j] += A[i][k] * B[k][j]
```

**Performance Characteristics:**
- ✅ Better cache locality (processes small blocks that fit in L2 cache).
- ✅ Reduced cache misses.
- ✅ Each cache line of B is reused before it is evicted.
- ⚠️ Optimal block size depends on cache size.

### Parallel Blocked Implementation

**Algorithm:**
- Same as blocked but with OpenMP parallelization
- `#pragma omp parallel for` distributes blocks across threads

```
#pragma omp parallel for schedule(dynamic)
for ii = 0 to N-1 step BLOCK_SIZE:
    for jj = 0 to N-1 step BLOCK_SIZE:
        for kk = 0 to N-1 step BLOCK_SIZE:
            for i = ii to min(ii+BLOCK_SIZE, N)-1:
                for j = jj to min(jj+BLOCK_SIZE, N)-1:
                    for k = kk to min(kk+BLOCK_SIZE, N)-1:
                        C[i][j] += A[i][k] * B[k][j]
```

**Performance Characteristics:**
- ✅ Exploits multi-core processors
- ✅ Better cache locality from blocking
- ✅ Scalable performance
- ⚠️ Requires thread management overhead

## 5. VTune Profiling Workflow

### Basic Workflow

```
1. Compile with debug symbols (-g flag)
2. Run VTune collection
3. Analyze results in VTune GUI or command line
4. Identify bottlenecks
5. Optimize code
6. Re-profile and compare
```

### VTune Command Structure

```bash
vtune -collect <analysis-type> \
      -result-dir <output-directory> \
      [options] \
      -- <your-application> [app-args]
```

## 6. Analysis Types

### 1. Hotspots Analysis
**Purpose:** Identify CPU-intensive functions and code regions

**Use When:**
- Starting performance analysis
- Finding where program spends most time
- Comparing execution time across functions

**Metrics:**
- CPU Time
- Function call counts
- Time per function

**Command:**
```bash
vtune -collect hotspots -result-dir results/hotspots -- ./build/matrix_naive 1024
```

### 2. Memory Access Analysis
**Purpose:** Analyze memory access patterns and cache behavior

**Use When:**
- Investigating cache misses
- Understanding memory bandwidth utilization
- Optimizing data structures

**Metrics:**
- L1/L2/L3 cache hit rates
- Memory bandwidth
- DRAM accesses
- Average latency

**Command:**
```bash
vtune -collect memory-access -result-dir results/memory -- ./build/matrix_naive 1024
```

### 3. Threading Analysis
**Purpose:** Analyze parallel program behavior and thread utilization

**Use When:**
- Profiling multi-threaded applications
- Identifying load imbalance
- Detecting synchronization issues

**Metrics:**
- Thread concurrency
- Wait time
- Spin time
- Effective CPU utilization

**Command:**
```bash
vtune -collect threading -result-dir results/threading -- ./build/matrix_parallel 1024 64 4
```

### 4. Microarchitecture Exploration
**Purpose:** Deep dive into CPU microarchitecture bottlenecks

**Use When:**
- Need detailed hardware performance counters
- Investigating pipeline stalls
- Advanced optimization

**Metrics:**
- Instructions per cycle (IPC)
- Branch mispredictions
- Pipeline stalls
- Port utilization

**Command:**
```bash
vtune -collect uarch-exploration -result-dir results/uarch -- ./build/matrix_blocked 1024 64
```

## 7. Step-by-Step Tutorial

### Part 1: Profile Naive Implementation

#### Step 1: Run Hotspots Analysis

```bash
# Profile the naive implementation
vtune -collect hotspots \
      -result-dir results/naive_hotspots \
      -- ./build/matrix_naive 1024

# View summary in terminal
vtune -report summary -result-dir results/naive_hotspots

# View detailed hotspots report
vtune -report hotspots -result-dir results/naive_hotspots

# Open in GUI (recommended)
vtune-gui results/naive_hotspots
```

**What to Look For:**
- Time spent in `matrix_multiply_naive` function
- Time spent in individual loops

#### Step 2: Run Memory Access Analysis

```bash
vtune -collect memory-access \
      -result-dir results/naive_memory \
      -- ./build/matrix_naive 1024

# Open in GUI
vtune-gui results/naive_memory
```

**What to Look For:**
- How often was the CPU stalled on each of L1/L2/L3 Cache or DRAM
- On CPUs with heterogeneous architecture these metrics are per type of Core
- Number of Loads and Stores
- Latency Histogram

### Part 2: Profile Blocked Implementation

#### Step 1: Run Hotspots Analysis

```bash
vtune -collect hotspots \
      -result-dir results/blocked_hotspots \
      -- ./build/matrix_blocked 1024 64

vtune-gui results/blocked_hotspots
```

**Compare with Naive:**
- Total execution time should be lower

#### Step 2: Run Memory Access Analysis

```bash
vtune -collect memory-access \
      -result-dir results/blocked_memory \
      -- ./build/matrix_blocked 1024 64

vtune-gui results/blocked_memory

# You can also compare results. Vtune will calculate naive_memory - blocked_memory metrics
vtune-gui results/naive_memory/ results/blocked_memory/
```

**What to Look For:**
- Check memory bound metrics. Lower percentages for memory stalls
- Lower Average Latency (cycles)

#### Step 3: Experiment with Block Sizes

```bash
# Try different block sizes
for BS in 16 32 64 128 256; do
    vtune -collect hotspots \
          -result-dir results/blocked_bs${BS} \
          -- ./build/matrix_blocked 1024 $BS
done

# Compare results
vtune -report summary -result-dir results/blocked_bs16
vtune -report summary -result-dir results/blocked_bs64
vtune -report summary -result-dir results/blocked_bs128
```

### Part 3: Profile Parallel Implementation

#### Step 1: Run Hotspots Analysis

```bash
# Profile with different thread counts
for T in 1 2 4 8; do
    vtune -collect hotspots \
          -result-dir results/parallel_t${T}_hotspots \
          -- ./build/matrix_parallel 1024 64 $T
done
```

#### Step 2: Run Threading Analysis

```bash
vtune -collect threading \
      -result-dir results/parallel_threading \
      -- ./build/matrix_parallel 1024 64 4

vtune-gui results/parallel_threading
```

**What to Look For:**
- Effective CPU Utilization
- Thread utilization timeline

#### Step 3: Run Memory Access Analysis

```bash
vtune -collect memory-access \
      -result-dir results/parallel_memory \
      -- ./build/matrix_parallel 1024 64 4

vtune-gui results/parallel_memory
```

**What to Look For:**
- In Bottom-up analysis window, you can select the Grouping: Function/Thread/Logical Core/Call Stack and here you can observe on which physical core is each thread spending time.


### Part 4: Compare All Implementations

Use the automated script:

```bash
./scripts/profile_all.sh
```

This will generate all profiles for easy comparison.

## 8. Interpreting Results

### VTune GUI Overview

When you open VTune GUI (`vtune-gui results/your_result`), you'll see:

1. **Summary Tab**
   - Elapsed time
   - Top hotspots
   - Key metrics

2. **Bottom-up Tab**
   - Function list sorted by CPU time
   - Call stacks
   - Source code view

3. **Top-down Tree**
   - Call hierarchy
   - Time spent in each function and its callees

4. **Caller/Callee**
   - Who calls this function
   - What this function calls

## 9. Advanced Topics

### 1. Comparing Multiple Results

```bash
# Generate comparison report
vtune -report summary -result-dir results/naive_hotspots -format csv > naive.csv
vtune -report summary -result-dir results/blocked_hotspots -format csv > blocked.csv
vtune -report summary -result-dir results/parallel_hotspots -format csv > parallel.csv

# Or use GUI comparison feature
vtune-gui results/naive_hotspots results/blocked_hotspots results/parallel_hotspots
```

### 2. Source Code Analysis

In VTune GUI:
1. Click on a function in Bottom-up view
2. Double-click to see source code
3. View line-by-line performance data
4. Compare C code to Assembly code

### 3. Analyzing Different Matrix Sizes

```bash
for SIZE in 256 512 1024 2048; do
    echo "Profiling size: $SIZE"
    vtune -collect hotspots \
          -result-dir results/naive_${SIZE} \
          -- ./build/matrix_naive $SIZE
done

# Compare performance scaling
for SIZE in 256 512 1024 2048; do
    echo "=== Size: $SIZE ==="
    vtune -report summary -result-dir results/naive_${SIZE} | grep "Time elapsed:"
done
```

### 4. Finding Optimal Block Size

```bash
#!/bin/bash
echo "Block Size, Elapsed Time, GFLOPS" > block_size_analysis.csv

for BS in 8 16 24 32 48 64 96 128 192 256; do
    vtune -collect hotspots \
          -result-dir results/bs_test_${BS} \
          -- ./build/matrix_blocked 1024 $BS 2>&1 | \
          grep -E "Time elapsed|Performance" >> block_size_analysis.csv
done
```

### 5. Profiling with Different Optimization Levels

Rebuild with different optimization flags and compare:

```bash
# -O0 (no optimization)
gcc -O0 -g -std=c17 src/matrix_blocked.c -o build/matrix_blocked_O0

# -O2 (moderate optimization)
gcc -O2 -g -std=c17 src/matrix_blocked.c -o build/matrix_blocked_O2

# -O3 (aggressive optimization)
gcc -O3 -g -std=c17 src/matrix_blocked.c -o build/matrix_blocked_O3

# Profile each
for OPT in O0 O2 O3; do
    vtune -collect hotspots \
          -result-dir results/blocked_${OPT} \
          -- ./build/matrix_blocked_${OPT} 1024 64
done
```

## 10. Quick Reference

### Common Commands

```bash
# Build everything
make all

# Full automated profiling
./scripts/profile_all.sh

# View results
vtune-gui results/

# Generate text report
vtune -report summary -result-dir results/naive_hotspots
```

## 11. Next Steps

1. **Experiment**: Try different matrix sizes and block sizes
2. **Optimize**: Use insights from VTune to improve code
3. **Compare**: Profile before and after each optimization
4. **Learn**: Study VTune documentation for advanced features
5. **Apply**: Use these techniques on your own applications

## 12. Additional Resources

- [Intel 64 and IA-32 Architectures Software Developer's Manual Combined Volumes](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [Intel VTune Profiler Documentation](https://www.intel.com/content/www/us/en/develop/documentation/vtune-help/top.html)
- [VTune Cookbook](https://www.intel.com/content/www/us/en/develop/documentation/vtune-cookbook/top.html)
- [Performance Analysis Guide for Intel Core Processors](https://www.intel.com/content/www/us/en/develop/documentation/vtune-help/top/analyze-performance.html)
