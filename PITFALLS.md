# 踩坑记录 / Pitfalls（QQTamer）

> 构建 QQTamer 与逆向 QQ 9.3.35 过程中真实踩过的坑；通用构建坑在共享构件
> `common/` 的文档里，不在此重复。构建管线见 `common/builder.py`。

## 1. 40 个 dex 找锚点的正确姿势

1. 直接解析 dex 二进制抽字符串表：header 偏移 56/60 = string_ids_size/off，
   64/68 = type_ids，96/100 = class_defs；uleb128 读长度后跟 MUTF-8 至 0x00。
2. 按 class_def → type_id → descriptor 建 descriptor 到 dex 的索引（JSON），
   之后关键词秒查某类定义在哪个 dex。
3. 字符串命中不等于类在该 dex（引用串也会出现），**必须用索引核对定义位置**
   再决定反编译谁。
4. 大 dex 用 jadx 整体反编译（10MB 约 3 分钟）比反复 `--single-class` 省事，
   输出当资料库 grep。
5. 扫描器每个 dex 打一行计数并 flush。拿到静默无输出、exit 0、无 traceback 的
   脚本，先原样重写再调试——曾有脚本自身损坏，重写同一逻辑才出结果。

## 2. 别信方法名猜语义：c.m/c.n 差点被当成缓存写入钩掉

vassplash/common 的 `c.m(nr2.a)` / `c.n(nr2.a)` 从签名看极像缓存广告 bean，
反编译后实际是 C2S / beacon 上报函数；真正的缓存读取是 `c.a(String,Set)`。
教训：**钩子锚点必须读过方法体**，否则要么无效要么误伤。

## 3. 编译桩接口方法必须与运行时逐一对应

`Application.ActivityLifecycleCallbacks` 桩若只声明部分方法，匿名实现类能编过，
但 ART 加载时因未实现全部抽象方法直接被拒（注册回调即炸）。桩要把
onCreated/Started/Resumed/Paused/Stopped/SaveInstanceState/Destroyed 七个全声明。
同类问题：XSharedPreferences 桩缺 `contains()` 编译期就报；XposedHelpers 缺
`callStaticMethod` 同理。桩统一补在共享构件 `build-stub/`，全局生效。

## 4. QFix 重定向中心是热更的单点咽喉（且构造性安全）

每个补丁类的范式都是 `IPatchRedirector r = $redirector_;` 然后
`r == null || !r.hasPatch(id)` 就走原逻辑——把
`PatchRedirectCenter.getRedirector(int)` 钩成返回 null 即可让全部热修补丁退化
基线，无需逐类去补。前提是宿主确实全员空安全：抽查 5 处以上再上。副作用：
QQBeaconReport 上报的 `param_patch_version` 恒为初始值（对本模块反而是伪装加分）。

## 5. 检测对抗的最小面原则

QQ 9.3.35 对 Xposed 的检测只有一处被实证：崩溃诊断里
`PackageUtil.isAppInstalled(ctx, de.robv.android.xposed.installer)` 的结果拼进
上报串。清洗这一个入口即可让报告变干净。**不要**去钩 PackageManager 全家桶
（面大、易碎、易被统计出异常）。

## 6. 构建流水线复用清单（统一走共享构件）

新模块工程 = 拷 `module_conf.py` 模板 + `tools/build_module.py` 薄入口（内容
固定），图标放 `tools/icon/ic_launcher.png`；编译桩 / axml_writer / arsc_builder
/ builder.py 统一在共享构件 `common/`（`MB_TOOLS` 指向），工程不再自带副本。
引擎一次构建约 30 秒。产物自检：zip 条目、dex 类名、invokedynamic 应为 0、
arsc 对齐。

## 7. LSPosed 下用宿主 classloader 解析框架类必挂：类名被改写

`XposedHelpers.findClass("android.app.ContextWrapper", 宿主CL)` 在 LSPosed v2
环境里把框架类名改写为 `android$app$ContextWrapper` 再查找 →
ClassNotFoundError。Hook 框架类一律**直接引用 .class**（如
`android.content.ContextWrapper.class`，编译桩补一个即可），不要按名字 findClass。
本模块两处服务过滤器（PowerSaver / HotfixGuard）就是这么修复的，修复前静默
失败、修复后立即 armed。

## 8. LSPosed 配置库与 SELinux

- 配置 = `/data/adb/lspd/config/modules_config.db`（SQLite，三表：modules /
  modules_state / scope）；改启用与作用域 = 插三行 + `PRAGMA
  wal_checkpoint(TRUNCATE)`，daemon 按进程启动读配置。**优先用 LSPosed 管理器
  UI**；直接替换 daemon 正在使用的 db 有风险——曾观察到 daemon 重建配置、模块
  启用状态丢失。必须直接改库时先停 daemon 或整机重启，并先备份。
- SELinux Enforcing 下对 `system_file` 现有文件的 open-write 可能被拒
  （cp/mv 覆盖 Permission denied），但可建新文件、可 unlink。不要为此长期关闭
  SELinux；调试完恢复 enforcing。
- 拉二进制文件时不要用文本重定向（PowerShell `>` 等会按文本编码破坏文件）。

## 9. 设备验证纪律

- `XposedBridge.log` 只进 LSPosed verbose 日志，`android.util.Log` 进 logcat，
  双通道都在用；排查先确认看的是哪一路。
- 标准循环：覆盖安装（只 `-r`，绝不卸载）→ 强制停止 QQ → 启动 → 等 12~15s →
  grep 日志确认 `armed` / 命中计数。
- LSPosed 注入偶发丢失（daemon binder ENOSPC）：冷启后无新会话日志就再杀再启
  一次；日志里的 `!!! FAILED BINDER TRANSACTION !!!`（JavaBinder）是 daemon
  ENOSPC 老毛病，与模块无关。
