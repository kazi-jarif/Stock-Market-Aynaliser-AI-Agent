📈 Stock Market Analyzer AI Agent
This project is a professional "AI-powered Stock Market Analysis Agent" built using [n8n](https://n8n.io/). It automatically fetches technical stock charts for any given ticker (e.g., AAPL, TSLA) and uses Google Gemini AI to provide a detailed technical analysis and investment outlook.

✨ Features
- Telegram Integration:Send a stock ticker to your Telegram bot and get an instant report.
- Automated Chart Generation:Fetches advanced charts with MACD indicators and volume data using the Chart-img API.
- Advanced AI Analysis:Utilizes Google Gemini to interpret candlestick patterns and market sentiment.
- Concise Reporting:Delivers data-driven insights under 800 characters, including risk allocation and investment suggestions.
- Memory Support:Equipped with a Window Buffer Memory to maintain context during conversations.

🛠 Tech Stack
- n8n(Workflow Automation)
- Google Gemini API (Large Language Model)
- Telegram Bot API (User Interface)
- Chart-img API (Financial Visualization)

🚀 Setup Instructions
1. Import Workflow: Download the `stock market aynaliser agent.json` file from this repo and import it into your n8n instance.
2. Configure Credentials:
   - Telegram API:Connect your bot token.
   - Google Gemini API:Add your Google AI (PaLM/Gemini) API key.
   - Chart-img API:Insert your API key into the HTTP Request node.
3. Activate:Set the workflow to "Active"
4. Usage:Message your Telegram bot with a ticker symbol

📊 Analysis Structure
The agent provides reports in the following format:
- Candlestick Position:** Brief description of the current trend.
- Market Review:** Summary of current sentiment.
- Investment Outlook:** Direct Yes/No recommendation.
- Risk Allocation:** Suggested percentage of portfolio to invest.

⚠️ Disclaimer
This tool is for educational and informational purposes only. It does not constitute financial advice. Always perform your own due diligence before investing in the stock market.

---
Developed by Kazi Jarif🚀
