# 🤖 CRM Agent — Telegram + Airtable (n8n AI Workflow)

An **AI-powered personal CRM assistant** built with **n8n**, **Telegram**, **Airtable**, and **OpenAI GPT**.

The workflow turns Telegram into a conversational CRM interface where users can **search contacts, create new contacts, update existing records, enrich contact information, and generate introduction emails between contacts** — all through natural-language messages.

<p align="center">
  <img src="tel.png" alt="CRM Agent Telegram Airtable n8n Workflow" width="100%">
</p>

<p align="center">
  <em>AI-powered n8n CRM agent connecting Telegram, OpenAI, conversational memory, and Airtable contact management.</em>
</p>

---

## 🚀 Overview

The **CRM Agent — Telegram + Airtable** workflow provides a conversational interface for managing a personal or professional contact database.

Instead of manually opening Airtable and searching through CRM records, users can interact with a **Telegram bot** using natural language.

For example:

```text
Find Simon in my contacts.
```

```text
Add John Smith with john@example.com.
```

```text
Update Sarah's phone number.
```

```text
Write an introduction between Tobi and Simon.
```

The workflow determines the incoming Telegram message type, converts it into a standardized format, passes the request to an **AI CRM Agent**, lets the agent select the appropriate CRM tool, and finally sends a structured response back through Telegram.

---

# ✨ Key Features

* 💬 **Telegram-Based CRM Interface** — Manage contacts directly from Telegram.
* 🤖 **AI CRM Agent** — Understands user requests and dynamically selects the required tool.
* 🔍 **Contact Search** — Searches Airtable using AI-generated filtering criteria.
* ➕ **Create Contacts** — Adds new people to the Airtable CRM.
* ✏️ **Update Contacts** — Modifies existing contact information.
* 🔗 **Contact Enrichment** — Supports enrichment workflows for LinkedIn, email, and phone-related information.
* ✉️ **Introduction Email Generation** — Invokes a dedicated workflow to create an introduction between two contacts.
* 🎙️ **Voice Note Support** — Downloads and transcribes Telegram voice messages using OpenAI.
* 🔗 **URL Detection** — Separately handles messages containing links.
* 👤 **Telegram Contact Sharing** — Accepts contact objects sent through Telegram.
* 🧠 **Conversation Memory** — Maintains recent context for multi-turn CRM conversations.
* 📋 **Structured AI Output** — Returns messages, summaries, and selected contact records in a predictable JSON structure.
* 🛠️ **Tool-Using AI Architecture** — The LLM selects Airtable and workflow tools according to user intent.
* ⌨️ **Typing Indicators** — Gives users visual feedback while requests are being processed.

---

# 🏗️ Workflow Architecture

The workflow is organized into four major stages:

```text
┌──────────────────────────────────┐
│              INPUT               │
│                                  │
│ Telegram Trigger                 │
│        ↓                         │
│ "Typing" Chat Action             │
└───────────────┬──────────────────┘
                ↓
┌──────────────────────────────────┐
│            PROCESS               │
│                                  │
│ Switch                           │
│ ├── Link                         │
│ ├── Voice Note                   │
│ ├── Basic Text                   │
│ ├── Contact                      │
│ └── Unsupported Type             │
│                                  │
│ Message Normalization            │
│        ↓                         │
│ Merge                            │
└───────────────┬──────────────────┘
                ↓
┌──────────────────────────────────┐
│             AGENT                │
│                                  │
│ CRM Agent Manager                │
│ ├── GPT Model                    │
│ ├── Window Buffer Memory         │
│ ├── Search Contacts              │
│ ├── Update Contact               │
│ ├── Create Contact               │
│ ├── Enrich Contact               │
│ ├── Get Database Schema          │
│ └── Create Introduction          │
│                                  │
│ Structured Output Parser         │
│ Auto-Fixing Output Parser        │
└───────────────┬──────────────────┘
                ↓
┌──────────────────────────────────┐
│             OUTPUT               │
│                                  │
│ Telegram Response                │
└──────────────────────────────────┘
```

---

# ⚙️ Workflow Nodes

| Step   | Node                              | Purpose                                                                        |
| ------ | --------------------------------- | ------------------------------------------------------------------------------ |
| 1️⃣    | **Telegram Trigger**              | Starts the workflow when a Telegram message is received.                       |
| 2️⃣    | **"Typing" Chat Action**          | Displays a typing indicator while the request is being processed.              |
| 3️⃣    | **Switch**                        | Determines the type of incoming Telegram content.                              |
| 4️⃣    | **Telegram3**                     | Retrieves a Telegram voice-note file when voice input is detected.             |
| 5️⃣    | **OpenAI1**                       | Transcribes voice messages into text.                                          |
| 6️⃣    | **User Message Data** Nodes       | Normalize different message formats into a common structure.                   |
| 7️⃣    | **Merge**                         | Combines the possible message-processing branches.                             |
| 8️⃣    | **"Typing"**                      | Shows another typing indicator before AI processing.                           |
| 9️⃣    | **CRM Agent Manager**             | Interprets the request and decides which CRM operation to execute.             |
| 🔟     | **ChatGPT**                       | Main OpenAI language model for agent reasoning.                                |
| 1️⃣1️⃣ | **Window Buffer Memory**          | Maintains conversational context.                                              |
| 1️⃣2️⃣ | **Kontakt_Datenbank_durchsuchen** | Searches Airtable contacts.                                                    |
| 1️⃣3️⃣ | **Kontakt_aktualisieren**         | Updates an existing Airtable contact.                                          |
| 1️⃣4️⃣ | **Neuen_Kontakt_erstellen**       | Creates a new Airtable contact.                                                |
| 1️⃣5️⃣ | **Kontakt_anreichen_Tool**        | Invokes contact enrichment operations.                                         |
| 1️⃣6️⃣ | **Datenbank_Schema_abrufen**      | Retrieves information about the contacts database schema.                      |
| 1️⃣7️⃣ | **Intro_Erstellen**               | Calls another workflow to generate an introduction email between two contacts. |
| 1️⃣8️⃣ | **Structured Output Parser**      | Enforces the required JSON response structure.                                 |
| 1️⃣9️⃣ | **Auto-fixing Output Parser**     | Repairs incorrectly formatted model output when necessary.                     |
| 2️⃣0️⃣ | **Antwort**                       | Sends the final response back to the Telegram user.                            |

---

# 📥 Supported Telegram Inputs

The workflow's **Switch** node detects several message types.

## 💬 Standard Text

Example:

```text
Find all my contacts in Berlin.
```

The message text is passed directly into the CRM processing pipeline.

---

## 🔗 Messages Containing Links

Example:

```text
Add this LinkedIn profile to Simon:
https://linkedin.com/in/example
```

The workflow separates the external URL from the surrounding message text before passing the normalized data to the CRM agent.

---

## 🎙️ Voice Notes

Users can manage their CRM using voice messages.

Example:

```text
"Find Sarah and update her last catch-up date to today."
```

Processing flow:

```text
Telegram Voice Note
        ↓
Download Telegram File
        ↓
OpenAI Audio Transcription
        ↓
Convert Speech → Text
        ↓
CRM Agent
```

This makes the CRM usable without manually typing every command.

---

## 👤 Shared Telegram Contacts

Users can also send a Telegram contact directly to the bot.

For example:

```text
Contact:
Nikita
+44...
```

The contact information is converted into text that can be interpreted by the CRM agent.

---

## ❓ Unsupported Message Types

If an unsupported Telegram content type is received, the workflow returns a fallback message instead of passing invalid data to the agent.

---

# 🧠 AI CRM Agent

The central component of the workflow is:

```text
crm agent manager
```

The agent acts as a **personal contact and CRM assistant**.

Its main responsibilities include:

```text
Search one or multiple contacts
Update an existing contact
Create a new contact
Generate an introduction between two contacts
```

The agent receives both:

```text
User Message
+
Current Date
```

This allows it to interpret time-related CRM requests such as:

```text
Set my last catch-up with Anna to today.
```

---

# 🧰 AI Agent Tools

The agent is connected to several independent tools.

```text
                    ┌─────────────────────┐
                    │  CRM Agent Manager  │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ↓                    ↓                    ↓
    Search Contact       Update Contact       Create Contact
          │
          ├───────────────┐
          ↓               ↓
   Get DB Schema    Enrich Contact
                           │
                           ↓
                  Create Introduction
```

---

# 🔍 1. Search Contacts

### Tool

```text
Kontakt_Datenbank_durchsuchen
```

The CRM agent can generate an Airtable filter dynamically according to the user's natural-language request.

Example:

```text
Find everyone in Berlin.
```

or:

```text
Find Simon.
```

or:

```text
Show my work-network contacts.
```

The workflow searches the Airtable `contacts` table and returns matching records.

The configured search is limited to a maximum of **10 records per request**.

---

# ✏️ 2. Update Existing Contacts

### Tool

```text
Kontakt_aktualisieren
```

Existing contacts are updated using their Airtable record ID.

The workflow expects IDs in the standard Airtable format:

```text
recXXXXXXXXXXXXXX
```

If the agent does not already know the correct record ID, its tool instructions tell it to search the contact database first.

Example:

```text
Update Sarah's city to London.
```

Possible flow:

```text
User Request
      ↓
Search Sarah
      ↓
Retrieve Airtable Record ID
      ↓
Update Selected Record
      ↓
Telegram Confirmation
```

---

# ➕ 3. Create New Contacts

### Tool

```text
Neuen_Kontakt_erstellen
```

The workflow can create new Airtable contact records.

Supported creation fields include:

```text
first_name
last_name
phone
email
linkedin_url
```

Example:

```text
Add John Smith.
His email is john@example.com
and his phone number is +44 123456789.
```

The agent extracts the values and passes them to Airtable.

---

# 📇 Contact Information Supported by the CRM

The update workflow supports a significantly richer CRM record than only a name and email.

Fields available to the agent include:

| Field                        | Purpose                                      |
| ---------------------------- | -------------------------------------------- |
| `first_name`                 | Contact's first name                         |
| `last_name`                  | Contact's last name                          |
| `phone`                      | Phone number                                 |
| `email`                      | Email address                                |
| `linkedin_url`               | LinkedIn profile                             |
| `last_catchup`               | Date of the most recent interaction          |
| `catchup_frequency_in_weeks` | Intended follow-up frequency                 |
| `next_catchup`               | Planned next interaction                     |
| `city`                       | Contact location                             |
| `gift_ideas`                 | Potential gift ideas                         |
| `birthday`                   | Birthday                                     |
| `general_notes`              | General CRM notes                            |
| `relationship_description`   | Description of the relationship              |
| `relationship_category`      | Relationship classification                  |
| `professional_role`          | Professional position                        |
| `last_update_reason`         | Reason the contact was most recently changed |

---

# 🏷️ Relationship Categories

The Airtable configuration includes relationship categories such as:

```text
social
work_client
family
other
work_network
work_partner
```

This enables queries such as:

```text
Show me all work-network contacts.
```

or:

```text
Find my client contacts.
```

---

# 🔗 4. Contact Enrichment

### Tool

```text
Kontakt_anreichen_Tool
```

The agent can invoke a dedicated contact-enrichment workflow.

The tool supports enrichment operations associated with:

```text
LinkedIn
WhatsApp-related contact information
Email-related contact information
```

The selected Airtable contact is passed using its record ID.

Example:

```text
Enrich Simon's contact with his LinkedIn information.
```

---

# 🗃️ 5. Database Schema Tool

### Tool

```text
Datenbank_Schema_abrufen
```

The agent can invoke a dedicated workflow that provides information about the Airtable:

```text
contacts
```

table.

This gives the AI agent a way to obtain information about the CRM database structure when needed.

---

# ✉️ 6. Contact Introduction Generator

### Tool

```text
Intro_Erstellen
```

One of the most interesting features of the project is automated **contact introduction generation**.

Example request:

```text
Write an intro between Tobi and Simon.
```

The agent should first identify the two contacts in Airtable.

```text
User
  ↓
"Create an intro between Tobi and Simon"
  ↓
CRM Agent
  ↓
Search Tobi
  ↓
Search Simon
  ↓
Retrieve both Airtable record IDs
  ↓
Intro_Erstellen Workflow
  ↓
Generate Introduction
```

The introduction workflow receives:

```text
contact_1_id
contact_2_id
```

allowing another workflow to prepare the introduction using the selected contacts.

---

# 🧠 Conversational Memory

The workflow includes **Window Buffer Memory**.

This enables conversations such as:

```text
User:
Find Simon.

Bot:
I found Simon Müller.

User:
Update his phone number to +49 123456789.
```

The conversation memory helps the AI understand that:

```text
"his"
```

refers to the previously discussed contact.

This produces a more natural CRM experience compared with isolated one-shot commands.

---

# 📤 Structured AI Output

The CRM Agent does not return unrestricted text.

Its output is parsed into a defined JSON structure.

Example:

```json
{
  "message_to_user": "I found Simon Müller. What would you like to do with this contact?",
  "summary": "The user searched for Simon and one matching contact was found.",
  "records": [
    {
      "id": "recXXXXXXXXXXXXXX",
      "full_name": "Simon Müller"
    }
  ]
}
```

The main fields are:

| Property          | Description                             |
| ----------------- | --------------------------------------- |
| `message_to_user` | Response displayed to the Telegram user |
| `summary`         | Short summary of what happened          |
| `records`         | Contacts selected during the operation  |

Each object inside `records` contains:

```text
id
full_name
```

---

# 🛠️ Auto-Fixing Structured Output

The workflow includes two output-processing components:

```text
Structured Output Parser
        ↓
Auto-fixing Output Parser
```

If the primary AI agent produces malformed structured output, the auto-fixing parser uses another OpenAI model to attempt to transform it into the required schema.

This makes downstream Telegram handling more predictable.

---

# 🤖 OpenAI Models

The workflow includes two OpenAI chat-model configurations.

### Main CRM Agent

```text
gpt-4.1
Temperature: 0
```

This model handles the core CRM agent reasoning and tool selection.

### Output Repair

```text
gpt-4.1-mini
```

This model is connected to the auto-fixing output parser.

The workflow also uses an OpenAI audio node for **voice-note transcription**.

---

# 🔄 Complete Processing Flow

```text
Telegram User
      │
      ↓
Telegram Trigger
      │
      ↓
Typing Indicator
      │
      ↓
Switch
      │
      ├──────── Link ───────────────┐
      │                             │
      ├──────── Voice Note ─────────┤
      │              ↓              │
      │        Download Audio       │
      │              ↓              │
      │        OpenAI Transcribe    │
      │                             │
      ├──────── Basic Text ─────────┤
      │                             │
      ├──────── Contact ────────────┤
      │                             │
      └──────── Unknown → Fallback  │
                                    ↓
                             Normalize Data
                                    ↓
                                  Merge
                                    ↓
                           Typing Indicator
                                    ↓
                          CRM Agent Manager
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ↓                  ↓                  ↓
              Search             Create             Update
                 │                  │                  │
                 ├─────────┬────────┴─────────┬────────┘
                           │                  │
                           ↓                  ↓
                       Enrichment        Introduction
                           │
                           ↓
                     Schema Lookup
                           │
                           ↓
                   Structured Output
                           │
                           ↓
                    Auto-Fix Parser
                           │
                           ↓
                   Telegram Response
```

---

# 💬 Example Commands

## Search

```text
Find Simon in my contacts.
```

```text
Show me my contacts in Berlin.
```

```text
Find all contacts categorized as work_network.
```

---

## Create

```text
Add Maria Lopez to my CRM.
Her email is maria@example.com.
```

---

## Update

```text
Change David's city to London.
```

```text
Set Sarah's next catch-up to 2026-09-01.
```

```text
Add this LinkedIn URL to Simon:
https://linkedin.com/in/example
```

---

## Relationship Management

```text
Mark David as a work_client.
```

```text
Add "Interested in AI automation" to Sarah's general notes.
```

---

## Introductions

```text
Write an introduction between Tobi and Simon.
```

---

## Voice

Users can send equivalent commands as Telegram voice notes rather than text.

---

# 🧩 Technology Stack

| Technology                     | Role                                                 |
| ------------------------------ | ---------------------------------------------------- |
| **n8n**                        | Workflow orchestration                               |
| **Telegram Bot API**           | Conversational CRM interface                         |
| **OpenAI GPT-4.1**             | Main agent reasoning                                 |
| **OpenAI GPT-4.1-mini**        | Structured-output repair                             |
| **OpenAI Audio Transcription** | Voice-note processing                                |
| **n8n AI Agent / LangChain**   | Tool-using agent architecture                        |
| **Airtable**                   | CRM/contact database                                 |
| **Window Buffer Memory**       | Conversation context                                 |
| **Structured Output Parser**   | Standardized agent responses                         |
| **Workflow Tools**             | Contact enrichment, schema lookup, and introductions |

---

# 🧰 Setup Instructions

## 1️⃣ Prerequisites

You will need:

* An active **n8n instance**
* A **Telegram Bot**
* Telegram Bot API credentials
* An **OpenAI API key**
* An **Airtable account**
* An Airtable Personal Access Token
* An Airtable contact database
* The referenced sub-workflows if you want all tool functionality

---

# 2️⃣ Import the Workflow

Import:

```text
n8nflow_CRM_Agent___Telegram_und_Airtable.json
```

Into n8n:

```text
n8n Dashboard
      ↓
Import from File
      ↓
Select JSON workflow
```

---

# 3️⃣ Configure Telegram

Create a Telegram bot using **BotFather** and obtain your bot token.

Configure the Telegram credentials used by:

```text
Telegram Trigger
"Typing" Chat Action
Telegram3
"Typing"
Antwort
Telegram
```

The **Telegram Trigger** listens for incoming:

```text
message
```

updates.

---

# 4️⃣ Configure OpenAI

Add your OpenAI API credentials to the required AI nodes.

The workflow currently references:

```text
gpt-4.1
gpt-4.1-mini
```

You can replace these models if required, provided the replacement is compatible with the relevant n8n AI nodes.

---

# 5️⃣ Configure Airtable

Connect an Airtable Personal Access Token.

The workflow requires access to an Airtable CRM containing a:

```text
contacts
```

table.

Configure the Airtable nodes with your own:

```text
AIRTABLE_BASE_ID
AIRTABLE_CONTACTS_TABLE_ID
```

Do not publish private access tokens in your repository.

---

# 6️⃣ Configure Supporting Workflows

Several AI tools invoke separate n8n workflows.

These include functionality for:

```text
Contact enrichment
Database schema retrieval
Contact introduction generation
```

If you import this workflow into a different n8n instance, make sure the referenced workflows also exist and then update their workflow references.

---

# 📁 Recommended Repository Structure

```text
crm-agent-telegram-airtable/
│
├── assets/
│   └── crm-agent-telegram-airtable-workflow.png
│
├── workflows/
│   └── n8nflow_CRM_Agent___Telegram_und_Airtable.json
│
├── README.md
│
└── .gitignore
```

If you include the supporting workflows:

```text
crm-agent-telegram-airtable/
│
├── assets/
│   └── crm-agent-telegram-airtable-workflow.png
│
├── workflows/
│   ├── crm-agent.json
│   ├── contact-enrichment.json
│   ├── contact-introduction.json
│   └── airtable-schema.json
│
├── README.md
└── .gitignore
```

---

# 🔐 Security

Before uploading the workflow to a **public GitHub repository**, review the exported JSON carefully.

Do not intentionally publish:

```text
Telegram bot tokens
OpenAI API keys
Airtable Personal Access Tokens
OAuth secrets
Webhook secrets
Private contact information
Environment variables
Production credentials
```

Also consider replacing environment-specific identifiers with placeholders in documentation:

```text
YOUR_AIRTABLE_BASE_ID
YOUR_AIRTABLE_TABLE_ID
YOUR_TELEGRAM_CREDENTIAL
YOUR_OPENAI_CREDENTIAL
```

---

# 🛡️ Production Recommendations

For a production CRM deployment, consider adding:

* 🔐 Telegram user authorization
* ✅ Confirmation before destructive or important contact updates
* 📜 CRM change-history logging
* ⚠️ Error-handling branches
* 🚦 Rate limiting
* 🧪 Tool-call validation
* 🔒 Separate development and production Airtable bases
* 🧹 Duplicate-contact detection
* 👤 Record-level access control
* 📊 Workflow execution monitoring
* 🔁 Retry logic for API failures
* 📝 Audit trail for AI-generated changes

---

# 💡 Future Enhancements

Potential improvements include:

* 📅 Google Calendar integration for follow-ups
* 📧 Gmail integration for contact communication
* 💼 LinkedIn enrichment
* 📱 WhatsApp integration
* 🔔 Automatic follow-up reminders
* 🎂 Birthday reminders
* 🧠 Long-term CRM memory
* 📊 Relationship analytics
* 🔎 Semantic contact search
* 🏢 Company-level CRM records
* ✉️ Automated personalized outreach
* 🗓️ Automatic next-catch-up scheduling
* 📍 Location-based contact filtering
* 🎁 Gift recommendation reminders
* 📜 Complete contact interaction history
* 🧑‍🤝‍🧑 AI-powered networking recommendations
* 🔄 Contact deduplication
* 📊 CRM dashboard integration

---

# 🎯 Use Cases

This workflow can be adapted for:

* 👤 Personal CRM management
* 💼 Professional networking
* 🤝 Founder and investor relationship management
* 🧑‍💼 Sales contact management
* 🚀 Startup networking
* 🧠 Executive relationship management
* 📇 Business contact organization
* 🤖 AI-powered personal assistants
* 📱 Telegram-based business tools
* 🔗 Networking introduction automation

---

# 📦 File Details

* **Workflow Name:** `CRM Agent - Telegram und Airtable`
* **File:** `n8nflow_CRM_Agent___Telegram_und_Airtable.json`
* **Workflow Type:** AI Agent / CRM Automation
* **Automation Platform:** n8n
* **User Interface:** Telegram
* **Database:** Airtable
* **Main LLM:** GPT-4.1
* **Secondary LLM:** GPT-4.1-mini
* **Voice Input:** Supported
* **Conversation Memory:** Supported
* **Structured Output:** Supported
* **AI Tool Calling:** Supported
* **Status:** Active in the supplied workflow configuration

---

## ⭐ Support

If you find this workflow useful, consider giving the repository a **⭐ star**.

Contributions, improvements, and ideas are welcome.

---

### 🌟 *“Your relationships, contacts, and follow-ups — managed through conversation.”*
