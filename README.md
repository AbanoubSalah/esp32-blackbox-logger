# Blackbox Logger

Flash Logger designed for high-reliability embedded systems

Features

* Fast recovery during startup
* Power-loss resilient logging
* CRC-protected entries
* Circular buffer with overwrite protection
* Replay support for deferred transmission
* Highly Modular & Portable

## Origin

This module was originally developed and tested as part of my larger `modbus-vault` project. It has been extracted into this standalone repository to provide a modular, reusable flash-logger.

## Functional Specifications & Architectural Limitations

This component has been verified against 17 test cases executed via host-side QEMU emulation. It is engineered to prioritize data preservation under constraints, but operates under strict architectural assumptions.

### Functional Guarantees
* **Startup Recovery:** Handled cleanly via $O(log({N}))$ binary search validation and CRC packet validation.
* **Chronological Rollover:** Verified tracking through entry indexing and physical memory wrapping points.
* **Torn-Write Erasure Isolation:** Power failure mid-entry write is cleanly detected via trailing CRC-16 checking and safely bypassed during boot recovery.
* **Boundary Alignment:** Data structures never span sector lines, mitigating cross-boundary erase corruption risks (`Perfect sector boundary alignment`).

### Documented Blind Spots & Architectural Constraints

* **Cascaded Failures:** While resilient on failure against standard driver error returns, the engine assumes an operational flash controller. If physical flash silicon experiences terminal degrade or the communication bus stalled (e.g. SPI), the execution will block. The logger does not incorporate a run-time bad-block management or remap table.
* **Interrupted Erase:** Recovery rely on reading stable sector magic headers. A sudden voltage termination occurring precisely inside a sector erase cycle can leave sector boundary bytes in a state of partial bit polarization, which may cause initialization sequences to fall back to preset default state.
* **Passive Integrity Only:** The system detects data corruption during reading-back an entry via CRC checking, but does not execute background partition scrubbing to fix long-running deferred entries.
* **No Replay advancing On-Error:** During replay if invalid entry encountered replay cursor will jump directly to write cursor dropping everything in-between

### Core Architecture Highlights

* **Strict Memory Framing & Alignment:** Log entries are explicitly formatted as `[HEADER][PAYLOAD][TAIL][ALIGNMENT]`, with an appended CRC-16-Modbus checksum ensuring data integrity after power-loss recovery.
* **Zero Sector Fragmentation:** The write logic enforces strict partition boundaries, guaranteeing that individual log entries will never extend across adjacent flash sectors.
* **Deterministic Recovery:** In the event of a torn write, the state machine implements a forward-progress recovery strategy, automatically synchronizing the replay offset to bypass corrupted sectors without stalling.
* **Deferred Replay:** Replay allows the system to buffer data and iterate over available log entries later.
* **Highly Modular & Portable:** Built with decoupling in mind; logger depends on injected configuration function pointers, making it easily adaptable to non-ESP platforms, bare-metal, or alternative RTOS environments.

### Repository Structure
```Plaintext
.
├── CMakeLists.txt
├── components
│   ├── blackbox_logger
│   │   ├── blackbox_logger.c         # Core flash state-machine and logic
│   │   ├── blackbox_logger.Kconfig   # ESP-IDF configuration integration
│   │   ├── include                   # Public APIs
│   │   │   └── blackbox_logger.h
│   │   ├── private_include           # Implementation-specific structures
│   │   │   └── blackbox_logger_internal.h
│   │   └── test
│   │       ├── mock_partition.c       # Hardware abstraction layer simulation
│   │       └── test_blackbox_logger.c # Automated edge-case and fault-injection tests
│   └── utils                          # CRC-16 Implementation
└── test_blackbox_logger               # QEMU emulated test execution
```

### Emulation & Testing

This module is designed to be fully testable without deploying to target hardware. To run the automated test suite:

```bash
cd test_blackbox_logger
# If you don't have qemu installed yet
idf_tools.py install qemu-xtensa
idf.py build qemu
```

### License

This core module is open-source under the **MIT License**.

---
