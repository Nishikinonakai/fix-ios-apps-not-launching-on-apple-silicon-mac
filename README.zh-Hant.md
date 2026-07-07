# 修復:iOS App 在 Apple Silicon Mac 上無法啟動(點擊毫無反應)

[English](README.md) | [简体中文](README.zh-Hans.md) | **繁體中文**

> **懶人包** —— 機器層級的 FairPlay 金鑰庫資料庫
> (`/private/var/db/fpsd/SC Info/SC Info.sidb`)損毀後,會讓**所有** iOS App
> 在啟動瞬間被核心無聲地終結;而 macOS 的自動修復機制永遠治不好它,因為它
> 反覆重寫的是同一個已損毀的檔案。解法:把那個資料夾改名移開,重新開機,
> 然後把 App **連點兩次**。不必重灌、不必關 SIP、不會遺失任何資料、完全可逆。

```bash
sudo mv "/private/var/db/fpsd/SC Info" "/private/var/db/fpsd/SC Info.bak-$(date +%Y%m%d)"
# 重新開機,然後連續啟動兩次你的 iOS App(第一次仍會失敗——這是預期行為)
```

這個 bug 在我的 M1 MacBook Pro 上潛伏了 **21 個月**(2024 年底 → 2026 年中),
撐過了 macOS 13 → 15 的大版本升級,和多種語言論壇上那些「無解」的討論串症狀
完全一致。如果你是從某個論壇串搜尋過來的:這大概率就是你要的答案,而且動手
之前可以先**驗證**自己是不是這個病 —— 見[確認你得的是這個病](#確認你得的是這個病)。

---

## 症狀

- 點擊(從 Mac App Store 安裝的)iOS/iPadOS App,**毫無反應**。圖示可能彈跳
  一下;沒有視窗、沒有錯誤訊息、什麼都沒有。
- 這台機器上**所有** iOS App 全部如此;一般 Mac App 一切正常。
- 從 App Store **下載** iOS App 沒問題 —— 只是下載完打不開。
- 常見招數全部無效:重裝 App、重開機、登出再登入 App Store、安全模式、
  新建使用者,甚至**升級 macOS 大版本**都沒用。
- Apple Music / Apple TV+ 的 DRM 播放一切正常(它們走的是另一條 FairPlay 通路)。
- 終端機執行 `open /Applications/你的iOSApp.app` 會印出:

  ```
  _LSOpenURLsWithCompletionHandler() failed with error -10671.
  ```

  (`-10671` 是 LaunchServices 的私有錯誤碼,公開標頭檔裡根本查不到 ——
  所以你怎麼搜都搜不到有用的結果。)

## 確認你得的是這個病

在終端機執行下面這行(多數情況不需要 sudo),然後點一次你的 iOS App:

```bash
/usr/bin/log stream --predicate 'eventMessage CONTAINS "FAIRPLAY" OR eventMessage CONTAINS "fairplayOpen" OR eventMessage CONTAINS "set_code_unprotect"'
```

> **注意要寫完整路徑 `/usr/bin/log`** —— 在 zsh(macOS 預設 shell)裡直接打
> `log` 會撞到 zsh 的**內建指令**,回報 `too many arguments`,讓你誤以為
> 日誌系統壞了。其實沒壞。

如果 App 死掉的瞬間你看到類似下面的訊息,就確診了:

```
kernel: (IOTextEncryptionFamily) AppleFairplayTextCrypterSession::fairplayOpen() failed, error -42005
kernel: set_code_unprotect: unable to create decrypter com.apple.unfree, kr=-536870207
kernel: proc 34844: set_code_unprotect() error 10 for file "YourApp"
launchd: ... xpcproxy exited due to EXEC_EXIT_REASON_FAIRPLAY_DECRYPT
```

白話翻譯:核心把你的 App 行程拉起來了,試著為它加密的執行檔開啟
FairPlay(App Store DRM)解密工作階段,失敗(`kr=-536870207` =
`kIOReturnNotPrivileged`),於是在行程誕生約 36 毫秒後將其擊殺。
這就是「點了沒反應」的真相。

## 修復方法

三步,可逆。已在 macOS 15 Sequoia(Apple Silicon)上驗證。

**第 1 步:把損毀的金鑰庫改名移開**(需要管理員密碼):

```bash
sudo mv "/private/var/db/fpsd/SC Info" "/private/var/db/fpsd/SC Info.bak-$(date +%Y%m%d)"
```

**第 2 步:重新開機。**

**第 3 步:啟動你的 iOS App —— 連點兩次。**

- 重開機後的**第一次**啟動仍會失敗。這是預期行為:這次失敗會觸發 macOS 的
  金鑰庫修復,而這一次 —— 壞檔已經不在了 —— 它會從 Apple 伺服器重建一份
  **全新的**金鑰庫(約需 10–30 秒;需要網路連線且已登入 App Store)。
- **第二次**啟動,成功。🎉

整台機器所有 iOS App 一次痊癒 —— 金鑰庫是全機共用的。如果個別 App 仍打不開,
等 30 秒再點一次(每個 App 的金鑰會在首次使用時補發),並確認你已登入
App Store。

### 還原(如果你需要)

```bash
sudo rm -rf "/private/var/db/fpsd/SC Info"        # 刪掉新重建的那個
sudo mv "/private/var/db/fpsd/SC Info.bak-YYYYMMDD" "/private/var/db/fpsd/SC Info"
```

一切正常之後,那個 `.bak` 資料夾(約 2 KB)隨時可以刪除。

## 病理分析(深入版)

App Store 的每一個 iOS App 都以 FairPlay 加密發行(bundle 裡的
`SC_Info/*.sinf` 檔案)。在 Apple Silicon Mac 上,核心會在 `exec` 時,用一個
機器層級金鑰庫資料庫裡的金鑰來解密 App 的執行檔:

```
/private/var/db/fpsd/
├── SC Info/SC Info.sidb   ← iOS App 金鑰庫(罪魁禍首)
├── adi/                   ← 媒體 DRM(Apple Music/TV+)—— 獨立通路
├── dvp/                   ← 裝置供裝(核心資料保險庫;連 root 都動不了,
│                            幸好也不需要動)
└── Library/Preferences/
```

當 `SC Info.sidb` 損毀時:

1. 核心建立不出解密器 → 約 36 毫秒內殺掉 App
   (`EXEC_EXIT_REASON_FAIRPLAY_DECRYPT`)。
2. 失敗事件通知 `appstoreagent`,它啟動金鑰庫修復:
   `[Repair] FairPlay sync keybag notification → Keybag refresh complete`。
3. 修復流程**重寫的還是那個壞資料庫**(每次啟動嘗試都能看到檔案 mtime 變化)
   —— 但它永遠變不回有效狀態。
4. 無限迴圈。系統*以為*自己修好了;每次啟動照死不誤。

這個架構也解釋了為什麼其他方法全都無效:

| 大家常試的 | 為什麼註定沒用 |
|---|---|
| 重裝 App | 動的是 App bundle,不是機器金鑰庫 |
| 登出/重新登入 App Store | 帳號層是健康的 —— 損毀在它下面一層 |
| 新建 macOS 使用者 | 金鑰庫是全機共用,不分使用者 |
| 安全模式 | 不會重建 `/private/var/db` |
| **升級 macOS 大版本** | 只替換*系統*卷宗;`/private/var/db` 在*資料*卷宗上,原樣保留 |
| 抹除後從備份還原 | 整卷還原可能把壞檔原樣帶回來 |
| 抹除後全新安裝 | **確實**有效 —— 論壇偶爾有人回報成功就是這個原因 —— 但為了一個 2 KB 的檔案動核彈,不值得 |

修復之後你能在日誌裡看到差異:修復後的第一次啟動回報 `-42004`(而不是
`-42005`),行程存活約 1.5 秒(而不是 36 毫秒)—— 重建正在進行;第二次啟動,
直接就跑起來了。

至於這個檔案最初是怎麼壞的?未知 —— 在我的機器上,周邊時間戳記指向 2024 年
9 月底的某一刻(可能是一次更新或斷電過程中的寫入中斷)。如果你找到可重現的
成因,歡迎開 issue。

## 常見問題

**安全嗎?**
安全。你改名的只是一份機器本地的 *DRM 金鑰快取*,macOS 會按需從 Apple 伺服器
重建它。不碰任何個人資料、App 資料、帳號狀態。指令是改名不是刪除,完全可逆。

**需要關 SIP 嗎?**
不需要。`SC Info` 是 `fpsd` 底下唯一 root 能移動的子目錄。(`fpsd` 根目錄和
`dvp` 是核心資料保險庫 —— 就算 root 去動也會回報 `Operation not permitted`。
幸好你根本不需要動它們。)

**會不會影響 Apple Music / TV+ 的授權?**
不會。媒體 DRM 走獨立的 `adi` 通路,本修復完全不碰它。(我的機器上,iOS App
全滅期間媒體 DRM 一直好好的 —— 這個反差本身就是個診斷線索。)

**適用哪些 macOS 版本?**
在 M1 Pro、macOS 15 Sequoia(15.7.7)上定位並驗證。相同的儲存與機制在
macOS 12–15+ 都存在;我這台機器的 bug 誕生於 macOS 13 Ventura、原樣活到 15,
所以解法應當跨版本適用。歡迎回報。

**我的日誌回報的是別的 FairPlay 錯誤 / 這個方法沒治好我。**
那你的金鑰庫多半是好的,你得的是別的病(例如真正的帳號問題、MDM 限制、或
非 App Store 來源的 App)。上面的診斷環節就是門檻:只有看到
`EXEC_EXIT_REASON_FAIRPLAY_DECRYPT` 才適用本修復。

## 這個 repo 的由來

2024 年 10 月前後,我的 M1 MacBook Pro 上的 iOS App 無聲無息地集體罷工。
一年後我想裝個新 App 卻發現打不開,才意識到*所有* iOS App 都打不開了。
英文、中文、日文論壇多年來都有一模一樣的症狀描述,唯一有人回報成功的
「解法」是抹盤重灌且不從備份還原。而真正的病因,是一個 2 KB 的損毀資料庫檔案。

診斷在一個晚上完成,由 [Claude Code](https://claude.com/claude-code)
(Claude Fable 5)主導:從 `open` 那個毫無用處的私有錯誤碼,到統一日誌鑑識、
取得核心擊殺原因,再逐一排除代理/帳號/SIP/iOSSupport 執行環境等假說,最終靠
時間戳記把壞檔逼出原形。本文件也與 Claude 合寫。

## 搜尋關鍵字

<sub>為了讓搜到這裡的人真的能搜到:</sub>

```
iOS App 在 Mac 上無法開啟 點擊沒反應 · Mac 打不開 iOS 應用程式 · M1 M2 M3 M4
執行 iPhone App 閃退 · iOS apps won't open on Mac ·
_LSOpenURLsWithCompletionHandler() failed with error -10671 ·
EXEC_EXIT_REASON_FAIRPLAY_DECRYPT ·
AppleFairplayTextCrypterSession::fairplayOpen() failed, error -42005 · -42004 ·
set_code_unprotect: unable to create decrypter com.apple.unfree ·
kr=-536870207 · SC Info.sidb · fpsd · iOSアプリ Macで起動しない
```

## 授權

[CC BY 4.0](LICENSE) —— 可自由轉載與改作,註明出處即可。
