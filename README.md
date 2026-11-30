# SD WebUI + ControlNet 教學簡報與 LLM Wiki

本專案以 **SD WebUI 與 ControlNet 實作及最佳化** 為主題建立結構化 LLM Wiki 知識庫，並以此為來源製作可實際瀏覽的零基礎教學型 HTML 簡報。

## 線上簡報連結

- **教學 HTML 簡報**：[https://wen-bing19.github.io/html-sd-wki/sd-controlnet-tutorial.html](https://wen-bing19.github.io/html-sd-wki/sd-controlnet-tutorial.html)
- **GitHub 儲存庫**：[https://github.com/Wen-Bing19/html-sd-wki](https://github.com/Wen-Bing19/html-sd-wki)

## 專案目錄結構

```text
html-sd-wki/
├── README.md
├── sd-controlnet-tutorial.html
└── sd-wiki/
    ├── 01-checkpoint-lora.md
    ├── 02-sampler-cfg-seed.md
    ├── 03-controlnet-core.md
    ├── 04-preprocessors-line.md
    ├── 05-preprocessors-space.md
    ├── 06-openpose-dwpose.md
    ├── 07-inpaint-hires.md
    └── 08-vram-performance.md
```

## 1. LLM Wiki 主題與建立方式

- **主題範圍**：聚焦於 SD WebUI 與 ControlNet 在日常實作、參數調校、局部重繪/放大與低 VRAM 環境穩定推論下的可重現知識。
- **建立原則**：採用「先討論、後生成」與「結構化節點」設計，每個節點獨立成篇並透過雙向連結串聯，作為產出教學內容的唯一事實來源。

## 2. 教學 HTML 簡報內容摘要

簡報共 7 頁，面向原本不熟悉 SD WebUI 與 ControlNet 的學習者，以白話比喻搭配核心參數與避坑判準循序說明：

1. **入門總覽**：純文字提示詞與 ControlNet 輔助控圖的差異。
2. **模型與提示詞分工**：Checkpoint、LoRA 權重與 Prompt 權重調控。
3. **基礎生成參數**：Sampler、Steps、CFG Scale 與 Seed 的角色。
4. **ControlNet 核心控制**：Weight、起止步數、Control Mode 與 Pixel Perfect。
5. **預處理器選型**：線條/邊緣、深度/法線與姿態骨架的適用情境。
6. **局部重繪與放大**：Inpaint 遮罩設定與 Hires.fix 細節補齊。
7. **低 VRAM 穩跑心法**：分階段生成、批次控制與注意力/顯存旗標。

## 3. Loop / Graph 流程設計

```text
讀取 Wiki 節點 (01~08)
  │
  ▼
抽取與轉譯教學重點（白話比喻 + 核心參數）
  │
  ▼
◆ 門檻與覆蓋檢查 ◆ ──(未通過：術語過硬/資訊不全)──┐
  │ (通過)                                           │
  ▼                                                  │
生成簡報大綱與文案 ◄─────────────────────────────────┘
  │
  ▼
渲染 HTML 與版面驗證
  │
  ▼
◆ 互動與排版檢查 ◆ ──(未通過：文字過長/爆版)──┐
  │ (通過)                                       │
  ▼                                              │
產出最終教學簡報 ◄───────────────────────────────┘
```

- **重複執行的步驟**：重點抽取與門檻檢查之間會反覆收斂；文案生成與版面驗證之間也會視單頁長度重新調整。
- **檢查重點**：新手理解門檻、與 `sd-wiki/` 參數口徑一致性，以及網頁分頁切換、進度條與排版是否正常。
- **設計理由**：將「知識抽取」、「教學轉譯」與「HTML 呈現」拆開，避免把整份參數表直接塞進單一投影片。

## 4. 執行反思

- **最常出錯的節點**：教學重點轉譯節點最容易把細碎參數寫成濃縮版參數表，或過於抽象而缺乏直覺。
- **檢查前移與流程調整**：將理解門檻檢查前移至生成文案之前，先確定每頁的白話比喻與核心目的再挑選參數，並將低 VRAM 調度安排在最後一頁。