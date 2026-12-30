# BlackEngine-AudioOutput

[English](README.md) | 简体中文

BlackEngine 可选音频输出扩展，独立版本管理，MIT 开源。
**当前只有初始文档，不含已发布源码、扬声器提供者或生产 API。**

首个计划阶段是纯 Wang 合成 PCM16 小端 48 kHz 双声道播放控制器：
精确 MediaDevices 会话/设备代次、明确选择或宿主传入已选默认设备（不静默回退）、
有界 FIFO、满队列拒绝时不推进接受序列、欠载全零静音计数，以及排空/停止/关闭生命周期。
不隐式访问扬声器。

真实设备枚举、WASAPI/Core Audio typed provider 及回调/时延验证为独立后续阶段；
目标 CWANG=0，不使用旧 raw Ptr 桥接。待精确公开 MediaDevices 依赖与正式 Wang
编译器验证后完成严格合成测试；当前无版本标签、无真机能力宣称。
