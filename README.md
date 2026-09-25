# RFID Baseband & Cryptographic Subsystem

**EE5239: RTL to GDSII | 180nm IP-Validation SoC**  
**Project 4: RFID Digital Baseband + PRESENT-80 Cryptographic Accelerator**

## Overview

Developing a synthesizable RFID subsystem integrating a Digital Baseband (DBB), PRESENT-80 cryptographic accelerator, and APB slave interface as an independent 180nm ASIC hard macro.

### Key Components

- RFID Digital Baseband with asynchronous input synchronization
- Oversampling shift register and majority-voter based bit detection
- Manchester Decoder FSM with preamble/SOF detection
- Byte and 64-bit block framing
- Iterative PRESENT-80 cryptographic core with 31 rounds
- PRESENT-80 key schedule, S-Box, permutation, and round controller
- APB slave wrapper, register bank, and loopback multiplexers
- RTL verification using APB Bus Functional Models and golden vectors

## System Architecture

    rfid_rx_bit
         |
         v
    +-------------+    +--------------+    +---------------+    +---------------+
    | Synchronizer| -> | Oversampler  | -> | Majority Voter| -> | Manchester    |
    +-------------+    +--------------+    +---------------+    | Decoder FSM   |
                                                               +-------+-------+
                                                                       |
                                                                       v
                                                               +---------------+
                                                               | Byte Framer   |
                                                               +-------+-------+
                                                                       |
                                                                       v
                                                               +---------------+
                                                               | Crypto Input  |
                                                               |      MUX      |
                                                               +-------+-------+
                                                                       |
                                                                       v
                                                               +---------------+
                                                               |  PRESENT-80   |
                                                               |  Cipher Core  |
                                                               |   31 Rounds   |
                                                               +-------+-------+
                                                                       |
                                                                       v
                                                               +---------------+
                                                               | APB Output    |
                                                               |   Registers   |
                                                               +---------------+

             +------------------------------------------------+
             |                 APB Interface                  |
             | APB Master -> APB Slave -> Register Bank      |
             | CTRL | STATUS | KEY | DATA_IN | DATA_OUT      |
             +------------------------------------------------+

## Digital Baseband

The DBB processes the asynchronous `rfid_rx_bit` input through synchronization, oversampling, majority voting, Manchester decoding, and byte/block framing.

    rfid_rx_bit
        |
        v
    2-FF Synchronizer
        |
        v
    Oversampling Shift Register
        |
        v
    Majority Voter
        |
        v
    Manchester Decoder FSM
        |
        v
    Byte Framer
        |
        v
    64-bit Crypto Input

The Manchester decoder uses explicit frame synchronization:

    +---------------+
    |  IDLE/SEARCH  |
    +-------+-------+
            |
            | Preamble / SOF detected
            v
    +---------------+
    | PREAMBLE / SOF|
    +-------+-------+
            |
            v
    +---------------+
    |     DATA      |
    |   Shift bits  |
    +-------+-------+
            |
            | Byte / block complete
            v
    +---------------+
    |     VALID     |
    +-------+-------+
            |
            v
      Resynchronization

The framing logic positively identifies a preamble/SOF before entering the data state, avoiding ambiguity between idle zeros and valid payload data.

## PRESENT-80 Cryptographic Core

The PRESENT-80 accelerator uses an iterative datapath, reusing a single round-function hardware block across 31 rounds.

    Key[79:0]
        |
        v
    +-------------+
    | Key Register|
    +------+------+
           |
           v
    +-------------+
    | Key Schedule|
    +------+------+
           |
           v
    +-------------+
    |  Round Key  |
    |    [63:0]   |
    +------+------+
           |
           v
    Plaintext -> +----------------+
    [63:0]       | State Register |
                 +-------+--------+
                         |
                         v
                 +---------------+
                 | Add Round Key |
                 +-------+-------+
                         |
                         v
                 +---------------+
                 |   S-Box Layer |
                 +-------+-------+
                         |
                         v
                 +---------------+
                 | Permutation   |
                 +-------+-------+
                         |
                         +-------> Next Round ×31
                                          |
                                          v
                                  +---------------+
                                  | Ciphertext    |
                                  |   Register    |
                                  +-------+-------+
                                          |
                                          v
                                     Ciphertext
                                       [63:0]

A round-controller FSM manages state loading, round-key updates, iteration, and `busy`/`done` signaling.

## APB Interface

The subsystem exposes an APB slave interface for configuration, data transfer, status monitoring, and isolated verification.

    +-------------+      +----------------+      +-------------+
    |  APB Master | ---> | APB Slave      | ---> | Register    |
    |   SoC / TB  |      | Wrapper / FSM  |      | Bank        |
    +-------------+      +----------------+      +------+------+
                                                       |
                                                       v
                                                +-------------+
                                                | DBB +       |
                                                | PRESENT-80  |
                                                +-------------+

APB transfers follow the standard sequence:

    IDLE -> SETUP -> ACCESS -> Next Transfer

`PREADY` indicates completion of the current APB transfer and is independent of the cryptographic `DONE` status.

## Register Map

| Offset | Register | Description |
|---|---|---|
| `0x00` | `CTRL_REG` | `start`, `mode_sel[1:0]`, `enc_dec_sel` |
| `0x04` | `STATUS_REG` | `busy`, `done`, `valid` |
| `0x08` | `KEY_0` | `Key[31:0]` |
| `0x0C` | `KEY_1` | `Key[63:32]` |
| `0x10` | `KEY_2` | `Key[79:64]` |
| `0x14` | `DATA_0` | Plaintext / raw DBB oversample data |
| `0x18` | `DATA_1` | Plaintext; write triggers FSM |
| `0x1C` | `DATA_OUT_0` | Ciphertext / output `[31:0]` |
| `0x20` | `DATA_OUT_1` | Ciphertext / output `[63:32]` |

## Operating Modes

### Mode 0 — Live

    RFID RX -> DBB -> PRESENT-80 -> APB Read

Real-time RFID capture, decoding, encryption, and APB output.

### Mode 1 — DBB Loopback

    APB Raw Oversampled Data -> DBB -> APB Read

Verifies the digital baseband independently of the RF input path.

### Mode 2 — Crypto Loopback

    APB Plaintext -> PRESENT-80 -> APB Read

Verifies the PRESENT-80 core independently of the DBB.

## Verification

### Digital Baseband

- Synthetic Manchester-encoded waveform injection
- Synchronizer and oversampling verification
- Majority-voter validation
- Manchester frame detection and decoding
- Byte/block framing validation

### PRESENT-80

- APB-driven 80-bit key loading
- 64-bit plaintext loading
- `busy`/`done` handshake verification
- Ciphertext readback through APB
- Golden-vector comparison

Reference test vector:

    Key:       00000000000000000000
    Plaintext: 0000000000000000
    Expected:  5579C1387B228445

### APB

- APB setup/access phase verification
- Register read/write testing
- Key/data loading
- Start/busy/done sequencing
- DBB and crypto loopback testing
- Output register validation

## RTL-to-GDSII Flow

    Verilog RTL
        |
        v
    RTL Functional Verification
        |
        v
    Logic Synthesis
        |
        v
    SDC Constraints + STA
        |
        v
    Floorplanning
        |
        v
    Power Grid Generation
        |
        v
    Placement
        |
        v
    Clock Tree Synthesis
        |
        v
    Routing
        |
        v
    DRC / LVS
        |
        v
    GDSII Hard Macro

The subsystem is driven through RTL development, functional verification, synthesis, timing analysis, floorplanning, power-grid generation, placement, CTS, routing, DRC/LVS, and final GDSII generation.

## Tools & Technologies

- **HDL:** Verilog
- **Bus Interface:** AMBA APB
- **Cryptography:** PRESENT-80
- **Technology:** 180nm CMOS
- **Verification:** RTL simulation, APB BFMs, golden-vector testing
- **ASIC Flow:** Synthesis, SDC, STA, floorplanning, CTS, placement, routing
- **Signoff:** DRC, LVS, GDSII

## Project Scope

This project focuses on the **RFID Digital Baseband + PRESENT-80 subsystem** of the larger 180nm IP-validation SoC, with emphasis on RTL architecture, verification, and the complete ASIC implementation flow from Verilog RTL to a standalone hard macro.


