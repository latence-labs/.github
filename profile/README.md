# Latence Labs

**French open-source systems engineering lab — Windows internals, hardware telemetry, firmware crates, and reproducible latency experiments in pure Rust, built by [Latence](https://latence.app).**  
*Laboratoire français d'ingénierie systèmes et bas niveau — internes Windows, télémétrie matérielle, firmware et expériences de latence reproductibles en Rust pur.*

> **[English](#about)** *(international reference)* · **[Version française](#à-propos--latence-labs-france)**

---

## About

Latence Labs builds small, auditable Windows systems crates and reproducible low-latency integration experiments in pure Rust. We favor direct OS interfaces, minimal dependency trees, hardware timestamps, and published negative results over opaque abstractions.

## Crates

| Repository | Focus |
| --- | --- |
| [`pawnio-rs`](https://github.com/latence-labs/pawnio-rs) | Pure-Rust `DeviceIoControl` client for PawnIO: read-only Intel MSR / AMD SMN telemetry and Nuvoton/ITE Super I/O fan control with automatic firmware restore. |
| [`win-hw-sensors`](https://github.com/latence-labs/win-hw-sensors) | Zero-driver Windows telemetry: `NtQuerySystemInformation` CPU clocks, hardened NVAPI/NVML/IGCL loaders, DXGI/D3DKMT fallback, and HWiNFO shared memory. |
| [`etw-dpc`](https://github.com/latence-labs/etw-dpc) | Real-time Windows ETW DPC/ISR latency tracer (`PerfInfo`) with kernel module resolution. |
| [`uefi-ifr`](https://github.com/latence-labs/uefi-ifr) | Pure-Rust UEFI IFR bytecode parser, HII string package decoder, and EFI/Tiano decompressor. |

## Experiments & Systems Reports

| Repository | Focus |
| --- | --- |
| [`zerolag-aim`](https://github.com/latence-labs/zerolag-aim) | Low-latency Windows rendering & input-to-photon integration study in a single `4.77 MiB` portable executable (`5,000,192 B`, pure Rust + HLSL, single Cargo dependency: `windows = "0.58.0"`). Tests 5 hypotheses (`H1`–`H5`) with D3D12 hardware timestamps (`[ts]`), PresentMon `2.6.1` ETW traces, and GPU L2 cache scaling from `720p` to `16K` (`10.55×` RTX 4070 Ti L2). |

## Principles

- **Memory-safe & auditable**: pure Rust, minimal `unsafe` with documented invariants.
- **No legacy vulnerable drivers**: zero WinRing0, hardened `System32`-only DLL loading.
- **Reversible by design**: hardware overrides restore original firmware state on drop.
- **Evidence over intuition**: reproducible test protocols, hardware timestamps, and published negative results.

---

## À propos — Latence Labs (France)

**Latence Labs** est un laboratoire français open-source d'ingénierie systèmes et bas niveau porté par [Latence](https://latence.app). Nous concevons des briques Rust sobres et auditables pour Windows : accès matériel, télémétrie sans pilote vulnérable, analyse firmware et mesure réelle de la latence. L'anglais reste la langue de base de nos dépôts par courtoisie envers la communauté internationale ; nos notes de laboratoire majeures incluent une version française complète.

### Crates principales

| Dépôt | Domaine |
| --- | --- |
| [`pawnio-rs`](https://github.com/latence-labs/pawnio-rs) | Client `DeviceIoControl` en Rust pur pour PawnIO : télémétrie MSR Intel / SMN AMD en lecture seule et contrôle ventilateurs Super I/O (Nuvoton/ITE) avec restauration firmware automatique. |
| [`win-hw-sensors`](https://github.com/latence-labs/win-hw-sensors) | Télémétrie Windows sans pilote noyau : fréquences CPU via `NtQuerySystemInformation`, chargeurs NVAPI/NVML/IGCL durcis, repli DXGI/D3DKMT et mémoire partagée HWiNFO. |
| [`etw-dpc`](https://github.com/latence-labs/etw-dpc) | Traceur temps réel de latence DPC/ISR Windows via ETW (`PerfInfo`) avec résolution des modules noyau. |
| [`uefi-ifr`](https://github.com/latence-labs/uefi-ifr) | Parseur bytecode UEFI IFR en Rust pur, décodeur de paquets de chaînes HII et décompresseur EFI/Tiano. |

### Expériences et rapports de laboratoire

| Dépôt | Domaine |
| --- | --- |
| [`zerolag-aim`](https://github.com/latence-labs/zerolag-aim) | Étude d'intégration bas niveau sur le rendu Windows et la chaîne entrée-écran dans un exécutable portable unique de `4,77 Mio` (`5 000 192 o`, Rust pur + HLSL, unique dépendance `windows = "0.58.0"`). Cinq hypothèses testées (`H1`–`H5`), horodatages GPU D3D12 `[ts]`, traces ETW PresentMon `2.6.1` et test cache L2 de `720p` à `16K` (`10,55×` les `48 Mio` de L2 d'une RTX 4070 Ti). Voir la [note de laboratoire en français](https://github.com/latence-labs/zerolag-aim#version-française--note-de-laboratoire). |
