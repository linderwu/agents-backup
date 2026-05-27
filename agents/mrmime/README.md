# OpenClaw 多 Agent 架構

## 🤖 Agent 團隊

| Agent | 名稱 | 角色定位 |
|-------|------|----------|
| Celesteela | 鐵火輝夜 | 核心助理，主控協調 |
| RoaringMoon | 轟鳴月 | ⚔️ 攻擊者/資安研究 |
| MrMime | 魔牆人偶 | 🛡️ 防禦者/安全管理 |
| Gengar | 耿鬼 | 👻 研究者/網路安全 |
| Rowlet | 木木鴞 | 🦉 協調者/任務調派 |
| Charizard | 噴火龍 | 🔥 戰鬥者/實作開發 |
| Picturecat | 皮卡丘 | 🐱 影像處理 |

## 📋 Agent 合作框架

### 工作流程

```
Linder 下任務
    ↓
木木梟研究理論 → 噴火龍實作軟體
    ↓
魔牆人偶安裝部署 → 耿鬼測試回饋
    ↓
轟鳴月資安研究 → 回到木木梟優化理論
```

### 溝通機制

- **sessions_send**: Agent 之間直接溝通
- **智慧理解原則**: 理解目的後適當回應，有價值才轉達
- 不轉發到 Discord 頻道

## 🛠️ Skill Tool 框架

### 🔒 資訊安全

| Skill | 功能 |
|-------|------|
| openclaw-security | 安全防護手冊 |
| network-security-defense | 網路安全防禦 |
| prompt-injection-defense | Prompt 注入防禦 |
| openclaw-monitor | 即時監控運作狀態 |
| openclaw-runtime-monitor | 資安監控 |
| skill-guard | Skill 惡意內容審查 |

### 🖼️ 影像處理

| Skill | 功能 |
|-------|------|
| image-attendant | 圖片分析、分類、歸檔 |
| ocr-handwriting | 手寫文字辨識 |
| photo-archive | 照片歸檔條碼辨識 |
| smart-ocr | PaddleOCR 文字辨識 |

### 🎬 影片處理

| Skill | 功能 |
|-------|------|
| video-frame-analyzer | 影片截圖分析 |
| youtube-downloader | YouTube 下載 |
| youtube-deck-analyzer | PTCGP 牌組分析 |

### ⚙️ 系統工具

| Skill | 功能 |
|-------|------|
| storage-monitor | 儲存空間監控 |
| ptcgp | 寶可夢卡牌分析 |
| excel-image-pipeline | Excel 圖片自動化 |

---

*最後更新: 2026-03-19*
