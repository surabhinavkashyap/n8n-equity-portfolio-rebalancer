# AI Equity Portfolio Rebalancer (n8n)

An automated AI-powered equity portfolio rebalancer built in **n8n**. It fetches end-of-day (EOD) market prices via MarketStack, evaluates portfolio allocations against target weights in Google Sheets using an OpenAI-backed AI Agent, updates the sheet with recommended trades, and sends summary alerts via Gmail and Pushover.

## Architecture

1. **Form Trigger (`On form submission`)**: Initiates the rebalancing workflow on demand via an n8n web form.
2. **AI Agent (`Portfolio Rebalancer Agent`)**: Orchestrates the rebalancing logic using the connected **OpenAI Chat Model** and tools:
   - **Read Portfolio (`Google Sheets - Read`)**: Reads current holdings, share counts, and target percentages from the portfolio Google Sheet.
   - **Fetch MarketStack EOD (`HTTP Request`)**: Calls the MarketStack EOD API (`GET http://api.marketstack.com/v1/eod/latest`) to retrieve latest closing prices for each ticker.
   - **Update Portfolio (`Google Sheets - Update`)**: Writes updated prices, market values, actual percentages, recommended actions (`BUY` / `SELL` / `HOLD`), and trade share quantities back to the Google Sheet.
3. **Notifications**:
   - **Send Gmail Summary (`Gmail`)**: Emails a detailed rebalancing summary report.
   - **Send Pushover Alert (`Pushover`)**: Sends a concise push notification alert upon completion.

## Google Sheet Column Schema

Create a Google Sheet with the following columns:

| Column | Description |
| :--- | :--- |
| `Ticker` | Stock/ETF ticker symbol (e.g., `AAPL`, `MSFT`, `VOO`) |
| `Asset_Class` | Asset classification (e.g., `US Equity`, `Tech`, `Bond`) |
| `Shares` | Current number of shares held |
| `Price` | Latest EOD share price (updated by MarketStack) |
| `Market_Value` | Current position value (`Shares * Price`) |
| `Target_Pct` | Target portfolio allocation percentage |
| `Actual_Pct` | Current portfolio allocation percentage |
| `Action` | Recommended action (`BUY`, `SELL`, or `HOLD`) |
| `Trade_Shares` | Number of shares to buy or sell to reach target weight |

## Setup Instructions

1. **Import Workflow**: Download `workflow.json` and import it into your n8n instance (**Workflows -> Import from File**).
2. **Configure Credentials**:
   - **OpenAI**: Add your OpenAI API key to the `OpenAI Chat Model` node.
   - **Google Sheets & Gmail**: Connect your Google OAuth2 credentials to the `Read Portfolio`, `Update Portfolio`, and `Send Gmail Summary` nodes.
   - **MarketStack**: Replace `YOUR_MARKETSTACK_API_KEY` in the `Fetch MarketStack` HTTP Request node (`access_key` query parameter).
   - **Pushover**: Configure your Pushover API token and replace `YOUR_PUSHOVER_USER_KEY` in the `Send Pushover Alert` node.
3. **Configure Identifiers**:
   - Replace `YOUR_GOOGLE_SHEET_ID` in both Google Sheets nodes with your spreadsheet ID.
   - Replace `YOUR_EMAIL@example.com` in the `Send Gmail Summary` node with your recipient email address.
4. **Publish & Run**: Publish the workflow and submit the Form Trigger URL to run a rebalance.
