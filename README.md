# Operating System Lab｜作業系統互動模擬器

**線上成果（GitHub Pages）：** https://jan20060714-bit.github.io/unknown-OSHW/

三個可以在瀏覽器操作的作業系統模擬器：CPU 排程、程序同步、頁面置換。使用 HTML、CSS 與 JavaScript 製作，沒有使用外部套件，下載後直接開啟 `index.html` 也能執行。

## 已實作功能

| 任務 | 功能 |
|---|---|
| Task 1 CPU Scheduling | 自訂 1～8 個程序的 Arrival Time、Burst Time；FCFS、SJF（非搶先）、RR；可調 Time Quantum；Gantt Chart；平均 Waiting Time 與 Turnaround Time |
| Task 2 Process Synchronization | 2～4 個 Thread 共用 counter；逐步選擇 Thread 執行 LOAD／ADD／STORE；顯示共享值與各 Thread 暫存值；無鎖與 Mutex 兩種模式 |
| Task 3 Page Replacement | 自訂 Reference String 與 1～8 個 Frame；FIFO、LRU、Clock；每次存取後的 Frame 內容；Page Hit 與 Page Fault 次數 |

## 操作方式

1. **Task 1**：修改左側的程序參數，選擇演算法，按「播放」或「下一步」觀察過程。
2. **Task 2**：選擇無鎖或 Mutex，按各 Thread 的按鈕執行下一個指令，也可以使用「自動執行」。
3. **Task 3**：輸入 Reference String 與 Frame 數量，選擇演算法，用播放列逐步查看。

### 模擬規則

- SJF 的 Burst 相同時，先比到達時間，再比輸入順序。
- RR 中，新程序到達與時間配額用完同時發生時，新程序先進入 Ready Queue。
- 不計 Context Switch 的時間。
- Mutex 釋放時，直接交給等待佇列中的第一個 Thread。
- Clock 載入新頁面時，Reference bit 設為 1。

## 創意設計

- **每一步都說明原因**：不只顯示結果，也說明為什麼選這個程序、為什麼換出這一頁。
- **Task 1**：Ready Queue 逐步變化，並用同一組輸入比較三種演算法，可觀察護送效應。
- **Task 2**：在無鎖與 Mutex 下跑相同的交錯順序，結果並列比較；標示鎖持有者與等待佇列，發生 Lost Update 時立即指出原因；可復原一步，嘗試不同順序。
- **Task 3**：加入 Clock 演算法；列出 1～8 個 Frame 的 Page Fault 次數，並自動找出 Belady 異常。

## 測試紀錄

下表的實際結果來自核心邏輯測試與模擬器畫面。

### Task 1（平均 Waiting Time）

| 輸入（Arrival, Burst） | 演算法 | 預期 | 實際 |
|---|---|---|---|
| P1(0,7) P2(2,4) P3(4,1) P4(5,4) | FCFS | 4.75 | 4.75 |
| 同上 | SJF | 4.00 | 4.00 |
| 同上 | RR，q=2 | 5.00 | 5.00 |
| 同上 | RR，q=4 | 4.50 | 4.50 |
| P1(0,24) P2(0,3) P3(0,3) | FCFS | 17.00 | 17.00 |
| 同上 | SJF | 3.00 | 3.00 |
| 同上 | RR，q=2 | 6.33 | 6.33 |
| 同上 | RR，q=4 | 5.67 | 5.67 |

### Task 2（兩個 Thread，counter 初值 0）

| 模式 | 執行順序 | 預期 | 實際 |
|---|---|---|---|
| 無鎖 | T1 LOAD → T2 LOAD → T1 ADD → T1 STORE → T2 ADD → T2 STORE (lost update) | 1 | 1 |
| 無鎖 | T1 全部完成後才執行 T2 | 2 | 2 |
| Mutex | 輪流各走一步 | 2 | 2 |

### Task 3

| Reference String | Frame | 演算法 | 預期 Hit／Fault | 實際 Hit／Fault |
|---|---|---|---|---|
| 1 2 3 4 1 2 5 1 2 3 4 5 | 3 | FIFO | 3／9 | 3／9 |
| 同上 | 3 | LRU | 2／10 | 2／10 |
| 同上 | 4 | FIFO | 2／10 | 2／10 |
| 同上 | 4 | LRU | 4／8 | 4／8 |
| 7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1 | 3 | FIFO | 5／15 | 5／15 |
| 同上 | 3 | LRU | 8／12 | 8／12 |

FIFO 與 LRU 在以上輸入的結果都不同。第一組序列的 FIFO 從 3 個 Frame 增加到 4 個時，Fault 由 9 次變成 10 次，為 Belady 異常。

## AI 使用說明

- **工具**：Claude Code（Claude Opus 5.6）
- **用途**：整理作業需求、產生第一版程式碼與介面、進行初步測試、撰寫本文件初稿。
- **自行修改的內容**：【待填】
- **自行驗證的內容**：【待填】

## 參考資料

- [NITK OS Simulator v2](https://rvbilimagga.github.io/OS-simulator-v2/)：課程提供的參考作品，未複製其程式碼。
- 未使用外部程式碼、套件或圖片。
