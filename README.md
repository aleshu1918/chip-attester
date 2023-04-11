# chip-attester

A comprehensive framework for implementing cryptographic attestation and policy enforcement across embedded hardware platforms.

`chip-attester` provides the foundational layer required to securely verify the integrity and configuration of embedded systems. It bridges hardware interaction, cryptographic operations (leveraging mechanisms like TPM), and system policy application, offering a robust solution for secure boot and remote attestation.

## Features

*   **Cryptographic Attestation:** Implementation of mechanisms to generate, verify, and process cryptographic attestation proofs and data using secure hardware modules.
*   **Policy Enforcement:** Framework for defining and enforcing secure policies on hardware components.
*   **Hardware Interface:** Abstraction layer for interacting with various embedded hardware peripherals and registers (e.g., PMAs, specific SoC features).
*   **TPM2 Communication:** Support for handling TPM communication necessary for secure platform state sealing and certification.
*   **System Utilities:** Core utilities for parsing input, string manipulation, cryptographic functions (CRC/hashing), and dynamic configuration retrieval.
*   **Examples:** Comprehensive set of native examples demonstrating the capability to certify hardware configurations and demonstrate identity based on measurements.

## Architecture Overview

The framework is designed around a modular architecture consisting of core cryptographic logic, hardware interaction modules, system utilities, and demonstration examples.

*   **Core Modules:** Handles policy verification (`policy_test.c`), cryptographic setup (`crypto_types.h`), and TPM packet generation (`tpm2_packet.h`).
*   **Hardware Abstraction:** Specific implementations for interacting with targeted hardware units (`hardware/hwproject_h.c`, `hardware/hu_lib.c`, etc.).
*   **Utility Layer:** Provides necessary services for file parsing, random number generation, string handling, and foreign function interface (FFI) bindings.

## Getting Started

This project is intended for embedding on constrained hardware platforms. Development typically involves cross-compilation, requiring configuration specific to the target hardware architecture and toolchain.

### Prerequisites

*   A C compiler (GCC/Clang).
*   Knowledge of the target embedded platform architecture.
*   A suitable build system capable of handling hardware-specific constraints.

### Compilation and Building

To build the framework for a specific target, use standard embedded build procedures, ensuring that all hardware abstraction headers and core utilities are correctly incorporated.

Example Compilation Steps (Conceptual):

1.  Obtain the specific microcontroller/target hardware source files.
2.  Configure the cross-compilation toolchain for the target RISC/ARM processor.
3.  Compile the core modules, hardware implementations, and utilities:
    ```bash
    # Example pseudo-command
    gcc -o app src/core/*.c src/hardware/*.c src/utils/*.c src/.* -lm
    ```

### Running Examples

The examples repository provides runnable proofs of concept for platform identity management.

Demonstrate concrete hardware certification features:
*   **Identity Signing:** Generate cryptographic signatures related to the system state: `examples/sign1_demo.c`.
*   **TPM Certification:** Demonstrating end-to-end trust chain setup via TPM: `examples/tpm2_certify_example.c`.
*   **Native Hardware Interaction:** Native examples illustrating low-level hardware interaction interfaces, such as: `examples/native_examples.c`.

## Configuration Details

Configuration parameters are managed within the framework, focusing on system settings and localization routines, which are integral to policy enforcement. Reference setup routines within `src/utils/user_settings_all.h` to determine runtime settings, locale information, and device configuration.