# AI-Powered Financial Report Generator

> Automated monthly financial analysis using AI, delivered directly to Slack

![Project Status](https://img.shields.io/badge/status-production-success)
![n8n](https://img.shields.io/badge/n8n-automation-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-blue)

## 🎯 Overview

An end-to-end automated workflow that reads financial data from Google Sheets, analyzes it using OpenAI's GPT-4, and delivers executive summaries to Slack - **all without manual intervention**.

**Built for:** CFOs, Finance Teams, and Business Analysts seeking to automate repetitive financial reporting tasks.

## ✨ Features

- ✅ **Automated Data Collection** - Reads financial data from Google Sheets
- ✅ **AI-Powered Analysis** - Uses OpenAI GPT-4 for intelligent financial insights
- ✅ **Scheduled Execution** - Runs automatically every 30 days
- ✅ **Slack Integration** - Delivers reports directly to your team channel
- ✅ **No-Code Implementation** - Built entirely in n8n visual workflow builder
- ✅ **Scalable Architecture** - Easy to replicate across multiple companies

## 📊 What It Does

![Workflow Overview](./screenshots/workflow-overview.png)

The workflow performs:
1. **Revenue Trend Analysis** - Tracks growth patterns and momentum
2. **Profitability Assessment** - Analyzes margins and cost structures
3. **Cash Position Review** - Monitors liquidity and working capital
4. **Executive Summary** - Delivers 3-4 key takeaways for leadership

## 🏗️ Architecture

```
┌─────────────────┐
│ Schedule Trigger│  Runs every 30 days at 9 AM
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Google Sheets   │  Reads 6 months of financial data
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Aggregate       │  Combines all rows into single dataset
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ OpenAI GPT-4    │  AI analyzes data and generates insights
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Slack           │  Posts formatted report to channel
└─────────────────┘
```

## 🚀 Quick Start

### Prerequisites

- n8n account (cloud or self-hosted)
- Google Cloud service account with Sheets API access
- OpenAI API key
- Slack workspace with webhook access

### Installation

1. **Clone this repository:**
   ```bash
   git clone https://github.com/yourusername/financial-report-generator.git
   cd financial-report-generator
   ```

2. **Import the workflow into n8n:**
   - Open n8n
   - Go to Workflows → Import from File
   - Select `workflow/financial-report-FINAL-AUTOMATED.json`

3. **Configure credentials:**
   - Google Sheets: Add your service account JSON
   - OpenAI: Add your API key
   - Slack: Authorize your workspace

4. **Set up your data:**
   - Copy the template Google Sheet (see `/data/template.md`)
   - Share it with your Google service account email
   - Update the Sheet ID in the workflow

5. **Activate:**
   - Toggle workflow to "Active"
   - Your first report runs in 30 days (or test manually)

## 📁 Project Structure

```
financial-report-generator/
├── README.md                          # This file
├── workflow/
│   └── financial-report-FINAL-AUTOMATED.json  # n8n workflow file
├── docs/
│   ├── SETUP.md                       # Detailed setup instructions
│   ├── CREDENTIALS.md                 # How to configure each credential
│   ├── CUSTOMIZATION.md               # Adapting for your use case
│   └── TROUBLESHOOTING.md             # Common issues and solutions
├── data/
│   ├── template.md                    # Google Sheets template structure
│   └── sample-data.csv                # Example financial data
├── screenshots/
│   ├── workflow-overview.png          # [ADD: Full workflow canvas]
│   ├── google-sheets-data.png         # [ADD: Sample data in Sheets]
│   ├── slack-output.png               # [ADD: Final Slack message]
│   └── n8n-nodes/
│       ├── schedule-config.png        # [ADD: Schedule trigger settings]
│       ├── sheets-config.png          # [ADD: Google Sheets node settings]
│       ├── aggregate-config.png       # [ADD: Aggregate node settings]
│       ├── ai-config.png              # [ADD: Basic LLM Chain settings]
│       └── slack-config.png           # [ADD: Slack node settings]
└── LICENSE
```

## 📸 Screenshots Needed

To complete this GitHub repository, take these screenshots from your n8n workflow:

### 1. Workflow Overview (`workflow-overview.png`)
- **What:** Full canvas showing all 5 nodes connected
- **How:** Zoom out to fit entire workflow, take screenshot
- **Where:** Save to `screenshots/workflow-overview.png`

### 2. Google Sheets Data (`google-sheets-data.png`)
- **What:** Your Google Sheet with the 6 months of financial data
- **How:** Open Google Sheet, screenshot showing columns A-G, rows 1-7
- **Where:** Save to `screenshots/google-sheets-data.png`

### 3. Slack Output (`slack-output.png`)
- **What:** The final AI-generated report in your Slack channel
- **How:** Open Slack, scroll to the most recent report message, screenshot
- **Where:** Save to `screenshots/slack-output.png`

### 4. Node Configuration Screenshots (`screenshots/n8n-nodes/`)

For each node, click it to open settings panel, then screenshot the settings:

- **Schedule Trigger:** Show Trigger Interval = Days, Days Between = 30, Hour = 9
- **Google Sheets:** Show Document and Sheet selection
- **Aggregate:** Show "Aggregate Into Single Item" setting
- **Basic LLM Chain:** Show the prompt text and model selection
- **Slack:** Show channel selection and message template

## 🎯 Use Cases

This workflow template is perfect for:

- **Monthly Board Reports** - Automated financial summaries for executives
- **Client Reporting** - Deliver consistent analysis to multiple clients
- **Internal Reviews** - Regular team updates on financial performance
- **Proof of Concept** - Demonstrate AI automation capabilities to stakeholders

## 🔧 Customization

The workflow is easily adaptable:

- **Change Schedule:** Modify to weekly, quarterly, or custom intervals
- **Add Metrics:** Expand Google Sheet columns for more data points
- **Enhance Analysis:** Adjust AI prompt for deeper insights
- **Multiple Outputs:** Add email, Teams, or database nodes
- **Client Branding:** Customize Slack message formatting per client

See [CUSTOMIZATION.md](./docs/CUSTOMIZATION.md) for detailed guides.

## 💡 Key Learnings

**What worked well:**
- Visual workflow builder (n8n) enables rapid iteration
- OpenAI GPT-4 provides reliable financial analysis
- Aggregate node solves the "multiple rows → one report" challenge
- Scheduled triggers enable true "set and forget" automation

**Challenges overcome:**
- Node deletion can corrupt workflows → Export backups frequently
- Direct data passing to AI required aggregation step
- Slack message formatting needs explicit line breaks

## 📊 Demo

**Live Demo Video:** [Add YouTube/Loom link here]

**Sample Output:**
```
📊 *Monthly Financial Report - AI Generated*

**Executive Summary:** Over the past six months, the company's revenue has 
fluctuated between $450K and $535K. There is a clear upward trend with 
occasional seasonal spikes, indicating strong market demand and effective 
sales momentum.

**Profitability Analysis:** Despite stable revenue growth, profitability has 
been impacted by rising COGS and operating expenses, slightly compressing 
profit margins. Net income has varied month-to-month, suggesting potential 
inefficiencies or variable costs impacting the bottom line.

**Key Takeaway:** Focus on optimizing cost structures to improve profitability 
while maintaining revenue growth trajectory.

---
_Report generated automatically by AI Finance Automation_
```

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request with clear description

## 📄 License

MIT License - See [LICENSE](./LICENSE) for details

## 🙋‍♂️ About

Built by an AI-focused finance professional exploring the intersection of finance and automation.

**Tech Stack:** n8n, OpenAI GPT-4, Google Sheets API, Slack API

**Contact:** Marjaana Peeters LinkedIN: www.linkedin.com/in/marjaanapeeters

---

⭐ **Star this repo** if you found it useful for your finance automation journey!
