<!-- 
--------------------------------
	TITLE
--------------------------------
 -->
<h1 align="center">
	Integration of an optimized hardware accelerator into SoC FPGA for RISC-V vector extension
</h1>

<!-- 
--------------------------------
	BADGES
--------------------------------
 -->
<div>
	<picture>
        <picture>
        	<img src="https://img.shields.io/badge/Status-Completed-5cb85c?style=flat-square&logo=ticktick&logoColor=ffffff">
		</picture>
		<a href="https://codeberg.org/jorgeloopzz/tfg">
			<img src="https://img.shields.io/badge/IUMA_/_ULPGC-0066A1?style=flat-square&logo=googlescholar&logoColor=ffffff">
		</a>
		<a href="https://codeberg.org/jorgeloopzz/tfg">
			<img src="https://img.shields.io/badge/Mirror-144B49?style=flat-square&logo=codeberg&logoColor=ffffff">
		</a>
	</picture>
</div>

&nbsp;

- *Degree*: BSc. in Telecommunications Engineering
- *University*: Universidad de Las Palmas de Gran Canaria
- *Author*: Jorge López Viera ([jlviera@iuma.ulpgc.es](mailto:jlviera@iuma.ulpgc.es))
- *Supervisors*:
  - Dr. Pedro Pérez Carballo ([carballo@iuma.ulpgc.es](mailto:carballo@iuma.ulpgc.es))
  - René Rodríguez Paredes ([rrparedes@iuma.ulpgc.es](mailto:carballo@iuma.ulpgc.es))

# Table of contents
- [Table of contents](#table-of-contents)
- [Introduction](#introduction)
- [Project folder structure](#project-folder-structure)
- [Objectives](#objectives)
- [Finite Element Method](#finite-element-method)
- [RISC-V architecture](#risc-v-architecture)
	- [RVV](#rvv)
- [Methodology](#methodology)
	- [FEM library](#fem-library)
	- [Tools](#tools)
	- [Cross-compilation to RVV](#cross-compilation-to-rvv)
- [Simulation](#simulation)
	- [RAVE](#rave)
	- [gem5](#gem5)
- [Hardware route](#hardware-route)
	- [Cheshire](#cheshire)
	- [Ara](#ara)
	- [FPGA implementation](#fpga-implementation)
- [Conclusions](#conclusions)
- [License](#license)
- [Documentation](#documentation)

# Introduction
This project focuses on the computational simulation of physical phenomena—such as structural deformation—using the _Finite Element Method_ (FEM). To address this challenge, it proposes leveraging the RISC-V architecture, with a primary focus on its **vector** extension (RVV), while exploring a possible pathway for hardware prototyping on an FPGA.


<!-- 
--------------------------------
	PROJECT FOLDER STRUCTURE
--------------------------------
 -->
# Project folder structure

```text
tfg							- Project home folder
│
├── docs					- Documentation
│   ├── bibliographies		- References
│   ├── chapters			- LaTeX sources for the thesis' report
│   ├── images				- Figures
│   └── lib					- LaTeX extra modules
│
└── src						- For testing with RISC-V assembly
```

<!-- 
--------------------------------
	  PROJECT'S OBJECTIVES
--------------------------------
 -->
# Objectives
- **O1.** Analyze the RISC-V architecture and its capability to extend the instruction set, tailoring it to the specific domain problem. Special attention is given to vector extensions and their programming model.
- **O2.** Transform representative algorithms of the problem into the vector programming model, serving as a functional and performance baseline.
- **O3.** Implement a RISC-V-based hardware platform incorporating a vector hardware accelerator as an IP (*Intellectual Property*) core.
- **O4.** Integrate the application into the platform, optimizing the hardware/software communication.
- **O5.** Functionally validate the complete system, providing metrics for performance, area utilization, and energy consumption.
- **O6.** Document the design process and results, preparing the final Bachelor's Thesis report and presentation for defense.

<!-- 
--------------------------------
	 FINITE ELEMENT METHOD
--------------------------------
 -->
# Finite Element Method
The FEM is a numerical method applied to analyze an object deformation under applied forces in order to evaluate key physical variables such as the *stress*, *strain* or *displacement*. The work's interest on this field comes motivated by its connection with the [OASIS-HARMONIE](https://accedacris.ulpgc.es/cris/project/pj02841/informacionnew.html) project, which aims to model brain deformation when cranial pressure is relieved during surgical procedures.

Calculating the deformation of an object, such as a beam, is mathematically complex due to its continuous domain and geometry. However, we can split the beam into smaller, manageable subregions with simpler geometries. This process is known as domain discretization.

<div style="display: flex; justify-content: center;">
	<figure>
		<img src="docs/images/viga-no_discretizada.png">
		<figcaption align="center">
			Continuous beam
		</figcaption>
	</figure>
	<figure>
		<img src="docs/images/viga-discretizada.png">
		<figcaption align="center">
			Discretized beam
		</figcaption>
	</figure>
</div>

Hence, FEM breaks down a complex problem into a collection of smaller, simpler subproblems.

Mathematically, the formulation relies on *Hooke's Law*, where the vector of applied forces is equal to the stiffness matrix multiplied by the vector of unknown displacements:

> [!NOTE]
> The stiffness matrix represents the structural resistance of an object against deformation when external forces are applied.

$$\begin{Bmatrix} f_{x1} \\ f_{y1} \\ m_1 \\ f_{x2} \\ f_{y2} \\ m_2 \end{Bmatrix} = \begin{bmatrix} k_{11} & k_{12} & k_{13} & k_{14} & k_{15} & k_{16} \\ k_{21} & k_{22} & k_{23} & k_{24} & k_{25} & k_{26} \\ k_{31} & k_{32} & k_{33} & k_{34} & k_{35} & k_{36} \\ k_{41} & k_{42} & k_{43} & k_{44} & k_{45} & k_{46} \\ k_{51} & k_{52} & k_{53} & k_{54} & k_{55} & k_{56} \\ k_{61} & k_{62} & k_{63} & k_{64} & k_{65} & k_{66} \end{bmatrix} \begin{Bmatrix} u_1 \\ v_1 \\ \theta_1 \\ u_2 \\ v_2 \\ \theta_2 \end{Bmatrix}$$

Then, we can conclude that the FEM depends intensively on matrix operations.

<!-- 
--------------------------------
	   RISC-V ARCHITECTURE
--------------------------------
 -->
# RISC-V architecture
RISC-V is an open and modular architecture. Instead of following the standard way of developing _Instruction Set Architectures_ (ISAs), where the features of the architecture are added incrementally, RISC-V relies on a small base instruction set that can be tailored using optional features, also known as **extensions**. These extensions are denoted by letters:

- **RV32I**: the base extension for integer operations.
- **RV32G**: gathers a group of extensions for basic *Central Processing Unit* (CPU) operations: extension **I**, extension **M** (multiplication), extension **A** (atomic), **F** (single-precision-floating-point) and **D** (double-precision-floating-point).
- **RV32V**: the *vector* extension, which implements the *Single Instruction, Multiple Data* (SIMD) paradigm.

Note that for the ISAs detailed above, a 32-bit register width is used, which can be extended to 64 or 128 bits. This parameter is referred to as *XLEN* in the RISC-V specification.

## RVV
As previously discussed, FEM computations rely heavily on matrix operations that are ideal for vector parallelism. RISC-V enables the SIMD paradigm through its vector registers—which, unlike scalar registers, can hold multiple values at once—and they are characterized by the following parameters:

- **VLEN**: the vector registers *length* in bits.
- **ELEN**: *maximum* size, also in bits, of a single element within a vector register.
- **SEW**: stands for (*Selected Element Width*). The *actual* size, in bits, selected for each data element during vector operations.
- **LMUL**: RVV adds 32 registers (v0 through v31) to the ISA implemented, which can be dynamically grouped during runtime to act as a single register. An example is illustrated on the figure next to this list items.
- **VL**: the actual number of elements that are going to be processed by a vector instruction.

<figure>
	<img src="docs/images/vect_conf.png">
	<figcaption align="center">
		Vector registers configuration possibilities
	</figcaption>
</figure>

This configuration is applied by executing the *vsetvl* instruction, specifying the last three parameters listed above, as well as other additional arguments:

```assembly
# rd -> register where VL value is going to be saved
# rs1 -> register specifying the number of elements we want to work with
# t{a}{u} -> behavior applied to the data which is not computed, also known as tail elements
# m{a}{u} -> same as t{a}{u}, but for masking operations
vsetvl rd, rs1, SEW, LMUL, t{a}{u}, m{a}{u}
```

# Methodology
The next graph shows the development methodology followed to achieve the objectives proposed for this project.

<figure>
	<img src="docs/images/methodology-flowchart.png">
</figure>

## FEM library
There are several *free* and *open-source* FEM software implementations available to evaluate performance in different contexts such as *High-Performance Computing* (HPC). Among the different options, three libraries were evaluated:

- [FreeFEM](https://freefem.org/): featuring its own *Domain Specific Language* (DSL), it supports 2D and 3D dimensional simulations, mainly aimed at physics and mathematics problems.
- [Sparselizard](https://orbi.uliege.be/handle/2268/216780): written entirely in C++, also capable of performing multi-domain simulations (1D, 2D and 3D) with high precision, Sparselizard solves partial differential equations for different object geometries.
- [MFEM](https://mfem.org/): it's an open-source toolbox, which splits the **mesh**, the fem **space** and the linear algebra solvers, as illustrated on the figure below. MFEM provides a wide range of scientific examples, such as linear elasticity problems, that can be executed on diverse hardware platforms.

<figure>
	<img src="docs/images/mfems_architecture.jpg">
</figure>

Unlike the other libraries discussed earlier, MFEM does not rely on third-party libraries in order to be built, significantly simplifying the cross-compilation. As it's fully written in C++, as well as *FreeFEM* and *Sparselizard*, it integrates seamlessly with RISC-V toolchains. Another criterion considered is the availability of [examples](https://mfem.org/examples) MFEM provides to evaluate the library in realistic application scenarios.

## Tools
The next table gathers the different tools used throughout the project:

<div align="center">

| **Toolchains** | **OS with RISC-V support** | **Emulators and simulators** |  **Others**  |
|------------|------------------------|--------------------------|----------|
| Binutils   | Linux                  | Spike                    | OpenOCD  |
| GlibC      | FreeBSD                | Creator                  | Valgrind |
| GCC        | OpenBSD                | Ripes                    | U-Boot   |
| GNU GDB    |                        | QEMU                     |          |
| LLVM       |                        | gem5                     |          |

</div>

## Cross-compilation to RVV
This process is already described on [this](https://git.iuma.ulpgc.es:8300/jlviera/fem-algorithm-riscv) repository. To sum up:

1. Obtain RISC-V's toolchains and ensure you have the compilers on your `PATH`.
2. Get *MFEM* source code:

```bash
git clone --depth=1 --branch v4.9 https://github.com/mfem/mfem.git

cd mfem
```

3. Configure the compilation and build:

```bash
make config CXX=riscv64-unknown-linux-gnu-g++ CXXFLAGS="-O3 -march=rv64gcv -mabi=lp64d"

make -j$(nproc)
```

4. Once generated, we are able to compile one of the examples MFEM provides by running `make ex$` where `$` is the number of the example. Actually the next command is executed:

```bash
riscv64-unknown-linux-gnu-g++ -O3 -march=rv64gcv -mabi=lp64d -I.. ex2.cpp –o ex2 -L.. -lmfem -lrt -static
```

Note that we have compiled the example number 2. We can verify the RVV usage by running:

```bash
riscv64-unknown-linux-gnu-objdump -d $EXAMPLE | grep -E 'vset'
```

<!-- 
--------------------------------
		   SIMULATION
--------------------------------
 -->
# Simulation
To take a first look at the MFEM library built for RVV we used QEMU (*Quick Emulator*). Since we compiled the second example *statically*, we can run QEMU in *user space* mode, thus, we do not need to specify the `sysroot` folder, which contains the Linux system libraries:

```bash
# /path/to/mfem/examples
qemu-riscv64 ./ex2
```

By running the above command, we get the next output:

```text
Number of finite element unknowns: 4386
Assembling: r.h.s. ... matrix ... done.
Size of linear system: 4386
	Iteration : 0 (B r, r) = 3.24161e-06
	Iteration : 1 (B r, r) = 2.11966e-06
	Iteration : 2 (B r, r) = 1.92232e-06
	Iteration : 3 (B r, r) = 3.10704e-06
	...
	Iteration : 268 (B r, r) = 1.8739e-14
Average reduction factor = 0.965229
```

From this result, we can observe how many *unknowns* the problem has, as well as the number of *iterations* required in order to complete the algorithm. The values illustrated at each iteration represent the residual error (the difference between the current estimate and the true solution). Once this number approaches to **zero**, the problem completes the execution.

Having reached this point, we tried to obtain some performance metrics about the execution analyzed before. Although QEMU is useful to verify functional correctness, it is not meaningful for performance analysis, specially wen it comes to vector architecture (see [issue](https://github.com/riscv-collab/riscv-gnu-toolchain/issues/1860#issuecomment-4420139527) discussion). However, it can be complemented with extensions such as RAVE (*RISC-V Analyzer of Vector Executions*).

## RAVE
[RAVE](https://repo.hca.bsc.es/gitlab/pvizcaino/rave) is a QEMU plugin developed by the BSC (*Barcelona Supercomputing Center*) to analyze the execution of RISC-V binaries compiled with vector extension support. We have studied four use cases:

- *No* RVV implemented
- RVV implemented with `VLEN = 128` bits
- RVV implemented with `VLEN = 2,048` bits
- RVV implemented with `VLEN = 16,384` bits

The results for each case are summarized in the table below. They show a significant improvement in terms of the number of instructions needed by the processor to complete the algorithm, decreasing by **82.24%** with `VLEN = 2,048` compared with the non-vectorized execution.

<div align="center">

| **VLEN (bits)** | **Instruction count**	  | **Reduction (%)** |
|------------:|----------------------:|--------------:|
| No RVV	  | 2,263,700,000		  | -			  |
| 128 		  | 752,410,000			  | 66.76		  |
| 2,048		  | 402,380,000			  | 82.24		  |
| 16,384	  | 400,380,000			  | 82.31		  |

</div>

However, it is also noticeable that the improvement does not grow indefinitely; increasing `VLEN` is increased, does not necessarily lead to a continuous drop in instruction count. This is linked with the *Amdahl's Law*; once the maximum data parallelism of the workload is fully exploited, further increasing the vector register length provides diminishing returns. A visual approach is shown in the next figure:

<figure>
	<img src="docs/images/long_vectors_datos-no_text.png">
</figure>

Furthermore, from the results obtained by RAVE, we can conclude that not every part of the code is vectorizable, thus, the scalar portion still dominates the runtime:

<figure>
	<img src="docs/images/rave_desglose_instrucciones.png">
</figure>

With these first measurements, we are still able to keep studying vector performance by using more suitable simulators when it comes to obtain architecture level metrics.

## gem5
[gem5](https://www.gem5.org/) *is a modular platform for computer-system architecture research, encompassing system-level architecture as well as processor microarchitecture*. It makes it enables modeling hardware platforms by instantiating basic system components such as the CPU, memory model, cache levels and more. The core model implemented in this work can be found [here](https://git.iuma.ulpgc.es:8300/jlviera/fem-algorithm-riscv/-/blob/main/model.py).

<figure>
	<img src="docs/images/gem5_arch_config.png">
	<figcaption align="center">
		gem5 architecture. In red, components modified by our platform
	</figcaption>
</figure>

We have evaluated more variables, specifically the CPI (*Cycles Per Instruction*), IPC (*Instructions Per Cycle*) and the execution time (or latency), under the same situations tested with RAVE.

<div align="center">

| **VLEN (bits)** | **CPI**  | **IPC**  | **Latency (s)** | **Instruction count** |
|------------:|-----:|-----:|------------:|------------------:|
| 0			  | 1.18 | 0.85 | 2.67 		  | 2,265,787,012	  |
| 128 		  | 1.42 | 0.71 | 1.06 		  | 750,677,182 	  |
| 512 		  | 1.40 | 0.71 | 0.66 		  | 472,244,887 	  |
| 1024 		  | 1.34 | 0.74 | 0.54 		  | 402,915,644 	  |
| 2048 		  | 1.35 | 0.74 | 0.54 		  | 400,637,554 	  |
| 4096 		  | 1.36 | 0.74 | 0.54 		  | 399,476,012 	  |

</div>

With gem5, we observe a very similar trend as RAVE. On one hand, we confirm the high reduction in instructions executed as we increase `VLEN` as well as its saturation at a certain point; in addition, this behaviour leads to less execution time. On the other hand, in terms of CPI/IPC, the results summarized in the table above show a degradation. This occurs because vector instructions are more difficult to execute and impose higher demands on memory access and pipeline resources.

# Hardware route
Once we have verified the performance associated to the usage of RISC-V vector extensions, now we propose a posible hardware implementation under FPGA (*Field-Programmable Gate Array*), specifically, the *VCU128* (AMD Virtex™ UltraScale+™).

## Cheshire

<figure>
	<img src="docs/images/cheshire_ara_diagram.png">
	<figcaption align="center">
		Cheshire diagram
	</figcaption>
</figure>

We selected *Cheshire*, an open source project developed by the [PULP](https://pulp-platform.org/index.html) platform. *Cheshire* functions as a complete SoC (*System-On-Chip*) by incorporating several components such as a DMA (*Direct Memory Access*) module, various standard peripherals (AXI, USB, JTAG...) and the 64-bit [CVA6](https://github.com/openhwgroup/cva6) RISC-V core, which is coupled with the [Ara](https://github.com/pulp-platform/ara) hardware accelerator.

## Ara
Ara itself is an accelerator that enables support for vector instructions execution. The picture below illustrates the layout along with CVA6, featuring different parts from each one:

- *CVA6*: it is a `RV64GC` RISC-V *OpenHW* processor capable of running Linux through 6 pipeline stages.
- *VLSU*: stands for *Vector Load-Store Unit* to operate with memory.
- *Dispatcher*: distinguish between *vector* and *scalar* instructions. The Ara's dispatcher decodes the vector instructions sent by CVA6.
- *Lanes*: likely, the most significant part of this core, since they provide the components to process vector instructions. In addition, these lanes have access to the VRF (*Vector Register File*).

<figure>
	<img src="docs/images/ara.png">
	<figcaption align="center">
		Ara core architecture
	</figcaption>
</figure>

## FPGA implementation
To implement this platform, Cheshire with CVA6 coupled with Ara, on FPGA, we have to follow the next steps.

1. Install all dependencies needed (see [Requirements](https://github.com/jorgeloopzz/ara/tree/cheshire/ara/cheshire#requirements) section).
2. Clone the Cheshire's repository with the CVA6+Ara integrated:

```bash
git clone --branch=mp/ara-pulp-v2 https://github.com/pulp-platform/cheshire.git
cd cheshire
git checkout ${COMMIT}
bender checkout
ARA_ROOT=$(bender path ara)
cd ${ARA_ROOT}
```

> [!WARNING]
> Ensure that your `$PATH` variable includes ONLY those binaries listed above as well as default system's binaries. Your `$PATH` should look something like follows:
> `/path/to/RISCV>=11.2.0:/path/to/bender:/path/to/cmake>= 3.24.0/:/path/to/python>= 3.11:/bin:/usr/bin:etc`

3. Compile a reference application that can be executed on the generated platform. `fmatmul` is a kernel application with heavily matrix operations:

```bash
cd ${ARA_ROOT}/cheshire/sw

# Choose a kernel from the apps directory
kernel=fmatmul
make ${kernel}-linux
```

4. Generate the Linux image (containing all the RVV kernels previously built)

```bash
# Generate the Linux img
cd ${ARA_ROOT}/cheshire/sw
make linux-img

# Generate Cheshire's Linux img
export VIVADO="/path/to/Vivado/20XX.X/bin/vivado"

cd ${ARA_ROOT}/cheshire
make ara-chs-image BOARD=vcu128
```

5. Generate the FPGA bitstream with Vivado:

```bash
cd ${ARA_ROOT}/cheshire
make ara-chs-xilinx BOARD=vcu128
```

After having completed the implementation, we obtained the next metrics in terms of FPGA resources usage:

<div align="center">

| **Component** |            **LUTs** |       **Registers** |       **BRAM** |         **DSP** |
|----------:|----------------:|----------------:|-----------:|------------:|
|       Ara | 135,341 (41.6%) |  39,110 (22.3%) | 32 (24.2%) | 101 (77.1%) |
|      CVA6 |  47,089 (22.3%) |  23,718 (13.5%) | 60 (45.5%) |  27 (20.6%) |
|    Others | 142,521 (43.9%) | 112,945 (64.3%) | 40 (30.3%) |    3 (2.3%) |
|     Total |         324,951 |         175,773 |        132 |         131 |

</div>

To get an idea of the occupied area we have the following layout:

<figure>
	<img src="docs/images/cheshire_layout.png">
</figure>

<!-- 
--------------------------------
		   CONCLUSION
--------------------------------
 -->
# Conclusions
We have developed an end-to-end workflow that allows us to evaluate RVV applied to the Finite Element Method, demonstrating significant performance gains as `VLEN` increases. Nevertheless, performance does not scale indefinitely: execution improvements eventually plateau due to architectural and algorithmic limits. To validate this hypothesis, we leveraged cycle-accurate and trace-based simulation tools for precise metric collection. Finally, we proposed a viable hardware platform incorporating vector extension support to deploy and assess the application in a real environment.

<!-- 
--------------------------------
	LICENSE
--------------------------------
 -->
# License

The content of this project itself is licensed under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), although the [LaTeX Project Public License](https://git.iuma.ulpgc.es:8300/jlviera/tfg/-/blob/main/docs/LICENSE) is applied for LaTeX source code.

<!-- 
--------------------------------
	DOCUMENTATION
--------------------------------
 -->
# Documentation
The next link walks you to the project's report, poster and presentation: https://nimbus.iuma.ulpgc.es/s/NeDGpRw4AmM7iad
