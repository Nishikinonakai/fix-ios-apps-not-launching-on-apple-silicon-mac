# 修复:iOS App 在 Apple Silicon Mac 上无法启动(点击毫无反应)

[English](README.md) | **简体中文** | [繁體中文](README.zh-Hant.md)

> **太长不看** —— 机器级 FairPlay 密钥库数据库
> (`/private/var/db/fpsd/SC Info/SC Info.sidb`)损坏后,会让**所有** iOS App
> 在启动瞬间被内核静默杀死;而 macOS 的自动修复机制永远治不好它,因为它反复
> 重写的是同一个已损坏的文件。修法:把那个文件夹改名移开,重启,然后把 App
> **连点两次**。不用重装系统、不用关 SIP、不丢任何数据、完全可逆。

```bash
sudo mv "/private/var/db/fpsd/SC Info" "/private/var/db/fpsd/SC Info.bak-$(date +%Y%m%d)"
# 重启,然后连续启动两次你的 iOS App(第一次仍会失败——这是预期行为)
```

这个 bug 在我的 M1 MacBook Pro 上潜伏了 **21 个月**(2024 年底 → 2026 年中),
扛过了 macOS 13 → 15 的大版本升级,和多个语言的论坛里那些"无解"的帖子症状
完全一致。如果你是从某个论坛帖子搜过来的:这大概率就是你要的答案,而且动手
之前可以先**验证**自己是不是这个病 —— 见[确认你得的是这个病](#确认你得的是这个病)。

---

## 症状

- 点击(从 Mac App Store 安装的)iOS/iPadOS App,**毫无反应**。图标可能弹跳
  一下;没有窗口、没有报错、什么都没有。
- 这台机器上**所有** iOS App 全部如此;普通 Mac App 一切正常。
- 从 App Store **下载** iOS App 没问题 —— 只是下载完打不开。
- 常规办法全部无效:重装 App、重启、退出并重新登录 App Store、安全模式、
  新建用户,甚至**升级 macOS 大版本**都没用。
- Apple Music / Apple TV+ 的 DRM 播放一切正常(它们走的是另一条 FairPlay 通路)。
- 终端里执行 `open /Applications/你的iOSApp.app` 会打印:

  ```
  _LSOpenURLsWithCompletionHandler() failed with error -10671.
  ```

  (`-10671` 是 LaunchServices 的私有错误码,公开头文件里根本查不到 ——
  所以你怎么搜都搜不到有用的结果。)

## 确认你得的是这个病

在终端运行下面这行(多数情况不需要 sudo),然后点一次你的 iOS App:

```bash
/usr/bin/log stream --predicate 'eventMessage CONTAINS "FAIRPLAY" OR eventMessage CONTAINS "fairplayOpen" OR eventMessage CONTAINS "set_code_unprotect"'
```

> **注意要写完整路径 `/usr/bin/log`** —— 在 zsh(macOS 默认 shell)里直接敲
> `log` 会命中 zsh 的**内建命令**,报 `too many arguments`,让你误以为日志
> 系统坏了。其实没坏。

如果 App 死掉的瞬间你看到类似下面的行,就确诊了:

```
kernel: (IOTextEncryptionFamily) AppleFairplayTextCrypterSession::fairplayOpen() failed, error -42005
kernel: set_code_unprotect: unable to create decrypter com.apple.unfree, kr=-536870207
kernel: proc 34844: set_code_unprotect() error 10 for file "YourApp"
launchd: ... xpcproxy exited due to EXEC_EXIT_REASON_FAIRPLAY_DECRYPT
```

翻译成人话:内核把你的 App 进程拉起来了,试图为它加密的可执行文件打开
FairPlay(App Store DRM)解密会话,失败(`kr=-536870207` =
`kIOReturnNotPrivileged`),于是在进程出生约 36 毫秒后将其击杀。
这就是"点了没反应"的真相。

## 修复方法

三步,可逆。在 macOS 15 Sequoia(Apple Silicon)上验证通过。

**第 1 步:把损坏的密钥库改名移开**(需要管理员密码):

```bash
sudo mv "/private/var/db/fpsd/SC Info" "/private/var/db/fpsd/SC Info.bak-$(date +%Y%m%d)"
```

**第 2 步:重启。**

**第 3 步:启动你的 iOS App —— 连点两次。**

- 重启后的**第一次**启动仍然失败。这是预期行为:这次失败会触发 macOS 的
  密钥库修复,而这一次 —— 坏文件已经不在了 —— 它会从 Apple 服务器重建一份
  **全新的**密钥库(约需 10–30 秒;需要联网且已登录 App Store)。
- **第二次**启动,成功。🎉

全机所有 iOS App 一次性痊愈 —— 密钥库是整台机器共用的。如果个别 App 仍然
打不开,等 30 秒再点一次(每个 App 的密钥在首次使用时补发),并确认你登录着
App Store。

### 回滚(如果你需要)

```bash
sudo rm -rf "/private/var/db/fpsd/SC Info"        # 删掉新重建的那个
sudo mv "/private/var/db/fpsd/SC Info.bak-YYYYMMDD" "/private/var/db/fpsd/SC Info"
```

一切正常后,那个 `.bak` 文件夹(约 2 KB)可以随时删掉。

## 病理分析(深入版)

App Store 的每一个 iOS App 都是 FairPlay 加密分发的(bundle 里的
`SC_Info/*.sinf` 文件)。在 Apple Silicon Mac 上,内核会在 `exec` 时用一个
机器级密钥库数据库里的密钥来解密 App 的可执行文件:

```
/private/var/db/fpsd/
├── SC Info/SC Info.sidb   ← iOS App 密钥库(罪魁祸首)
├── adi/                   ← 媒体 DRM(Apple Music/TV+)—— 独立通路
├── dvp/                   ← 设备供给(内核数据保险库;root 都动不了,
│                            好在也不需要动)
└── Library/Preferences/
```

当 `SC Info.sidb` 损坏时:

1. 内核创建不出解密器 → 约 36 毫秒内杀死 App
   (`EXEC_EXIT_REASON_FAIRPLAY_DECRYPT`)。
2. 失败事件通知 `appstoreagent`,它启动密钥库修复:
   `[Repair] FairPlay sync keybag notification → Keybag refresh complete`。
3. 修复流程**重写的还是那个坏数据库**(每次启动尝试都能看到文件 mtime 变化)
   —— 但它永远变不回有效状态。
4. 无限循环。系统*以为*自己修好了;每次启动照死不误。

这个架构也解释了为什么别的办法全都无效:

| 大家常试的 | 为什么注定没用 |
|---|---|
| 重装 App | 动的是 App bundle,不是机器密钥库 |
| 退出/重登 App Store | 账户层是健康的 —— 损坏在它下面一层 |
| 新建 macOS 用户 | 密钥库是全机共享的,不分用户 |
| 安全模式 | 不会重建 `/private/var/db` |
| **升级 macOS 大版本** | 只替换*系统*卷;`/private/var/db` 在*数据*卷上,原样保留 |
| 抹掉后从备份恢复 | 整卷恢复可能把坏文件原样带回来 |
| 抹掉后全新安装 | **确实**有效 —— 论坛偶尔有人报告成功就是这个原因 —— 但为一个 2 KB 的文件动核弹,不值 |

修复之后你能在日志里看到差异:修复后的第一次启动报 `-42004`(而不是
`-42005`),进程存活约 1.5 秒(而不是 36 毫秒)—— 重建正在发生;第二次启动,
直接就跑起来了。

至于这个文件最初是怎么坏的?未知 —— 在我的机器上,周边时间戳指向 2024 年
9 月底的某一刻(可能是一次更新或断电过程中的写入中断)。如果你找到了可复现
的成因,欢迎开 issue。

## 常见问题

**安全吗?**
安全。你改名的只是一份机器本地的 *DRM 密钥缓存*,macOS 会按需从 Apple 服务器
重建它。不碰任何个人数据、App 数据、账户状态。命令是改名不是删除,完全可逆。

**需要关 SIP 吗?**
不需要。`SC Info` 是 `fpsd` 下面唯一一个 root 能移动的子目录。(`fpsd` 根目录
和 `dvp` 是内核数据保险库 —— 就算 root 去动也会报 `Operation not permitted`。
好在你根本不需要动它们。)

**会不会影响 Apple Music / TV+ 的授权?**
不会。媒体 DRM 走独立的 `adi` 通路,本修复完全不碰它。(我的机器上,iOS App
全灭期间媒体 DRM 一直好好的 —— 这个反差本身就是个诊断线索。)

**适用哪些 macOS 版本?**
在 M1 Pro、macOS 15 Sequoia(15.7.7)上定位并验证。相同的存储和机制在
macOS 12–15+ 上都存在;我这台机器的 bug 诞生于 macOS 13 Ventura、原样活到
15,所以修法应当跨版本适用。欢迎反馈。

**我的日志报的是别的 FairPlay 错误 / 这个方法没治好我。**
那你的密钥库多半是好的,你得的是别的病(比如真正的账户问题、MDM 限制、或者
非 App Store 渠道的 App)。上面的诊断环节就是门槛:只有看到
`EXEC_EXIT_REASON_FAIRPLAY_DECRYPT` 才适用本修复。

## 这个 repo 的来历

2024 年 10 月前后,我的 M1 MacBook Pro 上的 iOS App 悄无声息地全体罢工。
一年后我想装个新 App 却发现打不开,才意识到*所有* iOS App 都打不开了。
英文、中文、日文论坛里多年来都有一模一样的症状描述,唯一有人报告成功的
"解法"是抹盘重装且不从备份恢复。而真正的病因,是一个 2 KB 的损坏数据库文件。

诊断在一个晚上完成,由 [Claude Code](https://claude.com/claude-code)
(Claude Fable 5)主导:从 `open` 那个毫无用处的私有错误码,到统一日志取证、
拿到内核击杀原因,再逐一排除代理/账户/SIP/iOSSupport 运行时等假说,最终靠
时间戳把坏文件逼出原形。本文档也与 Claude 合写。

## 搜索关键词

<sub>为了让搜到这里的人真的能搜到:</sub>

```
iOS App 在 Mac 上无法打开 点击没反应 · Mac 打不开 iOS 应用 · M1 M2 M3 M4
运行 iPhone 应用闪退 · iOS apps won't open on Mac ·
_LSOpenURLsWithCompletionHandler() failed with error -10671 ·
EXEC_EXIT_REASON_FAIRPLAY_DECRYPT ·
AppleFairplayTextCrypterSession::fairplayOpen() failed, error -42005 · -42004 ·
set_code_unprotect: unable to create decrypter com.apple.unfree ·
kr=-536870207 · SC Info.sidb · fpsd · iOSアプリ Macで起動しない
```

## 许可

[CC BY 4.0](LICENSE) —— 可自由转载与改编,注明出处即可。
