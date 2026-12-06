# RESONA BOX MIDI 對照表

**1oopsX3 第三方 App 作者：K1**

適用於在 RESONA BOX 安裝的 1oopsX3 0.3.29，音源版本為 CarLoop Library 0.3.3。通道、音符、CC 及數值使用十進位。

## 快速開始

- **用電腦接駁**：把 MIDI 控制器和 RESONA BOX 連到電腦，在 DAW 或 MIDI 路由工具將控制器設為 MIDI 輸入，將 RESONA BOX 設為 MIDI 輸出。
- **直接接駁**：USB 直連需要有能轉送 MIDI 的 USB Host。BLE MIDI 直連則需要兩台裝置的連線角色相容，並先在 RESONA BOX 開啟 BT。雙機實測使用 NEXFOOT，其他品牌的直連相容性依裝置而定。

| 通道 | RESONA BOX 軌道 | 傳送 |
| --- | --- | --- |
| 1 | 鼓 | Note 36 低鼓、38 軍鼓、42 閉鈸、46 開鈸 |
| 2 | Bass | Note On／Off，例如 Note 36 |
| 3 | Chord | Note On／Off，例如 Note 60。音符指定根音，音色決定和弦類型 |
| 4 | Lead | Note On／Off，例如 Note 72 |

按下送 Note On，放開送 Note Off 或力度為 0 的 Note On。先用通道 1、Note 36、力度 100 試低鼓。通道 2–4 的普通 Note 各使用一個聲部，音高限制在 MIDI 12–100。

0.3.29 以 Note On 的非零力度作觸發，實際發聲與錄下的力度使用 RESONA BOX 的槽位設定。不同的非零力度數字會觸發同一槽位力度。

## 進階 CC

以下 CC 都用通道 1–4。每列依序對應槽位 A、B、C、D。

| CC | 數值 | 功能 |
| --- | --- | --- |
| 16–19 | 相對值。右轉一格送 1，左轉一格送 127。0 和 64 不變 | 鼓組調各槽力度。旋律組調各槽音高。通用模式下也會改變該通道普通 Note On 的移調 |
| 20–23 | 按下送 1–127，放開送 0 | 以槽位目前的設定演奏。可錄入 Loop |
| 24–27 | 0–31 | 選擇對應槽位音色 |
| 28–31 | 0–31 | 試聽對應槽位的指定音色。試聽不寫入 Loop |

一般控制器以標準 Note／CC 演奏。播放、錄音、暫停由 RESONA BOX 旋鈕操作。NEXFOOT 的畫面、狀態與燈光回饋使用 1oopsBoons 聯動協定。此版未實作通用 MIDI CC 控制播放、錄音、暫停，或以外部 MIDI Clock 驅動 Loop。
