---
name: backtest
description: Run the full daily operations workflow for the WaveformTheory stock trading system - backtest, analyze, update holdings, create logs, and deploy web dashboard. Use when user says /backtest, "回测", "运行回测", "每日操作", "deploy", "更新持仓", or similar commands that suggest running analysis on stock holdings.
---

# Backtest - WaveformTheory Daily Operations

## Purpose

Execute the complete daily stock analysis workflow: read daily operations → run wave+ruthless backtests → provide trading suggestions with Fib analysis → update all holdings files → deploy web dashboard.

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

Knowledge base: `知识库/无情操盘手/` — trading system documents (buy/sell signals, strategies, discipline)
- `买点系统.md` — B1 / B1-Fib / B2 / B3 / B砖 five entry signals
- `卖点系统.md` — 放飞止盈 + S1~S5 出货信号 + 逃顶铁律
- `战法说明.md` — 标准战法 + 碗大战法 + Fib B1 路径
- `分析协议.md` — 8-step analysis protocol + output template
- `砖柱体系.md` — MACD four-color brick energy system
- `暴力K线.md` — Violent K-line identification and strategy
- `铁血纪律.md` — Risk control + position sizing + stop-loss rules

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

**基础回测数据：**
- Wave 1Y/2Y P&L, win rate, max drawdown
- Ruthless 1Y/2Y P&L
- MACD state (histogram value, current directional trend, 金叉/死叉)
- DEMA white/yellow line position and direction

**B1-Fib 信号扫描（新增）：**
- 是否存在明确主升浪（白>黄 + N型结构）
- 当前价格是否在 Fib 0.618 支撑位附近
- 是否出现止跌企稳信号（十字星/锤子线/小阳线）
- 如有 Fib B1 信号 → 建议分批建仓（首批20-30%尾盘打底，二批横盘期低吸，三批突破后回踩补回）

**放飞止盈判断（新增）：**
- 光头阳线突破 Fib 压力位 → 建议放飞 30-40%
- 长上影线打到 Fib 压力位 + 上影线 > 实体 2 倍 → 建议放飞 30-50%
- 阶段新高 + 长上影线共振 → 建议放飞 30-50%

**风险综合评估：**
- B1/B砖 买点是否触发
- S1~S5 出货信号是否触发
- 死叉/黄线破位风险
- 止损位建议（标准战法: 暴力K低点 > B1日低点 > 黄线；B1-Fib: Fib 0.618尾盘/暴力K低点 > 黄线）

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

**日总结** must include:
- 组合概况（持仓数、现金比例）
- B1-Fib 信号汇总（哪些标的出现 Fib B1 机会）
- 放飞触发汇总（哪些标的触发放飞条件）

### STEP 6: Update holdings files
- **`持仓/仓位总览.md`**: Update table (stock, code, cost, current price, P&L, position, MACD, Fib状态), rewrite operation notes. Each stock's section must now include Fib position analysis.
- **`持仓/<stock>.md`**: Update/create per-stock file with: code, strategy, backtest_return_1Y, backtest_return_2Y, win_rate_1Y, win_rate_2Y, stop_loss, stop_loss_hard, target, risk_level, fib_status, fib_entry_zone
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

- Terminal: backtest summary table (stock, cost, position, 1Y/2Y wave, 1Y/2Y ruthless, MACD, Fib signals)
- `server/wave_backtest.json` — full backtest data
- `持仓/仓位总览.md` — updated holdings table with Fib analysis
- `持仓/<stock>.md` — updated per-stock strategy files with Fib fields
- `日志/YYYY-MM-DD.md` — daily operation log with Fib/放飞 summary
- Web dashboard at http://127.0.0.1:8002/ with latest data

## Error handling

- **fetch_kline failed**: Retry once; if still fails, skip that stock and note it
- **PORTFOLIO mismatch**: Check dailyOperations for sell/buy instructions not yet reflected
- **Web port 8002 occupied**: Kill old uvicorn process first, then restart
- **Python not found**: Use system python3 or python, ensure dependencies are installed
