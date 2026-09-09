# 电话拨号音合成与识别系统

基于 MATLAB 开发的 DTMF 双音多频信号仿真系统，提供电话键盘式 GUI，可完成按键音合成、带噪信号识别、波形分析以及 WAV 文件保存与读取。系统同时实现带通滤波器法和 Goertzel 算法，便于比较两类频率检测方案。

## 项目亮点

- 按 DTMF 标准频率矩阵生成 0–9、`*`、`#` 及 A–D 按键对应的双频正弦信号。
- 采用 8 kHz 采样率、50 ms 音调与 50 ms 间隔模拟连续拨号过程，并加入随机噪声测试鲁棒性。
- 设计 4 阶 Butterworth 窄带滤波器组，通过归一化能量、绝对阈值和主导比完成按键判断。
- 实现 Goertzel 递推算法，仅计算 8 个目标频点的能量，降低相较全频 FFT 的冗余计算。
- 在同一 GUI 中展示两种算法的识别结果，并支持时域、频域和时频图可视化。
- 支持合成音频的播放、WAV 保存、文件重新载入与自动识别。

## 关键参数

| 参数 | 设置 |
| --- | --- |
| 低频组 | 697、770、852、941 Hz |
| 高频组 | 1209、1336、1477、1633 Hz |
| 采样率 | 8 kHz |
| 音调 / 间隔 | 50 ms / 50 ms |
| 带通滤波器 | 4 阶 Butterworth，中心频率附近 ±40 Hz |
| 能量判据 | 归一化能量阈值与 3 倍主导比 |

## 技术栈

MATLAB、数字信号处理、IIR 滤波器、Goertzel 算法、FFT、Spectrogram、GUI、WAV 音频处理

## 目录说明

- `程序/gui/gui.m`：GUI 入口与交互组织。
- `程序/gui/detect_key_using_bandpass.m`：带通滤波器识别。
- `程序/gui/detect_key_using_goertzel.m`、`goertzel.m`：Goertzel 识别与递推计算。
- `程序/gui/play_and_save_dtmf.m`：DTMF 合成、播放与保存。
- `程序/gui/plot_waveform.m`：时域、频域与时频分析。
- `程序/gui/recognize_dtmf_wav.m`：外部 WAV 文件识别。
- `电话拨号音合成.docx`、`电话拨号音合成.pdf`：设计报告。



