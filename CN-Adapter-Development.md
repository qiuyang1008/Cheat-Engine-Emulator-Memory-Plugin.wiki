# 适配器开发指南

[English](Adapter-Development) | 简体中文

本页根据仓库 Git Tag `v3.0.0` 说明当前适配器约定。这是源码层面的集成方式，不是稳定且单独版本化的适配器 SDK。依赖具体签名前，请检查目标源码版本。

## 1. 开发前准备

至少先阅读：

- `autorun/emurpm.lua`，重点关注适配器注册、进程识别、区域同步和进程切换清理。
- 一个与目标模拟器技术路线相近的现有适配器。
- 目标模拟器的源码，或能够可靠说明其内存模型的技术资料。

为适配器选择唯一的小写 `id`。进程匹配应尽量使用适配器专属的结构特征，不要仅依赖宽泛的进程名称。误匹配可能把无关内存映射进 CE，导致扫描结果失真。

## 2. 文件位置与模块加载

在以下目录新增 Lua 文件：

```text
autorun/emurpm/adapters/
```

例如：

```text
autorun/emurpm/adapters/exampleemu.lua
```

核心程序会枚举该目录中的 Lua 文件，加载并执行，然后将带有 `id` 字段的返回表交给 `emurpm.registerAdapter()` 校验。文件加载失败、执行出错或接口不符合要求时，会输出日志。适配器文件应返回适配器表，由加载器完成注册；不要在适配器代码中重复注册。

适配器文件应返回适配器表：

```lua
return adapter
```

不要依赖文件名顺序决定匹配优先级。核心会按 `priority` 从小到大排序；优先级相同时再按适配器名称排序。

## 3. 适配器必需接口

当前核心要求提供四个函数：

| 函数 | 用途 |
|---|---|
| `match(procKey, is64, modSet)` | 判断当前附加进程是否属于该适配器 |
| `start()` | 启动适配器监测和首次内存识别 |
| `stop()` | 停止定时器并释放适配器持有的状态 |
| `scanOnce(previewOnly)` | 执行一次内存识别，支持预览和正式映射 |

建议提供以下元数据：

| 字段 | 用途 |
|---|---|
| `id` | 必填且唯一的标识；核心会将其转成小写 |
| `name` | 展示名称；默认使用 `id` |
| `version` | 在“关于”窗口展示的适配器版本；默认 `1.0.0` |
| `priority` | 匹配顺序；默认 `100`，数值越小越先匹配 |

当前核心只强制要求上述四个函数，并不要求适配器必须实现 `pause()`。使用定时器的适配器可以将 `pause()` 作为内部辅助函数，在定时器需要停止轮询时调用。

### 进程匹配

当前核心分两轮调用 `match`。第一轮传入 `procKey`、`is64`，第三个参数 `modSet` 为 `nil`。如果没有适配器命中，核心会枚举模块，再把小写模块名集合传给各适配器进行第二轮匹配。

匹配逻辑建议：

- 按目标模拟器要求检查目标进程位数；
- 匹配准确的可执行文件名称或边界明确的名称模式；
- 必要时检查 `modSet` 中已知的模块名；
- 避免匹配 `QtWebEngineProcess.exe` 等通用辅助进程或其他共享进程。

### 单次识别与预览模式

界面中的 Auto Address 操作会调用 `scanOnce(true)`，将识别结果填入配置预览。适配器运行时则调用 `scanOnce(false)`，同步并应用最新区域。

建议在识别到有效区域时返回区域数量；没有可用游戏内存区域时返回 `0`。预览模式应尽量保持无副作用，不应留下过期符号，也不应意外激活映射。

## 4. 区域记录与扫描配置

当前核心提供的统一辅助函数为：

```lua
emurpm.syncAdapterRegions(adapter, regionList, scanOpts, previewOnly)
```

`regionList` 中的每个区域使用一个表描述：

```lua
{
    base   = hostBaseAddress,
    addr   = guestVirtualStart,
    size   = regionSizeOrNil,
    note   = "Main RAM",
    enable = true
}
```

当前核心对这些字段的处理规则：

- `base` 必须通过 `emurpm.isValidPtr` 校验。
- `addr` 默认 `0`。
- `size = nil` 表示使用映射器的无限范围处理方式。显式填写的 `size` 必须是正数。
- `note` 默认空字符串。
- `enable` 默认 `true`；只有明确设置为 `false` 才会禁用该区域。
- 区域数量不会超过核心硬上限 128。

当前扫描配置字段：

| 字段 | 核心中的含义 |
|---|---|
| `type3B` | 启用 3 Bytes 数值类型 |
| `be2` | 启用 2 Byte Big Endian 数值类型 |
| `be3` | 启用 3 Byte Big Endian 数值类型 |
| `be4` | 启用 4 Byte Big Endian 数值类型 |
| `floatBE` | 启用 Float Big Endian |
| `doubleBE` | 启用 Double Big Endian |
| `noFastScan` | 请求该配置关闭 Fast Scan |
| `ptrMode` | 提供适配器指针模式；当前核心接受 `0` 至 `3` |

建议参考内存模型最接近的已有适配器，不要凭经验猜测指针模式或字节序配置。配置时应考虑目标主机的指针表示方式和数据字节序。

## 5. 最小适配器骨架

以下仅展示代码结构，不是可以直接运行的模拟器适配器。开发者需要实现真实、经过校验的 `findHostBase()`，并将 Guest 地址布局替换为目标模拟器的真实值。

```lua
if not emurpm then return nil end

local adapter = {
    id       = "exampleemu",
    name     = "Example Emulator",
    version  = "0.1.0",
    priority = 100
}

local state = {
    timer = nil,
    lastPid = 0
}

local function findHostBase()
    -- 在这里实现目标模拟器专属的内存定位逻辑。
    return nil
end

function adapter.match(procKey, is64, modSet)
    if not is64 then return false end
    return procKey == "exampleemu.exe"
end

function adapter.scanOnce(previewOnly)
    local hostBase = findHostBase()
    if not emurpm.isValidPtr(hostBase) then
        return 0
    end

    local regions = {
        {
            base   = hostBase,
            addr   = 0x00000000, -- 替换为真实 Guest 起始地址
            size   = 0x00100000, -- 替换为经过校验的区域大小
            note   = "Example Main RAM",
            enable = true
        }
    }

    return emurpm.syncAdapterRegions(
        adapter,
        regions,
        { ptrMode = 0 },
        previewOnly == true
    )
end

function adapter.start()
    if getOpenedProcessID() == 0 then return end

    state.lastPid = getOpenedProcessID()
    adapter.scanOnce(false)

    state.timer = createTimer(getMainForm())
    state.timer.Interval = 1500
    state.timer.OnTimer = function()
        if emurpm.activeAdapter ~= adapter then
            if state.timer then state.timer.Enabled = false end
            return
        end
        pcall(adapter.scanOnce, false)
    end
end

function adapter.stop()
    if state.timer then
        pcall(function()
            state.timer.Enabled = false
            state.timer.destroy()
        end)
        state.timer = nil
    end
    state.lastPid = 0
    -- 清除适配器自己的缓存，并注销由本适配器创建的全部符号。
end

return adapter
```

## 6. 内存访问与符号管理

核心向内置适配器提供的辅助函数包括：

- `emurpm.isValidPtr(...)`：进行基础 Host 指针范围校验。
- `emurpm.withNativeMemory(function() ... end)`：映射层启用期间，如果适配器需要读取模拟器原生 Host 内存，可使用该函数执行读取。该函数必须在 Cheat Engine 主线程调用；它使用按线程生效的原生内存旁路，不是通用同步锁。
- `emurpm.regSym(name, address)`：根据地址是否有效注册或移除符号。
- `emurpm.T(...)` 和 `emurpm.TF(...)`：生成本地化日志文本。

从模拟器结构中读取的地址在完成校验前都应视为不可信数据。发布映射前应检查整数溢出、地址对齐、区域大小、预期内存属性以及结构之间的关系。不能仅凭某个看起来合理的指针就判定区域有效。

为每个适配器使用独立的符号前缀，维护完整的符号清单，并在游戏关闭和适配器停止时注销全部自有符号。不要删除 Cheat Engine、其他适配器或其他脚本创建的符号。

## 7. 游戏生命周期与清理

使用定时器的适配器应定期重新校验进程和游戏内存特征，并正确处理：

- CE 已附加，但游戏尚未启动；
- 先附加模拟器进程，再启动游戏；
- 返回游戏菜单或关闭游戏；
- 同一模拟器进程中加载另一款游戏；
- 模拟器进程退出或 CE 切换附加进程；
- Host 内存池迁移或重新分配。

检测到游戏关闭时，先清理适配器自有符号及缓存，再调用：

```lua
emurpm.onAdapterGameClosed(adapter)
```

不要继续使用上一款游戏的 Host 地址。`stop()` 被调用时，应销毁定时器并释放所有适配器自有资源。

## 8. 测试清单

提交前至少覆盖：

- 模拟器准确名称及构建版本；
- 目标进程位数；
- 游戏已运行时首次附加；
- 先附加进程、再启动游戏；
- 关闭游戏后重新启动另一款游戏；
- 重复寻址及 Host 地址迁移；
- 预览模式和正式 Apply 模式；
- 无效指针、缺失区域及异常游戏状态；
- CE 切换进程及适配器停止；
- 过期符号是否得到清理。

Pull Request 中应记录模拟器构建版本、Cheat Engine 版本及位数、测试游戏或测试标题、Windows 版本，以及相关 EmuRPM 日志。

## 9. 当前源码参考

- [适配器注册及核心辅助函数](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/core/mapper.lua)
- [Eden 适配器实现](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/eden.lua)
- [更新清单](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/manifest.txt)

相关页面：[内部架构概览](Architecture-Overview) · [语言包开发](Language-Pack-Development) · [贡献指南](Contributing-Guide)
