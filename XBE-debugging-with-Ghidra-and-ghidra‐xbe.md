
# Setup
1. Install Ghidra
1. [Install ghidra-xbe](https://github.com/XboxDev/ghidra-xbe)

## Fixing the Gdb launcher to patch the compiler/ABI

1. Find your Ghidra install directory and edit for `Ghidra/Debug/Debugger-agent-gdb/pypkg/src/ghidragdb/arch.py`
1. In the `compute_ghidra_compiler` method, change the default return value at the end of the function to `windows`. This will allow Ghidra to get past the `ghidra.program.model.lang.CompilerSpecNotFoundException: Compiler Spec not found for 'x86:LE:32:default/default'` error.


