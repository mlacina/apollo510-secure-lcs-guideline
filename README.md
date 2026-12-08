# Apollo510 — Transition to Secure LCS Guideline

An independent, laboratory-verified technical guide to OEM provisioning, Secure Boot configuration, and the transition from Device Manufacturer (DM) to Secure Enabled (SE) Life Cycle State on Ambiq Apollo510 devices.

## Documentation

**[Read the complete Apollo510 — Transition to Secure LCS Guideline](./Apollo510_Transition_to_Secure_LCS_Guideline.md)**

| Item | Details |
| --- | --- |
| Document version | 1.2 |
| Document date | November 25, 2026 |
| Author | Mariusz Łacina |
| Target device | Apollo510 |
| AmbiqSuite SDK | 5.2.0 |
| Host environment | Ubuntu 24.04 LTS |
| Provisioning tools | Python 3.10.12, OpenSSL 1.0.2u, SEGGER J-Link |

## Scope

The guide provides a step-by-step workflow covering:

- Preparation of the host environment and SDK provisioning utilities.
- Generation of OEM cryptographic assets and the OEM certificate chain.
- Preparation of authenticated firmware update packages, INFO0 configuration, and security metadata.
- Single-pass OEM provisioning using J-Link Commander, with separate procedures for INFO0-MRAM and INFO0-OTP.
- Register readback and independent verification of Secure LCS and Secure Boot, including UART status checks and SOC-ID retrieval.
- Generation, installation, verification, and removal of device-specific Secure Debug certificates.
- Boot Override, wired firmware recovery considerations, and UART troubleshooting.

## Laboratory Validation

The guideline documents laboratory-tested provisioning workflows for both INFO0-MRAM and INFO0-OTP. Results are specific to the tested hardware and software configuration and do not replace product-level validation.

Secure Boot and Secure LCS are distinct security settings; entering Secure LCS alone does not establish that OEM firmware authentication is enforced. The guide addresses verification of both configurations.

## Before You Begin

> [!WARNING]
> Security provisioning can permanently alter device configuration. OTP programming is irreversible. Incorrect settings or lost cryptographic assets may prevent firmware execution, recovery, or debug access.

- Read the entire guideline before programming a device.
- Verify the memory layout, security policy, and target configuration.
- Establish and test an independent firmware recovery path before entering Secure LCS.
- Protect OEM private keys and validate the procedure on dedicated laboratory hardware before considering production use.

## Disclaimer

This repository is an independent engineering resource, not an official Ambiq publication. The procedures are provided as-is, without warranty. Users are responsible for independent validation and for the security and suitability of their implementation.

For technical references and the complete disclaimer, see the [full guideline](./Apollo510_Transition_to_Secure_LCS_Guideline.md).
