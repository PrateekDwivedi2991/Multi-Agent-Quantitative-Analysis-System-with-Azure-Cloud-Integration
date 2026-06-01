# 🤖 AI Financial Analyst Crew

**A multi-agent AI system powered by CrewAI that autonomously generates professional investment reports.**

This proof-of-concept (POC) project demonstrates how artificial intelligence can automate financial research by combining quantitative analysis with market sentiment to produce data-driven buy/sell/hold recommendations.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)

---

## 🎯 Overview

The AI Financial Analyst Crew is a **multi-agent system** that:
1. **Fetches real-time financial data** (P/E ratios, Beta, EPS, Market Cap)
2. **Analyzes market sentiment** by scraping recent news and analyst ratings
3. **Synthesizes findings** into a professional investment report
4. **Stores results** in Azure Blob Storage and PostgreSQL

**Key Differentiator**: Unlike traditional tools, this system uses two specialized AI agents that collaborate—one focusing on hard numbers, the other on narrative and sentiment—for balanced, human-like investment analysis.

---

## ✨ Features

- ✅ **Multi-Agent AI Orchestration** - CrewAI framework with specialized agents
- ✅ **Real-Time Financial Data** - Live stock metrics via yfinance
- ✅ **Web Scraping & Sentiment** - Recent news & analyst opinions via Firecrawl
- ✅ **Cloud-Native** - Azure Blob Storage + PostgreSQL integration
- ✅ **REST API** - FastAPI backend for programmatic access
- ✅ **Interactive Dashboard** - Streamlit frontend for user-friendly analysis
- ✅ **Markdown Reports** - Professional investment reports with reasoning
- ✅ **Observability** - Azure Monitor + OpenTelemetry tracing

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   User Interface Layer                   │
├──────────────────┬──────────────────┬───────────────────┤
│   CLI (main.py)  │  Streamlit App   │  FastAPI (REST)   │
└──────────────────┴──────────────────┴───────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                   Agent Orchestration                    │
│  ┌──────────────────────────────────────────────────┐   │
│  │           CrewAI Crew Manager                    │   │
│  ├───────────────────┬──────────────────────────────┤   │
│  │ Quant Analyst     │ Investment Strategist        │   │
│  │ (Financial Data)  │ (News & Sentiment)           │   │
│  └───────────────────┴──────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
         ↓                                    ↓
┌──────────────────┐              ┌──────────────────────┐
│   yfinance API   │              │  Firecrawl API       │
│ (Stock Metrics)  │              │ (Web Scraping)       │
└──────────────────┘              └──────────────────────┘
         ↓                                    ↓
┌─────────────────────────────────────────────────────────┐
│              Data Persistence Layer                      │
├──────────────────────┬─────────────────────────────────┤
│  Azure Blob Storage  │     Azure PostgreSQL            │
│  (Report Files)      │     (Structured Data)           │
└──────────────────────┴─────────────────────────────────┘
```

### **Agent Workflow**

| Step | Agent | Task | Output |
|------|-------|------|--------|
| 1 | Quantitative Analyst | Fetch financial metrics, compare vs S&P 500 | Numerical analysis |
| 2 | Investment Strategist | Search news, read Quant's output, synthesize | Buy/Sell/Hold recommendation |
| 3 | System | Generate markdown report, upload to cloud | Investment report file |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **AI/ML** | CrewAI, OpenAI GPT-4o, LangChain |
| **Data Sources** | yfinance, Firecrawl |
| **Backend** | FastAPI, SQLAlchemy |
| **Frontend** | Streamlit |
| **Database** | PostgreSQL (Azure Managed) |
| **Cloud Storage** | Azure Blob Storage |
| **Observability** | Azure Monitor, OpenTelemetry |
| **Deployment** | Docker, Azure Container Instances |
| **Language** | Python 3.12+ |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.12+
- Azure account (for PostgreSQL & Blob Storage)
- API Keys:
  - OpenAI (for GPT-4o)
  - Firecrawl (for web scraping)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/crewai-agent-azure.git
cd crewai-agent-azure
```

2. **Create a virtual environment**
```bash
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
```

3. **Install dependencies**
```bash
pip install -e .
```

4. **Set up environment variables**
Create a `.env` file in the project root:
```env
# AI Configuration
OPENAI_API_KEY=sk-...
OPENAI_MODEL_NAME=gpt-4o

# Data Sources
FIRECRAWL_API_KEY=...

# Azure Infrastructure
AZURE_STORAGE_CONNECTION_STRING=DefaultEndpointsProtocol=https://...
AZURE_POSTGRES_CONNECTION_STRING=postgresql://user:pass@server.postgres.database.azure.com/dbname

# Observability (Optional)
LANGCHAIN_API_KEY=...
LANGCHAIN_TRACING_V2=true
```

---

## 📖 Usage

### **Option 1: Command Line Interface**
```bash
python main.py
# Enter stock ticker (e.g., NVDA)
# Report saved to: investment_report_NVDA.md
```

### **Option 2: Streamlit Dashboard**
```bash
streamlit run frontend/app.py
# Open http://localhost:8501 in your browser
```

### **Option 3: REST API**
```bash
# Start the API server
uvicorn src.api.main:app --reload

# Call the analysis endpoint
curl -X POST http://localhost:8000/api/v1/analyze \
  -H "Content-Type: application/json" \
  -d '{"ticker": "MSFT"}'
```

---

## 📁 Project Structure

```
crewai-agent-azure/
├── main.py                          # CLI entry point
├── pyproject.toml                   # Project dependencies
├── Dockerfile                       # Container configuration
├── README.md                        # This file
│
├── src/
│   ├── agents/                      # AI Agent definitions
│   │   ├── agents.py               # Quant & Strategist agents
│   │   ├── tasks.py                # Task definitions
│   │   ├── crew.py                 # Crew orchestration
│   │   └── tools/
│   │       ├── financial.py        # yfinance tools
│   │       ├── scraper.py          # Firecrawl tools
│   │       └── search.py           # Search utilities
│   │
│   ├── api/                         # REST API Layer
│   │   ├── main.py                 # FastAPI app
│   │   ├── routes.py               # API endpoints
│   │   └── models.py               # Pydantic schemas
│   │
│   └── shared/                      # Shared utilities
│       ├── config.py               # Environment settings
│       ├── database.py             # PostgreSQL ORM
│       └── storage.py              # Azure Blob operations
│
├── frontend/
│   ├── app.py                       # Streamlit dashboard
│   └── requirements.txt             # Frontend dependencies
│
└── infra/                           # Infrastructure as Code
    └── (Azure deployment configs)
```

---

## 🔌 API Endpoints

### **Analyze Stock**
```
POST /api/v1/analyze
Content-Type: application/json

Request:
{
  "ticker": "NVDA"
}

Response:
{
  "status": "success",
  "ticker": "NVDA",
  "report_url": "https://blob.storage.azure.com/...",
  "summary": "Buy - Strong fundamentals with positive sentiment"
}
```

### **Get Analysis History**
```
GET /api/v1/history?limit=10

Response:
{
  "analyses": [
    {
      "ticker": "NVDA",
      "timestamp": "2026-06-01T10:00:00Z",
      "recommendation": "BUY",
      "report_url": "..."
    }
  ]
}
```

---

## 🔐 Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENAI_API_KEY` | Yes | OpenAI API key for GPT-4o |
| `OPENAI_MODEL_NAME` | No | Model name (default: gpt-4o) |
| `FIRECRAWL_API_KEY` | Yes | Firecrawl API key for web scraping |
| `AZURE_STORAGE_CONNECTION_STRING` | Yes | Azure Blob Storage connection |
| `AZURE_POSTGRES_CONNECTION_STRING` | Yes | Azure PostgreSQL connection |
| `LANGCHAIN_API_KEY` | No | For LangSmith observability |
| `LANGCHAIN_TRACING_V2` | No | Enable/disable tracing (default: false) |

---

## 🐳 Deployment

### **Docker Build & Run**
```bash
# Build image
docker build -t crewai-analyst:latest .

# Run container
docker run -e OPENAI_API_KEY=$OPENAI_API_KEY \
           -e FIRECRAWL_API_KEY=$FIRECRAWL_API_KEY \
           -e AZURE_STORAGE_CONNECTION_STRING=$AZURE_STORAGE_CONNECTION_STRING \
           -e AZURE_POSTGRES_CONNECTION_STRING=$AZURE_POSTGRES_CONNECTION_STRING \
           -p 8000:8000 \
           crewai-analyst:latest
```

### **Azure Container Instances**
```bash
az container create \
  --resource-group myResourceGroup \
  --name crewai-analyst \
  --image crewai-analyst:latest \
  --environment-variables OPENAI_API_KEY=$OPENAI_API_KEY FIRECRAWL_API_KEY=$FIRECRAWL_API_KEY
```

---

## 📊 Example Output

The system generates professional markdown reports:

```markdown
# Investment Report: NVDA

## Executive Summary
**Recommendation**: BUY
**Confidence**: High

## Quantitative Analysis
- P/E Ratio: 48.2 (Industry Avg: 32)
- Beta: 1.8 (High Volatility)
- EPS Growth: +32% YoY
- vs S&P 500: +15% outperformance

## Sentiment Analysis
- Recent News: Positive (3 bullish, 1 neutral)
- Analyst Rating: Strong Buy (15/17 analysts)
- Key Catalysts: New AI chip launch, data center demand

## Reasoning
Strong fundamentals combined with positive market sentiment...
```

---

## 🎓 Key Learnings

- **Multi-Agent Systems**: How to design agents with distinct roles and have them collaborate
- **Prompt Engineering**: Context injection and task sequencing for coherent AI workflows
- **Cloud Integration**: Production patterns for database, blob storage, and observability
- **API Design**: RESTful API with async processing for long-running agent tasks

---

## 📝 License

MIT License - See LICENSE file for details

---

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📧 Contact & Support

For questions or issues:
- Open an issue on GitHub
- Email: [your-email@example.com]
- Visit: [your-portfolio-url]

---

## 🙏 Acknowledgments

- CrewAI framework for multi-agent orchestration
- OpenAI for GPT-4o capabilities
- Firecrawl for web scraping infrastructure
- Azure for cloud services
