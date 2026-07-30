<!-- 
--------------------------------
	TITLE
--------------------------------
 -->
<h1 align="center">
	Integration of an optimized hardware accelerator into SoC FPGA for RISC-V vector extensions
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

# Introduction
This project focuses on the computational simulation of physical phenomena—such as structural deformation—using the _Finite Element Method_ (FEM). To address this challenge, it proposes leveraging the RISC-V architecture, with a primary focus on its **vector** extension (RVV), while exploring a possible pathway for hardware prototyping on an FPGA.


<!-- 
--------------------------------
	PROJECT FOLDER STRUCTURE
--------------------------------
 -->
# :open_file_folder: Project folder structure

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

<!-- 
--------------------------------
	LICENSE
--------------------------------
 -->
# :page_facing_up: License

The content of this project itself is licensed under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), although the [LaTeX Project Public License](https://git.iuma.ulpgc.es:8300/jlviera/tfg/-/blob/main/docs/LICENSE) is applied for LaTeX source code.
