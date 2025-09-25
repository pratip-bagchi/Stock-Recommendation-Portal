# 📊 Stock Recommendation Portal - Build Specification

## 🎯 What You're Building

A **personal investment dashboard** that helps users analyze their portfolio performance and discover market opportunities. Think of it as a mini Bloomberg terminal for personal investors.

## 🏗️ System Overview

```
Frontend (React) ──→ Nginx Reverse Proxy ──→ 4 Microservices ──→ SQL Server
     ↓                                               ↓
Browser @ :3002                               Real-time market data
```

### The 4 Core Features You Need to Build:

## 1️⃣ **Portfolio Performance Tracker**
**What it does**: Upload CSV/Excel → Get real-time profit/loss analysis

**User Journey**:
1. User uploads CSV file with: `Symbol, Quantity, Purchase-Price`
2. System fetches current market prices
3. Shows Top 5 winners and Top 5 losers with profit/loss %

**Technical Requirements**:
- File upload (CSV/Excel parsing)
- Database storage for portfolios
- Real-time stock price API integration
- Performance calculations: `(Current Price - Purchase Price) × Quantity`

## 2️⃣ **Value Stock Discovery Engine**
**What it does**: Find undervalued stocks near 52-week lows with strong fundamentals

**Features to Build**:
- Scan stocks trading near 52-week lows
- Score stocks based on P/E ratio, debt-to-equity, ROE
- Show top 5 highest momentum stocks
- Display value scoring algorithm results

## 3️⃣ **Market News Intelligence**
**What it does**: Aggregate market news with AI sentiment analysis

**Features to Build**:
- Fetch top 10 market-moving news stories
- Sentiment analysis (bullish/bearish scoring)
- Market trend summarization
- Buy/sell recommendations based on news sentiment

## 4️⃣ **Live Market Dashboard**
**What it does**: Real-time major market indices display

**Features to Build**:
- Current values for NASDAQ, S&P 500, Dow Jones
- Live price changes and % movements
- Market sentiment indicators (bullish/bearish)

---

# 🛠️ How to Build It

## Architecture Decision: Microservices + Docker

**Why this architecture?**
- Each feature = separate service (easier to maintain/scale)
- Docker = consistent deployment across environments
- React frontend = modern, responsive UI

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React App     │    │ PortfolioService│    │MarketDataService│
│   (Port 3002)   │    │   (Port 5001)   │    │   (Port 5002)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│StockAnalysisApi │    │   SQL Server    │    │ NewsAnalyticsApi│
│   (Port 5003)   │    │   Database      │    │   (Port 5004)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Technology Stack (What You Need to Learn/Use)

### Frontend Stack
```
React 18 + TypeScript
├── File Upload Component (for portfolio CSV)
├── Data Tables (for stock lists)
├── Charts/Graphs (for performance visualization)
└── Real-time Updates (for live market data)
```

### Backend Stack (4 Separate .NET Projects)
```
.NET 9 Web API Projects:
├── PortfolioService    → Handles CSV uploads, portfolio storage
├── MarketDataService   → Fetches real-time stock prices (Alpha Vantage API)
├── StockAnalysisService → Value stock discovery algorithms
└── NewsAnalyticsService → News aggregation + sentiment analysis
```

### Database Design
```sql
-- Simple schema you need:
Portfolios: Id, UserId, FileName, UploadDate
PortfolioStocks: Id, PortfolioId, Symbol, Quantity, PurchasePrice
-- Entity Framework will handle the rest
```

### External APIs You'll Need
- **Alpha Vantage**: Real-time stock prices (get free API key)
- **News API**: Market news aggregation (get free API key)

---

# 🚀 Step-by-Step Build Guide

## Phase 1: Setup Foundation (Week 1)
```bash
# 1. Create Visual Studio Solution
dotnet new sln -n StockRecommendationPortal

# 2. Create 4 Web API projects
dotnet new webapi -n PortfolioService
dotnet new webapi -n MarketDataService
dotnet new webapi -n StockAnalysisService
dotnet new webapi -n NewsAnalyticsService

# 3. Create React frontend
npx create-react-app stock-portal-ui --template typescript

# 4. Add Docker Compose for local development
```

## Phase 2: Core Portfolio Feature (Week 2)
**Goal**: Get portfolio upload working end-to-end

1. **Database Setup**: SQL Server with Entity Framework
2. **File Upload API**: POST endpoint for CSV processing
3. **React Upload Component**: Drag-and-drop file interface
4. **Basic Performance Calculation**: Without real-time prices first

## Phase 3: Real-time Data Integration (Week 3)
**Goal**: Connect to live market data

1. **Alpha Vantage Integration**: Real-time stock price API
2. **Market Data Service**: Cache prices, handle API rate limits
3. **Portfolio Performance**: Calculate real profit/loss
4. **Frontend Updates**: Display live performance metrics

## Phase 4: Advanced Features (Week 4)
**Goal**: Complete all 4 components

1. **Value Stock Discovery**: Screening algorithms
2. **News Sentiment Analysis**: AI-powered news processing
3. **Market Indices Dashboard**: Live market data display
4. **Polish & Error Handling**: Production-ready features

---

# 🔧 Key Technical Decisions Made

## Why These Technology Choices?

**Docker Compose**:
- Single command deployment (`docker-compose up`)
- Consistent across dev/prod environments
- Each service isolated and scalable

**.NET 9 Web APIs**:
- Fast, reliable backend services
- Entity Framework for database operations
- Built-in dependency injection and logging

**React + TypeScript**:
- Type safety for complex financial calculations
- Component-based architecture matches microservices
- Excellent ecosystem for charts/data visualization

**SQL Server**:
- Reliable for financial data
- Entity Framework integration
- Supports complex portfolio queries

---

# 📋 API Contracts (What Each Service Should Expose)

## PortfolioService (Port 5001)
```
POST /api/portfolio/upload
GET  /api/portfolio/{id}/performance
GET  /api/portfolio/user/{userId}
```

## MarketDataService (Port 5002)
```
GET /api/market/price/{symbol}
GET /api/market/indices/major
GET /api/market/fundamentals/{symbol}
```

## StockAnalysisService (Port 5003)
```
GET /api/analysis/value-stocks
GET /api/analysis/momentum-stocks
```

## NewsAnalyticsService (Port 5004)
```
GET /api/news/market-news
GET /api/news/market-trends
```

---

# 🚀 Deployment Strategy

## Local Development
```bash
docker-compose up -d
# Access at http://localhost:3002
```

## Production (AWS ECS)
- Each service = separate ECS task
- Application Load Balancer for routing
- RDS for SQL Server database
- Infrastructure as Code (CDK/Terraform)

---

# 💡 Success Metrics

**How you know it's working**:
1. ✅ Upload CSV → See portfolio in database
2. ✅ Real stock prices → Portfolio shows actual profit/loss
3. ✅ Value stocks → Algorithm finds undervalued opportunities
4. ✅ News sentiment → Market insights influence recommendations
5. ✅ Live indices → Dashboard updates every 30 seconds

---

# 📁 Project Structure You'll Create

```
StockRecommendationPortal/
├── docker-compose.yml                 # Orchestrates all services
├── StockRecommendationPortal.sln      # Visual Studio solution
├── PortfolioService/                  # Portfolio management API
│   ├── Controllers/PortfolioController.cs
│   ├── Models/Portfolio.cs
│   └── Services/PortfolioService.cs
├── MarketDataService/                 # Real-time market data API
│   ├── Controllers/MarketController.cs
│   └── Services/MarketDataService.cs
├── StockAnalysisService/              # Value stock discovery API
├── NewsAnalyticsService/              # News & sentiment API
├── StockPortal.Shared/                # Shared DTOs and models
└── Frontend/
    └── stock-portal-ui/               # React TypeScript app
        ├── src/components/
        │   ├── PortfolioUpload.tsx
        │   ├── StockAnalysis.tsx
        │   ├── MarketNews.tsx
        │   └── MarketIndices.tsx
        └── package.json
```

---

# 🎯 Non-Functional Requirements

## Data Accuracy
- **No Hallucination**: All recommendations based on real market data
- **Real-time Prices**: Alpha Vantage API integration for live data
- **Fundamental Analysis**: Company financial metrics for stock scoring

## Performance
- **Response Times**: < 2 seconds for portfolio analysis
- **Real-time Updates**: Market indices refresh every 30 seconds
- **Scalability**: Microservices can scale independently

## Reliability
- **Error Handling**: Graceful failures with user feedback
- **Data Validation**: Input sanitization for file uploads
- **API Resilience**: Fallback mechanisms for external API failures

**This specification gives you everything needed to rebuild the Stock Recommendation Portal from scratch with modern best practices.**