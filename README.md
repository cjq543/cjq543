# Jie Huang (黄杰) · Embedded Software & Edge Signal Processing

M.S. Candidate in Biomedical Engineering @ **University of Shanghai for Science and Technology (USST)** | B.S. in Computer Science & Technology  
Focus: **Embedded Linux (Zynq-7020 / ARM Cortex-A9) · STM32 & FreeRTOS · Pure C++ Zero-Dependency Edge Inference · Low-Field NMR Instrumentation**

- Email: `13145547664@163.com`
- Open-Source Repositories:
  - [`stm32-freertos-sensor-gateway`](https://github.com/cjq543/stm32-freertos-sensor-gateway) — STM32F103 + FreeRTOS real-time sensor gateway (lock-free Ring Buffer, non-blocking FSM, binary Stop-and-Wait ARQ)
  - [`lf-nmr-2d-t1t2-physics`](https://github.com/cjq543/lf-nmr-2d-t1t2-physics) — Physics-front-end 2D T1–T2 LF-NMR inversion (4.53 ms single-thread CPU, ~22× faster than fixed BRD; *Measurement Science and Technology*, under review)
  - [`lf-nmr-t2-eval`](https://github.com/cjq543/lf-nmr-t2-eval) — Zynq-7020 Linux edge deployment & pure C++ zero-dependency denoising for LF-NMR (*Journal of Magnetic Resonance*, under external review)

---

## Key Engineering Metrics

| Project | Platform / Stack | Core Engineering Highlights | Verified Performance |
| :--- | :--- | :--- | :--- |
| **Zynq-7020 LF-NMR Edge System** | ARM Cortex-A9 (Linux), C++11, Python | TCP control & SMA loopback debug, pure C++ zero-dependency ECA-DS-TCN (`3,563` params / `14.25 kB`), pre-allocated workspace, SHA-256 weight verification | **66.14 ms/frame** on ARM (**3.94×** speedup), PyTorch parity `< 3.9e-7`, 15-scan board replay RMSE `≤ 3.2e-6` |
| **STM32 + FreeRTOS Sensor Gateway** | STM32F103, FreeRTOS, C, Python TCP | 3-tier preemptive tasks (`vTaskDelayUntil` 100 Hz), Bitmask SPSC lock-free Ring Buffer (`256` slots), non-blocking DHT11 FSM, custom Stop-and-Wait ARQ (`0xAA 0x55`, 400 ms / 3 retries) | Deterministic 100 Hz PPG sampling, zero busy-wait blocking, verified packet dedup & ACK recovery |
| **2D T1–T2 Fast CPU Inversion** | Python / PyTorch, Single-Thread CPU | Fixed regularized SVD physics front-end + `19.4k`-param CNN, empirical deployment boundary audits (`IR/SR`, grid coverage, `TE ≲ T2/5`) | **4.53 ms/spectrum** single-thread CPU (**~22×** faster than fixed BRD `98.39 ms`) |

---

## Hardware Bench & Engineering Evidence

### 1. Real Hardware Development Bench (Red Pitaya Zynq-7020 + STM32F103 Gateway)
*Left: Zynq-7020 (Red Pitaya) with active cooling & SMA loopback coax; Center: STM32F103 + MAX30102 + DHT11 + MQ-135 + OLED + ESP8266 + ST-Link V2.*

![Hardware Bench](assets/hardware_bench.jpg)

### 2. Zynq-7020 End-to-End Architecture & ARM Cortex-A9 Timing Budget
![Zynq System Architecture](assets/zynq_system_architecture.png)

![Zynq Timing Budget](assets/zynq_timing_budget.png)

### 3. Physics-Front-End 2D T1–T2 Inversion (Zero-GPU CPU Inference)
![MST Architecture Ablation](assets/mst_architecture_ablation.png)
