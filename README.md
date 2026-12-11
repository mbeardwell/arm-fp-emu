# Faster Dynamically Instrumented Programs

_A look at floating-point emulation in ARM Linux_

This is the final submission of my third-year university project at King's College London. The goal was to investigate a way of speeding up emulation of FP instructions on some ARM chips. Those chips relied on the OS kernel to emulate those instructions as they didn't support them. 

[Download the report](https://raw.githubusercontent.com/mbeardwell/arm-fp-emu/main/docs/1681382_report.pdf) 

## Abstract

This project borrows existing dynamic program instrumentation techniques to propose a faster method of emulating floating-point instructions on Unix-like operating systems than what is provided by the kernel. The proposed method replaces floating-point instructions with branches that indirectly lead to emulation code resident in the same process’ memory. This prevents some execution flow switching into kernel code to run the kernel’s floating-point instruction emulator which theoretically reduces overhead for every instruction emulated.

## Video Walkthrough

This video provides a step-by-step demonstration of how my floating-point emulation program works using the GNU Debugger (GDB). It walks through a test binary, showing how floating-point instructions are replaced with branches to trampoline code that redirects execution to an emulation routine.

This video was submitted alongside the report for the assignment.

[Watch on YouTube](https://youtu.be/_kRSL5yiPrg)

## Building and Testing

See [docs/building.md](docs/building.md).

* * *
