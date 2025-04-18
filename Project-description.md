# 1 Initial Situation  
Efficient investment decisions require rapid access to current market data. Manual analysis of stock prices is time-consuming and prone to errors. An automated trading solution helps make fast, data-driven decisions.

# 2 Idea  
The web app Quantr automatically analyzes collected stock market data using machine learning models, provides graphical representations of price movements, and delivers automated buy and sell recommendations. The app allows users to apply a targeted strategy per asset and to receive timely visual market signals.

# 3 Benefits  
- Efficient, automated analysis of stock market data.  
- Clear, visual representation of investment decisions.  
- Fast and actionable support through buy/sell signals.  
- Individual customization of the trading strategy per asset.

# 4 State of the Art / Competitive Analysis  
Similar solutions already exist, such as TradingView[1] or eToro[2], which offer comprehensive charting and trading tools. However, Quantr differentiates itself through targeted use of machine learning for generating automatic recommendations and simplified application of a specific strategy per asset, focusing on internal and non-commercial use.

# 5 Main Process (Context Scenario)  
- Selection of a specific trading strategy.  
- Automatic data collection.  
- ML models generate price predictions and buy/sell signals.  
- Immediate recommendations (buy/sell) upon asset view.  
- Monitoring selected assets on the dashboard with price charts.

# 6 Further Requirements  

## 6.1 Functional Requirements  
- Display price movements of selected assets.  
- Ability to select exactly one strategy per asset.  
- Immediate display of buy/sell recommendations upon viewing an asset.

## 6.2 Non-Functional Requirements  
- Reliable and rapid processing of data and model predictions.  
- Responsive and intuitive user interface.  
- Compliance with data protection and security standards.

# 7 Resources  
- Development team (frontend, backend, ML experts).  
- Data sources (Telegram, Polygon.io, yFinance).  
- Cloud-based infrastructure (SQL, Python, React, TypeScript).  
- GitHub Actions for CI/CD.

# 8 Risks  
- Quality of ML predictions could be insufficient, complicating decision-making.  
- Delays in real-time data availability could negatively impact decision efficiency.

# 9 Rough Planning  

## 9.1 Use Case  
- User logs in and views the asset overview.  
- Selection of a strategy for each specific asset.  
- User receives immediate buy or sell recommendations upon opening an asset page.

## 9.2 Risk  
Continuous monitoring of data quality and optimization of ML models.

# 10 Economic Viability  
The primary intention is developing the application for internal use, aiming at increasing capital through profitable trades. At the beginning, additional income streams play a secondary role. Should the tool be monetized in the future, this can be realized through a subscription model or transaction fees. Both offer constant revenue streams that can be dynamically adjusted according to current needs (maintenance costs, API access costs, own transaction fees, etc.).

# 11 Outlook  
The goal of this project is to create a prototype of a trading app. It will graphically display the price movements of assets, provide users with actionable recommendations (buy or sell) based on the chosen strategy, and execute trades. Alongside the prototype, documentation will be created explaining how to use the application and briefly outlining the available strategies.

