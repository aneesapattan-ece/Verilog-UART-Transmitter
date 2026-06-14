# 📡 UART Transmitter (UART TX) using Verilog HDL

> 🚀 A Finite State Machine (FSM)-based UART Transmitter designed using Verilog HDL for serial data communication.

---

## 📖 Overview

UART (Universal Asynchronous Receiver Transmitter) is one of the most widely used serial communication protocols in embedded systems, microcontrollers, and FPGA designs.

This project implements a UART Transmitter capable of transmitting 8-bit data serially using an FSM-based architecture.

---

## ✨ Features

✅ Verilog HDL Implementation

✅ FSM-Based UART Transmission

✅ 1 Start Bit

✅ 8 Data Bits (LSB First)

✅ 1 Stop Bit

✅ Transmission Complete Signal

✅ Testbench Verification

✅ EPWave Simulation Analysis

---

# 📂 Repository Structure

```text
Verilog-UART-Transmitter/
│
├── uart_tx.v
├── uart_tx_tb.v
├── uart_tx_waveform.png
└── README.md
```

---

# 📡 UART Frame Format

```text
| Start | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 | Stop |
|   0   |          8 Data Bits          |   1   |
```

### Note

UART transmits data **LSB (Least Significant Bit) First**.

---

# 📥 Inputs

| Signal | Width | Description |
|----------|--------|-------------|
| clk | 1-bit | System Clock |
| reset | 1-bit | Asynchronous Reset |
| tx_start | 1-bit | Starts Transmission |
| tx_data | 8-bit | Data to Transmit |

---

# 📤 Outputs

| Signal | Width | Description |
|----------|--------|-------------|
| tx | 1-bit | Serial Output |
| tx_done | 1-bit | Transmission Complete |

---

# 🚦 FSM States

| State | Function |
|---------|-----------|
| IDLE | Wait for transmission request |
| START | Send Start Bit |
| DATA | Send Data Bits |
| STOP | Send Stop Bit |

---

# 🧪 Test Case

Input Data:

```text
tx_data = 10101010
```

Since UART transmits LSB first:

```text
TX Sequence:

Idle → Start → 0 → 1 → 0 → 1 → 0 → 1 → 0 → 1 → Stop
```

---

# 📷 Simulation Waveform

The waveform below verifies successful UART transmission.

![UART TX Waveform](uart_tx_waveform.png)

---

# 🛠️ Tools Used

💻 Verilog HDL

🧪 EDA Playground

📈 EPWave

🌐 GitHub

---

# 🎯 Learning Outcomes

Through this project, I gained practical experience in:

🔹 FSM-Based Design

🔹 Serial Communication Protocols

🔹 UART Fundamentals

🔹 Shift-Based Data Transmission

🔹 Testbench Development

🔹 Functional Verification

🔹 Waveform Analysis

---

# 🚀 Future Enhancements

This UART Transmitter can be extended by adding:

📡 Baud Rate Generator

📨 UART Receiver (RX)

🔁 Complete UART System

🖥️ FPGA Implementation

---

# 👩‍💻 Author

**Aneesa Pattan**

Electronics and Communication Engineering (ECE) Student

Aspiring VLSI & RTL Design Engineer 🚀

---

## ⭐ If you found this project interesting, consider starring the repository!

> *"Communication is at the heart of every digital system."* 📡✨
