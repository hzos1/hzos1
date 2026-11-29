
## 怎麼啟動

```bash
cd meal-agent
npm install
npm test
npm start
```

電腦開 `http://127.0.0.1:8787`，先註冊。PowerShell：`$env:XAI_API_KEY = "your-key"`，或寫入 gitignore 的 `meal-agent/.env` 後重開。Cloudflare tunnel 要指到 `http://127.0.0.1:8787`，不要指 8443。

