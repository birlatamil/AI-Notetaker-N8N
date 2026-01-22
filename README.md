
<img width="1920" height="1080" alt="Screenshot 2026-01-17 002441" src="https://github.com/user-attachments/assets/e8f4c4c5-7313-451b-bf4c-4d8755457590" />

# 🤖 AI-Powered Calendar & Meeting Automation (n8n Workflow)

This repository contains a **production-grade n8n workflow** that transforms **Telegram into an intelligent meeting assistant**.  
It connects **Google Calendar and Microsoft Teams**, automatically **detects meetings**, **deploys an AI bot (Vexa)** to join calls, **records and transcribes conversations**, and finally **delivers AI-generated summaries back to Telegram**.

---

## ✨ Features

- 📅 Google Calendar & Microsoft Teams integration  
- 🔐 Secure OAuth-based authentication  
- 🤖 Automatic meeting detection  
- 🎙️ AI bot auto-joins meetings (Vexa AI)  
- 📝 Real-time transcript ingestion  
- 🧠 AI-powered meeting summaries (Google Gemini)  
- 💬 Telegram chatbot interface  
- 🔁 Automatic access token refresh  
- 🗄️ Supabase-backed state management  
- 🚨 Centralized error logging & alerts  

---

## 🧠 High-Level Architecture

<img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 03_16_33 PM" src="https://github.com/user-attachments/assets/f7d93efb-2257-43d6-859d-64391698a49f" />

---

## 🔁 Workflow Overview

### 1️⃣ Telegram Command Interface
**Trigger:** Telegram Trigger node

Supported commands:
- `/connect_calendar` → Start OAuth connection
- `/disconnect_calendar` → Revoke access & stop automation
- Text / Voice messages → AI-powered calendar assistant

---

### 2️⃣ OAuth & Account Linking
- Google OAuth (Calendar access)
- Microsoft OAuth (Teams & Outlook Calendar)
- Tokens stored securely in **Supabase**
- Supports offline access with refresh tokens

---

### 3️⃣ Calendar Polling Engine
- Periodically polls upcoming calendar events
- Detects meetings starting within ±30 seconds
- Prevents duplicate alerts using:
  - `last_notified_event_id`
  - `active_calendar_event_id`

---

### 4️⃣ Automatic Meeting Join (Vexa AI)
When a meeting starts:
- Deploys a Vexa AI bot
- Joins Google Meet automatically
- Starts recording and transcription
- Stores active meeting & bot metadata in Supabase

---

### 5️⃣ Transcript Ingestion Pipeline
- Polls Vexa transcript API
- Inserts transcript segments into Supabase
- Cursor-based ingestion to avoid duplicates
- Tracks bot lifecycle state

---

### 6️⃣ End-of-Meeting Detection
- Continuously checks bot running status
- Detects when meeting ends
- Stops transcript polling
- Triggers summary generation workflow

---

### 7️⃣ AI Summarization
- Uses Google Gemini
- Generates concise, context-aware summaries
- Supports follow-up queries
- Per-user conversational memory

---

### 8️⃣ Telegram Notifications
Users receive:
- 📅 Meeting started notification
- 🤖 Bot joined confirmation
- 📝 Final AI-generated meeting summary  
Admins receive:
- ⚠️ Workflow error alerts

---

## 🗄️ Supabase Tables

| Table | Purpose |
|------|--------|
| `users` | User identity, OAuth tokens, meeting state |
| `meeting_transcripts` | Raw transcript segments |
| `workflow_errors` | Centralized error logs |

---

## 🔐 Required Environment Variables

Replace all placeholders in the workflow:

```env
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
MICROSOFT_CLIENT_ID
SUPABASE_PROJECT_URL
SUPABASE_SERVICE_KEY
VEXA_AI_API_KEY
N8N_PUBLIC_DOMAIN
```

## 🚀 Getting Started

Follow these steps to deploy and run the workflow end-to-end.

### 1️⃣ Import the Workflow
- Open **n8n**
- Go to **Workflows → Import from File**
- Import the exported workflow JSON included in this repository

---

### 2️⃣ Configure Credentials

Create and configure the following credentials in n8n:

#### 🔹 Telegram Bot
- Create a bot using **@BotFather**
- Copy the bot token
- Add a **Telegram API** credential in n8n
- Use this credential in all Telegram Trigger / Send Message nodes

#### 🔹 Supabase
- Create a Supabase project
- Create the required tables:
  - `users`
  - `meeting_transcripts`
  - `workflow_errors`
- Generate a **Service Role Key**
- Configure a **Supabase API** credential in n8n
- Replace all `PLACEHOLDER_SUPABASE_*` values in HTTP Request nodes

#### 🔹 Google OAuth (Calendar)
- Create a Google Cloud project
- Enable **Google Calendar API**
- Configure OAuth consent screen
- Create OAuth credentials:
  - Application type: **Web**
  - Redirect URI:
    ```
    https://<YOUR_N8N_DOMAIN>/webhook/google-oauth
    ```
- Replace:
  - `PLACEHOLDER_GOOGLE_CLIENT_ID`
  - `PLACEHOLDER_GOOGLE_CLIENT_SECRET`

#### 🔹 Microsoft OAuth (Teams / Outlook)
- Register an app in **Azure Active Directory**
- Add API permissions:
  - Calendars.Read
  - Calendars.ReadWrite
  - OnlineMeetings.Read
  - OnlineMeetings.ReadWrite
- Configure redirect URI:
  -https://<YOUR_N8N_DOMAIN>/webhook/microsoft-oauth
- Replace:
  - `PLACEHOLDER_MICROSOFT_CLIENT_ID`

#### 🔹 Vexa AI
- Create an account on **Vexa AI**
- Generate an API key
- Replace all `PLACEHOLDER_VEXA_AI_API_KEY` values

---

### 3️⃣ Deploy n8n
- Host n8n on:
- VPS
- Docker
- n8n Cloud
- Ensure n8n is accessible via **HTTPS**
- Set:
```env
N8N_PUBLIC_URL=https://<YOUR_N8N_DOMAIN>
```
## Activate the Workflow

1. Enable the workflow in **n8n**.
2. Verify that all nodes display **green credentials**.
3. Confirm that webhook URLs are generated and publicly reachable.

---

## Connect Your Calendar

1. Open **Telegram** and message your bot: /connect_calendar.
2. Complete Google and/or Microsoft OAuth authorization.
3. OAuth tokens are securely stored in **Supabase**.
4. Calendar polling begins automatically.

---

## Result

Once connected:

- Meetings are detected automatically.
- Vexa AI bot joins calls.
- Meeting transcripts are captured in real time.
- AI-generated summaries are delivered to Telegram.

No manual intervention is required after setup.

---

## Error Handling and Observability

This workflow includes a complete observability and monitoring pipeline.

### Error Handling

- Uses a global **Error Trigger** node.
- Captures:
- Workflow name
- Node name
- Error message
- Execution ID
- Timestamp

### Error Storage

- Errors are stored in the `workflow_errors` table in Supabase.
- Enables historical debugging and system-level analytics.

### Alerting

- Critical failures trigger Telegram alerts to the administrator.
- Alerts include execution context for faster debugging.

### Traceability

- Provides execution-level visibility inside n8n.
- Correlates:
- User
- Meeting
- Bot
- Transcript state

---

## Use Cases

This system can be used for:

- Automatic meeting recording
- AI-generated meeting minutes
- Remote team collaboration automation
- Personal AI calendar assistant
- Meeting intelligence and analytics platform
- SaaS-ready meeting automation backend

---

## Workflow File

The complete n8n workflow definition is included in this repository.

- Exported as a single JSON file
- Ready for direct import into n8n
- No additional scripts are required

---

## Author

Built using:

- n8n – workflow orchestration
- Supabase – database and state management
- Telegram Bots – user interface
- Google Gemini – AI reasoning and summarization
- Vexa AI – meeting bot and transcription

Designed for scalability, reliability, and production-grade automation.

---

## Notes

- Multi-user architecture
- Idempotent polling logic (prevents duplicate triggers)
- Token-safe OAuth handling
- Memory-enabled AI interactions
- Designed for SaaS-scale deployments






