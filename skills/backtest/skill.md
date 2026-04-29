---
name: backtest
description: Run the full daily operations workflow for the WaveformTheory stock trading system - backtest, analyze, update holdings, create logs, and deploy web dashboard. Use when user says /backtest, "回测", "运行回测", "每日操作", "deploy", "更新持仓", or similar commands that suggest running analysis on stock holdings.
---

# Backtest - WaveformTheory Daily Operations

## Purpose

Execute the complete daily stock analysis workflow: read daily operations → run wave+ruthless backtests → provide trading suggestions → update all holdings files → deploy web dashboard.

## When to use me

- `/backtest` or `/回测`
- "运行回测"、"回测一下"
- "更新持仓"、"deploy"、"部署"
- "每日操作"、"daily operations"
- Any command implying analysis/update on stock holdings

## When NOT to use me

- Looking at historical logs only (use `/日志`)
- Checking holdings without running backtest (use `/持仓`)
- Running a single stock analysis without the full workflow

## Project context

Project root: `D:/work/WaveformTheory-Clean`

Key files:
- `dailyOperations.txt.txt` — today's buy/sell/hold operations (user edits this)
- `脚本/run_full_backtest.py` — backtest script (PORTFOLIO array must match holdings)
- `持仓/仓位总览.md` — holdings table + operation notes
- `持仓/<stock>.md` — per-stock strategy config
- `日志/YYYY-MM-DD.md` — daily log (frontmatter + table + summary)
- `server/app.py` — FastAPI web server
- `server/feishu_bot.py` — Feishu bot handler
- `server/wave_backtest.json` — backtest results (auto-generated)

## Workflow

### STEP 1: Read dailyOperations
Read `D:/work/WaveformTheory-Clean/dailyOperations.txt.txt`. Extract:
- Stocks sold (清仓) — remove from portfolio
- Stocks bought (建仓/加仓) — add/update in portfolio
- Position changes (仓位变动) — update position percentage
- Today's cost prices (成本) — update cost

### STEP 2: Update PORTFOLIO in backtest script
Edit `D:/work/WaveformTheory-Clean/脚本/run_full_backtest.py`:
- Update the `PORTFOLIO` list with current holdings
- Format: `("code", "stock_name", cost_price, position_pct)`
- Example: `("002202", "金风科技", 25.439, 17.2)`
- Remove sold stocks, add new ones, update costs/positions

### STEP 3: Run backtest
```bash
cd D:/work/WaveformTheory-Clean
python 脚本/run_full_backtest.py
```
This generates `server/wave_backtest.json` with wave theory + ruthless trader data for 1Y and 2Y periods.

### STEP 4: Analyze & suggest
For each stock, summarize:
- Wave 1Y/2Y P&L, win rate, max drawdown
- Ruthless 1Y/2Y P&L
- MACD state (histogram value, current directional trend)
- DEMA white/yellow line position
- Risk assessment and operation suggestion

### STEP 5: Create daily log
Create `D:/work/WaveformTheory-Clean/日志/YYYY-MM-DD.md` with:
```yaml
---
date: YYYY-MM-DD
weekday: 周X
---
```
Then a table: 操作, 股票, 仓位变化, 价格区间
Then three sections: 日总结, 风险提示, 利好信号

### STEP 6: Update holdings files
- **`持仓/仓位总览.md`**: Update table (stock, code, cost, current price, P&L, position, MACD), rewrite operation notes
- **`持仓/<stock>.md`**: Update/create per-stock file with code, strategy, backtest_return, win_rate, stop_loss, target, risk_level
- **IMPORTANT**: Use real closing prices from `fetch_kline` (`klines[-1]["close"]`), never use DEMA white/yellow values as current price

### STEP 7: Deploy web
```bash
cd D:/work/WaveformTheory-Clean
export FEISHU_APP_ID=cli_a97a3b98a7f99cb6
export FEISHU_APP_SECRET=0vGOlQhUDJhQ0KrULYspSeTa6n17dp7a
python -m uvicorn server.app:app --host 0.0.0.0 --port 8002
```
Start in background. The web dashboard is at http://127.0.0.1:8002/
If ngrok is needed for Feishu callbacks:
```bash
cd D:/work/WaveformTheory-Clean
./ngrok http 8002
```

## Outputs

- Terminal: backtest summary table (stock, cost, position, 1Y/2Y wave, 1Y/2Y ruthless, MACD)
- `server/wave_backtest.json` — full backtest data
- `持仓/仓位总览.md` — updated holdings table
- `持仓/<stock>.md` — updated per-stock strategy files
- `日志/YYYY-MM-DD.md` — daily operation log
- Web dashboard at http://127.0.0.1:8002/ with latest data

## Error handling

- **fetch_kline failed**: Retry once; if still fails, skip that stock and note it
- **PORTFOLIO mismatch**: Check dailyOperations for sell/buy instructions not yet reflected
- **Web port 8002 occupied**: Kill old uvicorn process first, then restart
- **Python not found**: Use system python3 or python, ensure dependencies are installed
