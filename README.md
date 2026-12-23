# Embedded Engineering Portfolio

个人嵌入式软件与测量仪器项目作品集。以下条目是项目概述；仓库暂不附带历史工程源码，因为原始工程含芯片厂商 SDK/框架文件，逐文件许可核验完成前不公开复制。

## 项目

按简历项目粒度拆分的仓库：

- [embedded-signalchain-hal](https://github.com/wlonnd/embedded-signalchain-hal)
- [circuit-model-explorer](https://github.com/wlonnd/circuit-model-explorer)
- [wireless-channel-simulator](https://github.com/wlonnd/wireless-channel-simulator)
- [stm32-lcr-meter](https://github.com/wlonnd/stm32-lcr-meter)
- [mspm0-thd-analyzer](https://github.com/wlonnd/mspm0-thd-analyzer)
- [scope-filter-lut](https://github.com/wlonnd/scope-filter-lut)
- [linux-edge-power-usb](https://github.com/wlonnd/linux-edge-power-usb)（待确认归属，不作为简历项目）
- [gas-monitoring-prototype](https://github.com/wlonnd/gas-monitoring-prototype)
- [stm32-smart-helmet](https://github.com/wlonnd/stm32-smart-helmet)（待建仓）
- [stm32-dc-motor-pwm](https://github.com/wlonnd/stm32-dc-motor-pwm)（待建仓）
- [stm32-stepper-control](https://github.com/wlonnd/stm32-stepper-control)（待建仓）
- [bldc-adaptive-control](https://github.com/wlonnd/bldc-adaptive-control)（待建仓）

### 1. Cross-Platform Signal-Chain Drivers and DSP
STM32F407 与 TI MSPM0G3507 信号链驱动与采样处理实践，覆盖 DDS、ADC/DAC、SPI 外设、定时器触发采样、DMA、FFT 与串口屏通信。重点是跨平台驱动封装、采样链路调试和软硬件协同。

### 2. Unknown Circuit Identification and Signal Reconstruction
基于 STM32F407 的扫频测试装置：控制 DDS 扫频、采集幅频响应、进行电路特征建模，并通过交互界面展示测试过程。项目获 2025 年全国大学生电子设计竞赛二等奖（项目档案记录）。

### 3. Multipath Wireless Signal Simulator
基于 STM32F407 与多通道 DDS 的无线多径信号模拟系统，支持 CW/AM 模式、通道频率/相位/幅度控制和多径参数调节，结合实测校准数据补偿模拟前端非线性。

### 4. THD and LCR Measurement Instrument
基于 MSPM0G3507 的测试仪器项目，组合 ADC/DMA 采样、FFT 谐波分析与 THD 计算，以及 LCR 自动量程和 Q/D 测量功能。

### 5. Gas-Monitoring Prototype (Historical / Incomplete)
STM32H723 原型，包含气敏 ADC、温湿度读取、C 语言分支模型推理和 ESP8266 串口通信。此项为历史备选原型，不宣称为认证或量产设备。

## 公开范围与复现说明
- 仅展示项目方向和概述，不含简历、联系方式、原始竞赛资料、二进制构建产物、私密服务器配置或原始工程代码。
- 代码与硬件复现材料会在确认本人贡献、第三方许可并完成脱敏后，逐项目补充。
- 性能数字和实现细节以经核实的项目记录为准；此仓库不承诺当前可直接构建。
