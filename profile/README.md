# Latence Labs

Open-source Windows systems, hardware telemetry, and firmware crates in Rust — built by [Latence](https://latence.app).

## Crates

| Repository | Focus |
| --- | --- |
| [`pawnio-rs`](https://github.com/latence-labs/pawnio-rs) | Pure-Rust `DeviceIoControl` client for PawnIO: read-only Intel MSR / AMD SMN telemetry and Nuvoton/ITE Super I/O fan control with automatic firmware restore. |
| [`win-hw-sensors`](https://github.com/latence-labs/win-hw-sensors) | Zero-driver Windows telemetry: `NtQuerySystemInformation` CPU clocks, hardened NVAPI/NVML/IGCL loaders, DXGI/D3DKMT fallback, and HWiNFO shared memory. |
| [`etw-dpc`](https://github.com/latence-labs/etw-dpc) | Real-time Windows ETW DPC/ISR latency tracer (`PerfInfo`) with kernel module resolution. |
| [`uefi-ifr`](https://github.com/latence-labs/uefi-ifr) | Pure-Rust UEFI IFR bytecode parser, HII string package decoder, and EFI/Tiano decompressor. |

## Principles

- **Memory-safe & auditable**: pure Rust, minimal `unsafe` with documented invariants.
- **No legacy vulnerable drivers**: zero WinRing0, hardened `System32`-only DLL loading.
- **Reversible by design**: hardware overrides restore original firmware state on drop.
