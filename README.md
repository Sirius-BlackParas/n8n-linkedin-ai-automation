# Local AI-to-LinkedIn Automation Pipeline (n8n)

End-to-end local macOS workflow using n8n, Google Gemini, Gmail human-in-the-loop approval, and the LinkedIn REST API.

## Contents
- `LinkedIn AI Post Generator.json` — Exported n8n workflow (Form Trigger → Gemini → Gmail Approval → Conditional Image/Text Routing → LinkedIn).
- `LinkedIn Post Generator.crwebloc` — Quick-launch Chrome shortcut to the local n8n form.

## Quick Restore on macOS
1. Install n8n globally (`npm install -g n8n`) and start it (`n8n start`).
2. Open `http://localhost:5678`, import `LinkedIn AI Post Generator.json`, reconnect your Google Gemini, Gmail, and LinkedIn credentials, and click **Publish**.
