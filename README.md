# Hi, I'm Yiğiter

I'm self-taught in digital design and reverse engineering. I work with Verilog and FPGA tools, and I use objdump to read raw assembly. I'm interested in embedded systems, hardware security, and cryptography.

## Verilog

- [UART TX/RX](https://github.com/QuasarCrypt/uart-verilog): 8N1 serial link with bit-by-bit timing checks, loopback, and framing-error tests.
- [Four-stage ALU](https://github.com/QuasarCrypt/alu-pipeline-4stage): 32-bit arithmetic and logic with self-checking tests for flags, pipeline timing, and reset.
- [Synchronous FIFO](https://github.com/QuasarCrypt/sync-fifo): ready/valid flow control, tested at depths 1, 3, and 8.

These small examples were prepared with AI assistance and verified in simulation.

## Reverse engineering

[Crackme writeups](https://github.com/QuasarCrypt/crackme-writeups) has the full collection.

- [Kronos Vault v5.0](https://github.com/QuasarCrypt/crackme-writeups/tree/main/kronos-vault-v5): static analysis of a virtualized serial checker.
- [FalseCalm](https://github.com/QuasarCrypt/crackme-writeups/tree/main/falsecalm): translating an x86 verifier into equations modulo 17.
- [MONOCHROME](https://github.com/QuasarCrypt/crackme-writeups/tree/main/monochrome-gb): reversing a Game Boy ROM's digit transform.
- [Coffee Maze](https://github.com/QuasarCrypt/crackme-writeups/tree/main/coffee-maze): independently checking the vault result from a published solution.

The writeups distinguish the analysis performed with Neutron from published results.
