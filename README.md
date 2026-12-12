# elfcut-cli

**Open-source firmware SBOM and build-evidence extractor for embedded teams.**
Written in Rust. Binary name: `elfcut`. Licensed under Apache-2.0.

`elfcut-cli` runs on your developer machine or CI runner. It reads what your
toolchain actually built (ELF symbols, linker maps and kernel/RTOS configuration)
and produces SBOMs plus compiler-level evidence about which known CVEs can
really affect your firmware. It never uploads your source code.

> **Status: early development.** This README describes the intended scope and
> interface. Commands, flags and output formats below are planned and may change
> before the first release.

---

## Why

Version-string scanners (Trivy, Syft, generic SCA) match package versions
against the NVD and hand you 300+ CVEs for a firmware image. Most of them sit in
drivers, modules or functions that the compiler or linker already removed.

`elfcut` looks at the build result instead of the package list, so you can tell
which CVEs are real and prove which are not.

## What it does

| Capability | Input | Output |
| --- | --- | --- |
| Symbol extraction | `.elf` / `.bin` (after `--gc-sections`) | List of symbols compiled into the final binary |
| Linker map parsing | linker `.map` files | Which objects and sections were kept or discarded |
| Build config parsing | `.config` (Kconfig), `CMakeCache.txt` | Enabled/disabled features (e.g. `CONFIG_BT=n`) |
| SBOM generation | the above plus build metadata | CycloneDX and SPDX documents |
| Baseline local pruning | SBOM + CVE data | CVEs marked `not_affected` when disabled by config or stripped by the linker |
| Baseline VEX output | pruning results | OpenVEX JSON |

Pruning is **deterministic and fail-closed**: a CVE is only marked
`not_affected` when there is hard build evidence (a disabled config option or a
symbol that is absent from the final binary). Anything ambiguous stays flagged
for engineering review. No LLM is involved in the verdict.

## Supported build environments (target)

- Yocto, Buildroot
- Zephyr RTOS, ESP-IDF
- Raw `.elf` / `.bin` outputs from any toolchain
- CI/CD: GitHub Actions, GitLab CI

## Privacy boundary

- Binaries are inspected **locally**.
- Proprietary C/C++ source code is **never** read for upload or uploaded.
- The only data that can leave your environment, and only if you opt in to
  ElfCut Cloud, is structured build metadata: package versions, compiled symbol
  lists and active config flags.

## Usage (planned)

```sh
# Generate a CycloneDX SBOM from a build output
elfcut sbom --elf build/firmware.elf --map build/firmware.map \
            --config build/.config --format cyclonedx -o sbom.cdx.json

# Prune CVEs against build reality and emit OpenVEX
elfcut prune --sbom sbom.cdx.json --elf build/firmware.elf \
             --config build/.config -o vex.openvex.json
```

## Build from source

Requires a stable Rust toolchain.

```sh
cargo build --release
./target/release/elfcut --help
```

## elfcut-cli vs. ElfCut Cloud

| | `elfcut-cli` (this repo) | ElfCut Cloud |
| --- | --- | --- |
| License | Apache-2.0 | Proprietary |
| Runs on | Your machine / CI runner | Edsgard Cloud, or your VPC / on-prem (Enterprise) |
| Scope | Extraction, SBOM, baseline pruning, baseline OpenVEX | CVE-to-function-symbol mapping, drafted VEX justifications (OpenVEX / CSAF 2.0), 24/7 monitoring of shipped builds, EU CRA Technical File export |
| Cost | Free, forever | Paid tiers |

The CLI is fully usable on its own. The cloud product builds on its output.

## Contributing

Issues and pull requests are welcome once the initial release lands. Please
keep the core principles intact: local-only inspection, deterministic results,
fail-closed behavior.

## License

[Apache License 2.0](LICENSE)

---

*ElfCut is built by Edsgard.*
