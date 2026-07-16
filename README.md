# 🏥 Private Doctor Assistant Agent (Autonomous Medical Scheduler)

An autonomous, conversational Telegram AI agent built in n8n that manages patient appointment bookings. Powered by Google Gemini and LangChain, the agent dynamically orchestrates function calling across Google Sheets, Google Calendar, and Gmail to handle real-time medical scheduling.

This project showcases production-grade architecture for **Agentic AI Tool-Use**, stateful conversation memory management, and cross-platform enterprise resource synchronization.

## 🚀 Business Value & Motivation
Front-desk administrative overhead in private clinics often leads to delayed responses, administrative booking friction, and lost client conversions. This agent operates 24/7 as an empathetic, automated medical receptionist. By checking real-time spreadsheet availability, confirming client validation details via chat, instantly locking calendar slots, and alerting both the doctor and patient, it reduces manual booking errors to zero.

## 🧠 Smart Tool Ingestion & Agentic Workflow
The core architecture leverages a LangChain Conversational Agent running on **Google Gemini**. Instead of a rigid, linear script, the LLM determines *when* and *how* to invoke specialized tools based on the conversational context:

1.  **📋 Availability Retrieval (`read_appointments_sheet`):** When queried about appointments, the agent checks the clinic's master Google Sheet, dynamically filtering for slots where `Status == "Available"`.
2.  **💬 Contextual Data Collection:** The agent interacts with the user over Telegram to gather their Full Name, Phone Number, and Email Address, presenting open options in a clear, formatted 12-hour AM/PM schedule.
3.  **🔒 Slot Locking (`fill_appointment`):** Once a slot is chosen, the agent updates the database row status to `Booked` via a partial atomic update matching the specific Slot ID.
4.  **📅 Shared Calendar Provisioning (`Calendar`):** Generates an official event on the clinic's Google Calendar, automatically issuing calendar invites to both the patient's email and the doctor's email retrieved from the row context.
5.  **📧 Secure Confirmation (`send_confirmation_email`):** Dispatches a structured text briefing to the patient summarizing location, time, and preparation instructions.

## 🏗️ Technical Architecture & Graph Layout
*   **🤖 Telegram Trigger:** Acts as the persistent webhook listener routing incoming chat streams into the system loop.
*   **💾 Window Buffer Memory (`Simple Memory`):** Maintains conversational state and user tracking across multiple text turns using the unique Telegram `chat.id` as a custom session key.
*   **⚡ LangChain Agent Engine:** Evaluates user intent, manages prompt constraints (e.g., preventing the hallucination of non-existent slots), and executes underlying code operations seamlessly.
*   **📤 Telegram Send Node:** Returns the agent's natural language responses directly to the user's chat window.

## 🚀 How to Import and Run

### 1. Prerequisites
*   An active [n8n](https://n8n.io/) instance.
*   A Telegram Bot Token (obtained from [@BotFather](https://t.me/BotFather)).
*   Google Cloud Platform (GCP) credentials enabled for **Google Sheets, Google Calendar, and Gmail APIs**.
*   A **Google Gemini (PaLM)** API Key.

### 2. Deployment
1. Download the `telegram_assistant.json` workflow file from this repository.
2. In n8n, create a new workflow, click the options menu in the top-right, and select **Import from File**.
3. Link your respective credentials to the **Telegram Trigger**, **Google Gemini Chat Model**, **Google Sheets Tool**, **Google Calendar Tool**, and **Gmail Tool** nodes.
4. Open the `read_appointments_sheet` and `fill_appointment` nodes and paste your target configuration Google Sheet ID into the `Document ID` field.
5. Toggle the workflow to **Active**.

## 🛠️ Tech Stack
*   **Orchestration Platforms:** n8n
*   **LLM Core:** Google Gemini
*   **Framework Architecture:** LangChain (Tools, Agents, Window Buffer Memory)
*   **Interface Layer:** Telegram Bot API
*   **Enterprise Sync Stack:** Google Workspace (Sheets, Calendar, Gmail)
