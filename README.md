# 6502 Emulator

An emulator for the [Ricoh 2A03](https://en.wikipedia.org/wiki/Ricoh_2A03) microprocessor used in the [Nintendo Entertainment System](https://en.wikipedia.org/wiki/Nintendo_Entertainment_System).

At its core, the 2A03 is a derivative of the [MOS Technology 6502](https://en.wikipedia.org/wiki/MOS_Technology_6502) which disables binary-coded decimal mode. While there are some other differences, this emulator focuses on the CPU only.

Note that this C rewrite corrects some inaccuracies present in the [old Zig version](https://github.com/Oppenjaimer/6502-emulator/tree/legacy-zig). It also features a bus both the CPU and the RAM are connected to, as this was supposed to grow into a full-blown NES emulator.

## References

- [6502 Reference](https://6502.org/users/obelisk/6502/reference.html)
- [R650X and R651X Microprocessors Datasheet](https://6502.org/documents/datasheets/rockwell/rockwell_r650x_r651x.pdf)
- [NESdev Wiki](https://www.nesdev.org/wiki/Nesdev_Wiki)
