# TOOLS.md - Charizard 噴火龍 本地工具設定

## SkidScannerOcr 服務

OCR 條碼+手寫辨識服務，使用 Qwen VLM API（不走 tesseract）。

### 安裝並啟動
```bash
# 安裝依賴
pip3 install --target /home/node/.local/lib/pip_pkgs \
  fastapi uvicorn openai python-multipart pydantic python-dotenv Pillow

# 啟動服務
cd /home/node/.openclaw/workspace-charizard/web_for_wythe/SkidScannerOcr
PYTHONPATH=/home/node/.local/lib/pip_pkgs python3 -m uvicorn app.main:app --host 0.0.0.0 --port 8888
```

### 服務位置
- URL: http://localhost:8888
- 健康檢查: http://localhost:8888/health

### API Key
- 使用 `.env` 中的 `LLM_API_KEY`
- 模型: `qwen3.5-flash-2026-02-23`（可用 `LLM_MODEL_TEST_LIST` 切換）

## 主機已裝軟體（系統層級）
- ffmpeg: ✅
- opencv-python-headless: ✅（PYTHONPATH=/home/node/.local/lib/pip_pkgs）
- Pillow: ✅
- numpy: ✅
- tesseract: ❌ 無 root 權限，無法安裝

## API Key Reading
當需要讀取 API key 時：
```javascript
const fs = require('fs');
const apiKey = fs.readFileSync(process.env.OPENAI_API_KEY_DIR, 'utf8').trim();
```

OPENAI_API_KEY_DIR = /home/node/.openclaw/secrets/[OPENAI_KEY_REDACTED].txt
