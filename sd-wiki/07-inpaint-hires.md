\# 局部重繪與高解析度修復



\## 一句話定義

針對局部區域修改、高解析度放大與邊界融合的進階工作流（Inpaint 與 Hires.fix）。



\## 解決什麼問題

\- 整張圖構圖與畫風都滿意，唯獨手部、臉部、服裝或局部物件有瑕疵，重抽整張成本太高。

\- 直接拉高解析度出圖容易出現雙頭、肢體重疊或顯存不足。



\## 核心運作邏輯

1\. \*\*Inpaint（局部重繪）\*\*：以遮罩（Mask）框出需修改區域，僅在遮罩範圍內重新去噪並與周圍像素融合。

2\. \*\*Hires.fix（高解析度修復）\*\*：先在較低基礎解析度生成穩定構圖，再放大潛在空間或影像並進行二次去噪補細節。

3\. 透過邊緣羽化（Mask Blur）與裁切填充（Padding）避免修補處出現明顯接縫。



\## 關鍵參數表



| 參數 / 選項 | 數值 / 範圍 | 作用與影響 | 調校與避坑 |

| :--- | :--- | :--- | :--- |

| Mask Blur | 像素值（常見 `4 \~ 16`） | 羽化遮罩邊緣，讓重繪區域與周圍自然過渡 | 設為 `0` 容易在修補邊界看到生硬接縫；過大則修改範圍擴散過廣 |

| Inpaint Area | `Whole picture` / `Only masked` | `Whole picture` 看全圖上下文；`Only masked` 只針對遮罩區域放大重算 | 改小細節（如手、眼、配件）常用 `Only masked`，細節密度更高 |

| Only masked padding pixels | 像素值（常見 `32 \~ 128`） | 在 `Only masked` 模式下額外帶入的周圍像素邊界 | 設太小會缺乏周圍光影與結構參考，導致修出來的東西跟周圍脫節 |

| Masked content | `fill` / `original` / `latent noise` / `latent nothing` | 遮罩區初始填滿方式 | 換物件/大改形狀常用 `fill` 或 `latent noise`；微調保留原結構常用 `original` |

| Hires.fix Upscaler | 放大演算法（ESRGAN / R-ESRGAN 等） | 放大階段使用的升頻器 | 先確認基礎圖構圖正確再啟用，避免把錯誤構圖放大成高解析度錯誤 |

| Denoising strength | `0.0 \~ 1.0` | 控制重繪或放大時對原畫面的改動幅度 | `Hires.fix` 常見 `0.35 \~ 0.6`；太高會把原本畫對的地方改掉，太低則補不出細節 |

| Upscale by | 倍數（如 `1.5` \~ `2.0`） | 設定高解析度放大的倍率 | 倍數越高 VRAM 需求急遽上升，需配合可用顯存與步數調整 |



\## 常見坑點與排查

\- \*\*局部重繪後出現明顯方塊邊界或色差\*\*：`Mask Blur` 過小、`Only masked padding pixels` 不足，或 `Denoising strength` 與 Prompt 落差太大 → 增加 `Mask Blur` 與 padding 像素，並調整重繪 Prompt 對齊周圍畫面。



\## 相關節點

\- \[\[02-sampler-cfg-seed]]

\- \[\[03-controlnet-core]]

\- \[\[08-vram-performance]]

