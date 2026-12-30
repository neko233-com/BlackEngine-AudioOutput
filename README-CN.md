# BlackEngine-AudioOutput（开发源码阶段）

纯 Wang 串行模拟播放控制器，独立包版本 0.1.0；初始格式 48 kHz、双声道 PCM16 小端、
固定帧数，与 BlackEngine AudioSystem 的交错立体声字节边界一致。
不启用扬声器、不申请系统权限、不发现真实默认设备、不创建原生回调。

- OpenSelected 选择精确设备 identity/lease；OpenDefault 由宿主传入已选默认 identity，
  必须匹配权限，不自动替换设备。共享注册表检查所有者、generation、session。
- Offer 验证格式、完整字节、严格递增时间戳/序列，经共享 owner 接受后进入 FIFO。
  满时拒绝新块，不推进已接受序列，有空间后可重试。
- RenderInto 使用调用方预分配缓冲区：1 复制 PCM；0 活动欠载，填充全零静音并计数；
  -1 无效/拒绝，-2 排空完成（均不写）。静音不伪造时间戳或序列。
- BeginDrain 拒绝新块，播放既有队列；DrainComplete 后调用方显式 Stop/Close。
  暂停/停止/关闭清空队列。撤销后同 owner 下次操作清零，异 owner 不改变状态。
- 固定 1–256 块及明确字节上限，热路径源码不显式分配，真实 RT 性能待验证。
  同一所有者串行调用，不宣称无锁/线程安全；所有测试为合成 PCM。

当前为公开开发源码及合成测试候选，MediaDevices 锁定精确提交
b6382d4ef02edff874bf79375434615fb938dcb7。已通过 [正式 Wang 1.0.11 Mac ARM64 定向验收](docs/Official1011.md)：严格所有权检查通过，Source/WBC/native 各 4/4（共 12 次测试执行）；不发布版本标签。真实系统 typed CWANG=0 输出提供者另行验证。

状态/计数/监听发送 getter 是本地快照，不代替实时 owner 校验。控制器要求时间戳严格递增，
共享 MediaDevices 允许非递减。v3 锁文件依据精确公开源码和格式建立；验证时不得更新 pin，
并校验锁文件字节不变。精确修复源码亦通过独立 Linux x64 官方定向验证：严格检查及 Source/WBC/native 各 4/4；其他平台和设备另行验证。

性能阶段：FIFO 入队/取出队列索引操作 O(1)，无队列搬移；PCM 块复制/清零仍与字节数线性相关。HighWaterBlocks/CapacityBlocks/RingBytes 为逻辑占用统计，不是运行时堆内存。2048 块压力与批次计时源码见 [性能及提供者验收](docs/Performance.md)，上述压力测试在 Mac ARM64 三种模式通过；性能基准和实测待验证。

MediaDevices 现使用只读字段 class 描述符/载荷，而不是导出的宽值结构体。控制器重建独立
设备会话及格式，Offer 只校验复制调用方字节，不持有借入 AudioBlock。只验证最新正式 Wang
1.0.11，不提供旧语言兼容路径。

所需官方工具链见同目录 wang-toolchain.toml（Wang 1.0.11/v1.0.11），由外部托管
资格验证执行，不宣称编译器清单原生强制，不预填未验证发布校验和。
