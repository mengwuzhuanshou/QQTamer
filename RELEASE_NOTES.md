## v1.4.95（versionCode 100）

> 汇总 v1.1.5 之后所有设备版迭代。宿主：Play 版 QQ 8.2.11（versionCode 1380）；NT 9.3.x 为兼容组。
> Cumulative release of all device builds since v1.1.5. Host: Play QQ 8.2.11 (versionCode 1380); NT 9.3.x is the compatibility line.

- **转发与消息**：合并转发/嵌套转发预加载与重试、单会话分页（本地加宽，不动服务端请求）、气泡换行修复。
- **图片**：全原图档（气泡/查看器，按原图长边钳制显示盒）、图片预加载、缩略图放大。
- **Play 8.2.11 专修**：夜间模式主题一键修复（9 套主题 + currentThemeId 回写）、主题下载修复、升级守卫、分享卡片/跳转与视频地址 host 修正。
- **省电与系统框架**：保留原有后台收敛；新增 system_server 夜间收敛（闹钟/WakeLock/后台服务，默认关，需重启）与 doze 白名单一键移除（需 root）。
- **厂商推送注入**：荣耀/小米/OPPO 已实机，vivo 无设备未实证；纯 LSP 注入，不重签宿主。

---

Release v1.1.3（versionCode 5）

⚠ AI-generated module / 本模块由 AI 生成，代码未经人工长期审计，请自行评估风险。

## 更新内容 / What's new

- **更换签名密钥**：旧签名密钥密码曾泄露，已废弃并换新钥重新签名；
  与 1.1.2 及更早版本签名不兼容，安装前请先卸载旧版本。
  **Re-signed with a fresh key** (the previous key's password was leaked and is
  now retired). The new signature is incompatible with older builds — uninstall
  the old module before installing this one.
- 墓碑模式新增「保留消息推送保活」开关（默认开）：MSF/推送服务/推送唤醒锁豁免，收消息不受影响
  Tombstone mode now keeps message-push alive (on by default): MSF, push services and
  push wake-locks are exempt from background trimming.
- WakeLock 豁免判定加实例级缓存，省去重复反射 / per-instance wakelock-exempt cache.
- 前后台转换日志改为每冷启动各记一次，QQ 频繁切换不再刷日志 / foreground/background
  transition logs are now one-shot per cold start.
- 构建引擎统一到工作区共享构件 common/，仓库不含任何本地路径与密钥
  Build engine consolidated into shared common/; no local paths or keys in the repo.

## 环境要求 / Requirements

- 已 root + Zygisk + LSPosed / rooted device with Zygisk + LSPosed
- QQ 9.3.x（实测 9.3.35 / versionCode 15560）

安装后请在 LSPosed 勾选作用域「QQ(com.tencent.mobileqq)」并强制停止 QQ 后重开。
After install, select the QQ scope in LSPosed, then force-stop and reopen QQ.