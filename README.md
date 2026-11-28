# 黄杰（Jie Huang）· 嵌入式软件与端侧信号处理

上海理工大学 **生物医学工程** 硕士在读（本科：计算机科学与技术）  
方向：**嵌入式 Linux（Zynq-7020 / ARM Cortex-A9）· STM32 与 FreeRTOS · 纯 C++ 零依赖端侧推理 · 低场核磁仪器测控**

- 邮箱：`13145547664@163.com`
- 开源项目导航：
  - [`stm32-freertos-sensor-gateway`](https://github.com/cjq543/stm32-freertos-sensor-gateway) — STM32F103 + FreeRTOS 高实时传感器网关（Bitmask 无锁 Ring Buffer、非阻塞 FSM、自定义二进制停等 ARQ 协议）
  - [`lf-nmr-t2-eval`](https://github.com/cjq543/lf-nmr-t2-eval) — Zynq-7020 低场核磁端边协同与纯 C++ 零依赖去噪部署（*Journal of Magnetic Resonance* 外审中，第一作者）
  - [`lf-nmr-2d-t1t2-physics`](https://github.com/cjq543/lf-nmr-2d-t1t2-physics) — 面向无 GPU 上位机的二维 T1–T2 谱快速反演（单线程 CPU 4.53 ms，提速约 22 倍；*Measurement Science and Technology* 审稿中，第一作者）

---

## 核心工程指标一览

| 项目 | 硬件 / 技术栈 | 核心工程亮点 | 实测指标 |
| :--- | :--- | :--- | :--- |
| **Zynq-7020 低场核磁端边协同系统** | ARM Cortex-A9 (Linux), C++11, Python | Linux TCP 控制与 SMA 回环排障；手写纯 C++ 零依赖 ECA-DS-TCN 算子（`3,563` 参数 / `14.25 kB`）与预分配工作区；权重头文件 SHA-256 校验 | ARM 单帧 **66.14 ms**（提速 **3.94×**），与 PyTorch 误差 `< 3.9e-7`，15 条板端回放 RMSE `≤ 3.2e-6` |
| **STM32 + FreeRTOS 高实时传感器网关** | STM32F103, FreeRTOS, C, Python TCP | 三层抢占式任务（`vTaskDelayUntil` 10 ms 周期读取 MAX30102 100 Hz 无平均 FIFO）、`256` 槽位 Bitmask SPSC 无锁 Ring Buffer、DHT11 异步 FSM（TIM2+EXTI0）、自定义停等 ARQ（`0xAA 0x55`，400 ms 总期限 + 首次及最多 3 次重发） | Keil 0 Error/0 Warning；服务端半帧/粘包/去重、ARQ 重传与 DHT11 FSM 均已通过离线单测（硬件波形与 100 Hz 有效样本抖动待上板复核） |
| **低场核磁二维 T1–T2 无 GPU 快速反演** | Python / PyTorch, 单线程 CPU | 固定正则化 SVD 物理前端 + `19.4k` 参数轻量 CNN；多仪器实测验证与部署边界自检（脉冲序列、网格覆盖、`TE ≲ T2/5`） | 单线程 CPU 每谱 **4.53 ms**（较固定正则化 BRD `98.39 ms` 提速约 **22×**） |

---

## 硬件实物与工程实测证据

### 1. 硬件联调桌面（Red Pitaya Zynq-7020 + STM32F103 传感器网关）
*左侧：Zynq-7020（火龙果板）+ 散热风扇 + SMA 射频回环线；中间：STM32F103 + MAX30102 + DHT11 + MQ-135 + OLED + ESP8266 + ST-Link V2。*

![硬件联调实物图](assets/hardware_bench.jpg)

### 2. Zynq-7020 端边协同架构与 ARM Cortex-A9 耗时拆解
![Zynq 系统架构图](assets/zynq_system_architecture.png)

![ARM 耗时拆解图](assets/zynq_timing_budget.png)

### 3. 二维 T1–T2 物理前端快速反演架构对比（无 GPU CPU 推理）
![2D 反演架构对比图](assets/mst_architecture_ablation.png)
