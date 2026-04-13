# 📰 AI News Summarizer (n8n Workflow)

## 🚀 Overview

This project is an **automated AI-powered news summarizer** built using **n8n** and **Google Gemini (LLM)**. It fetches the latest news from multiple RSS feeds, summarizes them intelligently, and sends a clean, structured email briefing.

The system runs automatically on a schedule and delivers **concise, categorized tech updates** directly to your inbox.

---

## ✨ Features

* ⏰ **Automated Scheduling** – Runs daily at a fixed time
* 🌐 **Multi-Source News Aggregation** – Fetches news from:

  * AI / National News
  * Technology News
  * World News
* 🤖 **AI Summarization** – Uses Google Gemini for high-quality summaries
* 📊 **Categorized Output**:

  * AI News
  * Technology Updates
* 📧 **Email Delivery** – Sends formatted summaries via Gmail
* 🧠 **No Hallucination Prompting** – Strict prompt ensures only provided data is used

---

## 🏗️ Workflow Architecture

### 🔁 Flow

1. **Schedule Trigger**

   * Executes workflow daily at 10 AM

2. **RSS Feed Readers**

   * Fetch news from:

     * India/National News
     * Technology News
     * World News

3. **Merge Node**

   * Combines all RSS feeds into a single stream

4. **Data Aggregation**

   * Consolidates all items for processing

5. **LLM Processing (Google Gemini)**

   * Summarizes and formats news using a structured prompt

6. **Email भेजना (Gmail Node)**

   * Sends final summarized report

---

## 🧠 Prompt Design

The LLM is instructed to:

* Use only provided data (no hallucination)
* Categorize content into:

  * **AI NEWS**
  * **TECHNOLOGY UPDATES**
* Provide:

  * Headline (UPPERCASE)
  * 1–2 line summary
  * Source link

---

## 📩 Sample Output

```
Hi there,
Here's your Tech Brief:

AI NEWS
OPENAI RELEASES NEW MODEL
A new AI model improves reasoning capabilities significantly.

Link: https://example.com

TECHNOLOGY UPDATES
APPLE ANNOUNCES NEW CHIP
The latest chip enhances performance and battery life.

Link: https://example.com
```

---

## ⚙️ Setup Instructions

### 1️⃣ Prerequisites

* n8n installed (local or cloud)
* Google Gemini API key
* Gmail OAuth credentials

---

### 2️⃣ Import Workflow

* Open n8n
* Go to **Workflows**
* Click **Import**
* Paste the provided JSON

---

### 3️⃣ Configure Credentials

* Add **Google Gemini API**
* Add **Gmail OAuth2**
* Update email recipient in Gmail node

---

### 4️⃣ Activate Workflow

* Turn workflow **Active**
* It will run automatically at scheduled time

---

## 🛠️ Customization

You can easily modify:

* ⏱️ Schedule timing
* 🌍 RSS feed sources
* 📧 Email recipients
* 🧠 Prompt structure (tone, format, categories)

---

## 📌 Use Cases

* Daily tech newsletter
* AI trend monitoring
* Personal productivity tool
* Automated content curation

---

## 🔒 Limitations

* Depends on RSS feed quality
* Limited to provided sources
* Requires API quota for Gemini

---

## 🚀 Future Improvements

* Add Telegram/Slack integration
* Include sentiment analysis
* Add keyword filtering
* Store summaries in database

---

## 👨‍💻 Author

**Sameer Kampa**

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share it!
