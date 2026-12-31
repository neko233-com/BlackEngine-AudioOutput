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

## 输出路由与格式来源（独立于原有 PCM16 模拟环）

- `AudioOutputRouteTracker` 仅管理调用方串行提交的游戏/媒体输出元数据。宿主需明确 provider、无歧义的受限路由 token、由提供方分配且不复用的正 actor incarnation、严格递增的游戏/媒体观察序号、Available/Absent/QueryFailed 与已知或规范 Unknown 的协商格式。通信、系统提示音、异 provider 或无效观察不消耗序号。同一可用状态下路由 A→B 或协商格式变化也递增 generation；相同的新观察不递增。查询失败不是无设备，且撤销旧回调准入；旧路由与乱序控制消息拒绝；显式匹配 incarnation/generation 退休或计数耗尽进入终态。重建 tracker 必须更换 incarnation，即使路由 token 和 generation 数值相同也不接收旧实例回调。仅保存标量元数据，不持有样本或原生句柄。
- `CanAcceptRouteCallback` 校验 provider、incarnation、路由、generation 与协商格式，未知流格式、未知整数有效位宽、过期或不匹配回调拒绝。不会注册实际回调、移动 PCM、启动设备或宣称实时并发安全。原有 48k 双声道 PCM16 模拟播放控制器保持不变。
- `AudioPcmFormat` 区分采样率、声道、整数/浮点、容器位宽与整数有效位数；0 表示整数精度未报告或浮点不适用。`AudioOutputFormatProvenance` 分别保存源 PCM、共享混音、协商流及硬件格式；硬件来源 Unknown/NominalReported/ActualFormatReported 为外部报告，不等于本模块实测。整数格式采样率不等于实际设备时钟。`SourceToNegotiatedConversionRequirement` 仅表示需要格式转换、不需要或未知，而不表示已执行转换或播放。
- 96kHz、24 有效位/32 位容器的源 PCM 经 48kHz 共享混音、44.1kHz 协商流，属于合法且需要格式转换的元数据，不代表硬件 96kHz 播放。无需新增语言内置或访问真实设备；实际后端与硬件另行验收。

**路由/格式元数据实际定向验证：** 官方 Wang 1.1.0 macOS ARM64，编译器 SHA256 `c91f029a0c06ccb59a06b695a1cb67923c8db8f04a6536876f4df45727f9c72c`，CWANG=0、空 PATH、单 worker。精确源码 Git `63df1243edbf84f74eedcaa97556d2e480758f9e`、新增测试 Git `d9f7f59054a46b2aac759b345fe88efa349122ce`。严格所有权检查 137 个函数、3 个模块、零诊断；三个新增测试 Source/WBC/Native 各 3/3 通过（共 9 次实际执行），零失败/不支持/跳过，stderr 为空。MediaDevices 原锁定提交 `b6382d4ef02edff874bf79375434615fb938dcb7`，源码 Git `3f9399d6866cfc08d3a70b68cdfbc96fc6317eb8`，清单 Git `1ee7303fc9aab66dbcaf701be4f3b9f70c2ce224`，以独立本地路径方式暂存，非标准安装依赖消费验收。未重复原 PCM16 环测试，自有临时文件已清理；未发现真实设备/申请权限/采集/播放/实际转换，也未验收延迟、实时性或硬件采样率。包版本、工具链、引擎声明及远端锁不变，后续单独完成最新工具链安装消费验收。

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
