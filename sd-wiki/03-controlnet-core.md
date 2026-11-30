\# ControlNet 核心控制參數與執行模式



\## 一句話定義

將外部結構、線條、深度或骨架條件注入擴散模型去噪過程的精準控制中樞。



\## 解決什麼問題

\- 純靠文字 Prompt 無法穩定控制人物動作、視角、物件位置或線稿輪廓。

\- 控制過強導致畫面僵硬像描圖，或控制過弱導致畫面跑偏、失去參考約束。



\## 核心運作邏輯

1\. 輸入參考圖後，由 Preprocessor 抽取條件特徵圖（若輸入已是條件圖，可選 `none` 跳過）。

2\. 在去噪過程中，依 `Starting Control Step` 與 `Ending Control Step` 決定介入區間，並由 `Control Weight` 調整影響強度。

3\. 透過 `Control Mode` 協調 ControlNet 與 Prompt 優先級，並以 `Resize Mode` 處理長寬比差異。



\## 關鍵參數表



| 參數 / 選項 | 數值 / 範圍 | 作用與影響 | 調校與避坑 |

| :--- | :--- | :--- | :--- |

| Enable | 開 / 關 | 啟用或停用該 ControlNet 單元 | 排查異常時逐一關閉定位干擾源 |

| Pixel Perfect | 開 / 關 | 自動對齊預處理器解析度與目標生成尺寸 | 建議開啟，避免邊緣錯位或細節流失 |

| Allow Preview | 開 / 關 | 預覽抽取出的條件圖 | 出圖前先看預覽；條件圖已糊或雜訊多時先修輸入 |

| Control Weight | `0.0 \~ 2.0`（常見 `0.5 \~ 1.0`） | 控制條件圖拉扯畫面的強度 | 骨架/線稿常從 `0.7 \~ 0.9` 試起；過高易死板，過低易漂移 |

| Starting Control Step | `0.0 \~ 1.0`（預設 `0.0`） | 條件開始介入的去噪進度比例 | 預設 `0.0` 從頭鎖定構圖；需先鋪底色可微調 |

| Ending Control Step | `0.0 \~ 1.0`（常見 `0.6 \~ 1.0`） | 條件停止介入的去噪進度比例 | 提早結束（如 `0.6 \~ 0.8`）有助於保留自然光影與細節 |

| Control Mode | `Balanced` / `My Prompt is More Important` / `ControlNet is More Important` | 協調 Prompt 與 ControlNet 的衝突權重 | 偏重 Prompt 變化選 `My Prompt is More Important`；嚴格貼合條件選 `ControlNet is More Important` |

| Resize Mode | `Just Resize` / `Crop and Resize` / `Resize and Fill` | 參考圖與目標尺寸比例不同時的適配方式 | 比例相近用 `Just Resize`；怕裁切主體用 `Resize and Fill`；填滿畫面用 `Crop and Resize` |



\## 常見坑點與排查

\- \*\*畫面僵硬、像描圖或邊緣生硬\*\*：`Control Weight` 與 `Ending Control Step` 都拉滿（如皆為 `1.0`）→ 將 `Ending Control Step` 降至 `0.7 \~ 0.85` 並適度下調權重。



\## 相關節點

\- \[\[04-preprocessors-line]]

\- \[\[05-preprocessors-space]]

\- \[\[06-openpose-dwpose]]

\- \[\[08-vram-performance]]

