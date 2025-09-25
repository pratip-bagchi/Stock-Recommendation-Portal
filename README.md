# 📊 Stock Recommendation Portal

A production-ready personal stock recommendation portal built with microservices architecture using .NET Web APIs and React frontend.

## 🎯 Features

### 📈 Component 1: Portfolio Analysis
- **Excel/CSV Upload**: Upload portfolio files with Symbol, Quantity, and Purchase-Price columns
- **Performance Analysis**: View top 5 and worst 5 performing stocks with profit/loss calculations
- **Persistent Storage**: All portfolio data stored in SQL Server database

### 🔍 Component 2: Stock Analysis
- **Value Stocks**: Discover stocks trading near 52-week lows with strong fundamentals
- **Momentum Analysis**: Top 5 highest momentum stocks with comprehensive scoring
- **Smart Filtering**: P/E ratio, P/B ratio, debt-to-equity, ROE analysis

### 📰 Component 3: Market News & Sentiment
- **Top Market News**: 10 most influential market news stories
- **Sentiment Analysis**: AI-powered sentiment scoring and recommendations
- **Market Trends**: Comprehensive market outlook and trading opportunities

### 📊 Component 4: Market Indices
- **Real-time Data**: Current NASDAQ and S&P 500 values and changes
- **Market Overview**: Key market indicators and performance metrics

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│   React Frontend │    │  Portfolio API   │    │  Market Data API │
│   (Port 3000)   │    │   (Port 5001)    │    │   (Port 5002)    │
└─────────────────┘    └──────────────────┘    └──────────────────┘
         │                        │                        │
         └────────────────────────┼────────────────────────┘
                                  │
         ┌────────────────────────┼────────────────────────┐
         │                        │                        │
┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ Analysis API    │    │   SQL Server     │    │   News API       │
│ (Port 5003)     │    │   Database       │    │   (Port 5004)    │
└─────────────────┘    └──────────────────┘    └──────────────────┘
```

## 🚀 Quick Start

### Option 1: Local Development (Recommended for Development)
```bash
./start-local.sh
```

### Option 2: Docker Deployment (Recommended for Production)
```bash
./start-docker.sh
```

### Option 3: Development Mode (Hot Reload)
```bash
./start-dev.sh
```

## 🛠️ Manual Setup

### Prerequisites
- .NET 8 SDK or later
- Node.js 18+ and npm
- Docker Desktop
- SQL Server (LocalDB or Docker)

### Local Development Setup

1. **Start Database**
```bash
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=StockPortal123!" \
  -p 1433:1433 --name stockportal-db \
  -d mcr.microsoft.com/mssql/server:2022-latest
```

2. **Build Backend Services**
```bash
dotnet build StockRecommendationPortal.sln
```

3. **Start Backend Services** (separate terminals)
```bash
cd PortfolioService && dotnet run --urls="https://localhost:5001"
cd MarketDataService && dotnet run --urls="https://localhost:5002"
cd StockAnalysisService && dotnet run --urls="https://localhost:5003"
cd NewsAnalyticsService && dotnet run --urls="https://localhost:5004"
```

4. **Start Frontend**
```bash
cd Frontend/stock-portal-ui
npm install
npm start
```

### Docker Setup

```bash
docker-compose up --build
```

## 🔧 Configuration

### API Keys Setup
1. Get Alpha Vantage API key: https://www.alphavantage.co/support/#api-key
2. Get News API key: https://newsapi.org/register
3. Update configuration files or environment variables

### Database Configuration
- **Connection String**: `Server=localhost;Database=StockPortalDB;User Id=sa;Password=StockPortal123!;TrustServerCertificate=true;`
- **LocalDB**: `Server=(localdb)\\mssqllocaldb;Database=StockPortalDB;Trusted_Connection=true;`

## 📱 Usage

### 1. Portfolio Upload
1. Navigate to Portfolio section
2. Upload CSV/Excel file with columns: Symbol, Quantity, Purchase-Price
3. View performance analysis with top/worst performers

### 2. Value Stock Discovery
1. Go to Analysis section
2. Browse value stocks trading near 52-week lows
3. Review fundamental analysis scores

### 3. Momentum Analysis
1. Check momentum stocks section
2. View highest momentum stocks with scoring details
3. Analyze performance trends

### 4. Market News
1. Visit News section
2. Read top market-influencing news
3. Review sentiment analysis and recommendations

## 🛑 Stop Services

### Local Development
```bash
./stop-local.sh
```

### Docker
```bash
./stop-docker.sh
```

### Development Mode
```bash
./stop-dev.sh
```

## 📋 API Endpoints

### Portfolio Service (`localhost:5001`)
- `POST /api/portfolio/upload` - Upload portfolio file
- `GET /api/portfolio/{id}/performance` - Get portfolio performance
- `GET /api/portfolio/user/{userId}` - Get user portfolios

### Market Data Service (`localhost:5002`)
- `GET /api/market/price/{symbol}` - Get stock price
- `GET /api/market/indices/major` - Get major market indices
- `GET /api/market/fundamentals/{symbol}` - Get stock fundamentals

### Stock Analysis Service (`localhost:5003`)
- `GET /api/analysis/value-stocks` - Get value stock recommendations
- `GET /api/analysis/momentum-stocks` - Get momentum stock analysis
- `GET /api/analysis/value-score/{symbol}` - Calculate value score

### News Analytics Service (`localhost:5004`)
- `GET /api/news/market-news` - Get top market news
- `GET /api/news/market-trends` - Get market trend analysis
- `POST /api/news/sentiment-analysis` - Analyze text sentiment

## 🧪 Testing

### Manual Testing
- Access Swagger UI at each service endpoint (e.g., `https://localhost:5001/swagger`)
- Use the provided sample CSV files for portfolio testing
- Test API endpoints with tools like Postman

### Health Checks
- Portfolio Service: `https://localhost:5001/health`
- Market Data Service: `https://localhost:5002/health`
- Stock Analysis Service: `https://localhost:5003/health`
- News Analytics Service: `https://localhost:5004/health`

## 📊 Monitoring

### View Logs
```bash
# Local development
tail -f logs/*.log

# Docker
./view-logs.sh [service-name]
./view-logs.sh all
```

### Container Status
```bash
docker-compose ps
```

## 🔐 Security

- HTTPS enabled for all services
- Input validation and sanitization
- SQL injection prevention with Entity Framework
- CORS configured for cross-origin requests
- API rate limiting (when using external APIs)

## 🚀 Deployment

### AWS ECS Deployment
1. Build Docker images
2. Push to Amazon ECR
3. Update ECS task definitions
4. Deploy using Infrastructure as Code (Terraform/CDK)

### Environment Variables for Production
```bash
# Database
ConnectionStrings__DefaultConnection=YourProductionConnectionString

# External APIs
ExternalAPIs__AlphaVantage__ApiKey=YourAlphaVantageKey
ExternalAPIs__NewsAPI__ApiKey=YourNewsAPIKey

# Service URLs
ServiceUrls__MarketDataService=https://your-market-service-url
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and test locally
4. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Troubleshooting

### Common Issues

1. **Port already in use**
   ```bash
   lsof -ti:5001 | xargs kill -9  # Kill process on port 5001
   ```

2. **Database connection failed**
   - Ensure SQL Server is running
   - Check connection string in appsettings.json
   - Verify password and server name

3. **npm install fails**
   ```bash
   cd Frontend/stock-portal-ui
   rm -rf node_modules package-lock.json
   npm install
   ```

4. **Docker build fails**
   - Ensure Docker Desktop is running
   - Run `docker system prune` to clean up
   - Check available disk space

### Getting Help
- Check service logs in the `logs` directory
- Review API documentation at `/swagger` endpoints
- Use health check endpoints to verify service status

---

**🎉 Happy Trading! The Stock Recommendation Portal provides data-driven insights to help you make informed investment decisions.**
