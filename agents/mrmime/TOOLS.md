# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## API Key Reading

When you need to read API keys stored in sealed files:

```javascript
const fs = require('fs');
const apiKey = fs.readFileSync(process.env.OPENAI_API_KEY_DIR, 'utf8').trim();
```

## Known Key Directories

| Variable | File Path |
|----------|-----------|
| OPENAI_API_KEY_DIR | /home/node/.openclaw/secrets/[OPENAI_KEY_REDACTED].txt |

## Cameras

_(none configured)_

## SSH

_(none configured)_

## TTS

_(none configured)_
