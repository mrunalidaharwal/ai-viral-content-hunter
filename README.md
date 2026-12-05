# 🚀 AI Viral Content Hunter

An AI-powered content research and automation agent built using **n8n, Groq LLM, RSS Feeds, and Google Sheets**.

AI Viral Content Hunter automatically discovers trending AI and technology topics, analyzes them using an LLM, and transforms them into ready-to-use social media content for multiple platforms.

Instead of spending hours researching trends and brainstorming content ideas, this automation does the work for you.

## ✨ Key Features

- 🔍 **Automated Trend Discovery:** Fetches the latest technology and AI news from RSS feeds.
- 🤖 **AI-Powered Analysis:** Uses Groq LLM to analyze trending topics and generate content.
- 💡 **Content Idea Generation:** Creates engaging content ideas based on trending topics.
- 🎯 **Viral Hooks:** Generates attention-grabbing hooks to increase audience engagement.
- 📸 **Instagram Captions:** Creates platform-ready captions with relevant hashtags.
- ▶️ **YouTube Titles:** Generates engaging and SEO-friendly video titles.
- 🎬 **TikTok Scripts:** Creates short-form video scripts with scene suggestions.
- 💼 **LinkedIn Posts:** Generates professional posts for LinkedIn.
- 📊 **Priority Scoring:** Assigns scores to help prioritize promising content ideas.
- 📑 **Google Sheets Integration:** Automatically stores generated content in Google Sheets.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Groq LLM | AI-powered content generation |
| RSS Feeds | Trending news collection |
| JavaScript | Data processing and JSON parsing |
| Google Sheets | Content storage and management |

## ⚙️ How It Works

The workflow follows an automated content research pipeline:

1. **RSS Feed Collection** – Fetches the latest AI and technology news.
2. **Content Filtering** – Limits the number of articles for processing.
3. **Feed Aggregation** – Combines multiple RSS sources.
4. **AI Processing** – Sends selected articles to Groq LLM through the Basic LLM Chain.
5. **Content Generation** – Generates content ideas, hooks, captions, titles, scripts, and LinkedIn posts.
6. **JavaScript Processing** – Parses and structures the AI-generated JSON output.
7. **Google Sheets Storage** – Automatically saves the generated results.

## 📊 Generated Output

For every selected trending topic, the agent generates:

- Trending Topic
- Source
- Content Idea
- Hook
- Instagram Caption
- YouTube Title
- TikTok Script
- LinkedIn Post
- Priority Score

The generated content is automatically organized in Google Sheets for easy access and future use.

## 🖼️ Workflow Preview

The project workflow is built in n8n and connects RSS feeds, AI processing, JavaScript, and Google Sheets.

**Workflow File:** `AI Viral Content Hunter.json`

You can import this JSON file into your own n8n instance to explore the automation.

## 🚀 Getting Started

### Prerequisites

- An n8n account or self-hosted n8n instance
- Groq API key
- Google account
- Google Sheets access

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/mrunalidaharwal/ai-viral-content-hunter.git
   ```

2. Open your n8n instance.

3. Import `AI Viral Content Hunter.json` into n8n.

4. Configure your Groq Chat Model credentials.

5. Connect your RSS feed sources.

6. Configure Google Sheets credentials and select your destination spreadsheet.

7. Execute the workflow.

**Note:** You must configure your own API credentials and Google Sheets connection before running the workflow. Never upload API keys, passwords, or private credentials to GitHub.

## 🎯 Use Cases

- Content creators looking for trending topics.
- Digital marketers researching content opportunities.
- Social media managers planning content calendars.
- AI enthusiasts exploring workflow automation.
- Businesses looking to automate content research.

## 🔮 Future Improvements

- Automated trend ranking based on engagement potential.
- Integration with additional news and social media sources.
- AI-generated images and video suggestions.
- Automated content scheduling.
- Real-time trend monitoring.
- Performance tracking and analytics dashboard.

##👩‍💻 Author

Mrunali Daharwal

Aspiring AI Automation & Workflow Developer

GitHub: [@mrunalidaharwal](https://github.com/mrunalidaharwal)

---

⭐ If you find this project interesting, consider giving this repository a star!

*Built with n8n, Groq LLM, JavaScript, and a passion for AI automation.*
