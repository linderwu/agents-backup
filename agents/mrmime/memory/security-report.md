# OpenClaw 資安分析報告 (from Rowlet)

## 五大信任邊界 (Trust Boundaries)

| 邊界 | 組件 | 防護措施 |
|------|------|----------|
| TB1 | Channel Access | Device Pairing, Token auth |
| TB2 | Session Isolation | Session key 隔離, Tool policies |
| TB3 | Tool Execution | Docker sandbox, SSRF protection |
| TB4 | External Content | XML content wrapping |
| TB5 | Supply Chain | Skill moderation |

## 主要威脅與緩解

### 執行階段威脅
- Prompt 注入、Tool 參數注入、指令繞過

### 存取控制威脅
- 配對碼攔截、AllowFrom 偽造、Token 盜竊

### 資料外洩威脅
- 透過 web_fetch 竊取、未授權訊息發送

## 建議事項

1. exec 權限使用 allowlist 模式
2. Gateway 認證啟用 Tailscale auth
3. 敏感動作要求確認步驟
4. 定期審查監控新安裝的 Skills
