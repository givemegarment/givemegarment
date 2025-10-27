# Fibonacci Mean Reversion Trading Strategy

A TradingView Pine Script strategy that uses Fibonacci retracement levels to identify mean reversion opportunities in the market.

## Strategy Overview

This strategy is designed to achieve a **Sharpe Ratio > 1** by focusing on high-probability mean reversion trades at key Fibonacci levels.

### Core Concept

**Mean Reversion**: The strategy assumes that after a strong move, prices tend to retrace to key Fibonacci levels before continuing or reversing. The strategy enters when:
- **LONG**: Price retraces to a lower Fibonacci level (e.g., 61.8%) during an uptrend
- **SHORT**: Price retraces to an upper Fibonacci level during a downtrend

### Key Features

1. **Automatic Fibonacci Level Detection**
   - Dynamically calculates swing highs and lows
   - Plots all major Fibonacci retracement levels (23.6%, 38.2%, 50%, 61.8%, 78.6%)
   - Customizable entry and exit levels

2. **Mean Reversion Filters**
   - RSI momentum filter (only trade oversold/overbought conditions)
   - Trend filter using 200-period MA
   - Session-based trading filter

3. **Risk Management** (Optimized for Sharpe > 1)
   - Configurable stop loss percentage
   - Risk/reward ratio targeting 2.5:1 minimum
   - Optional trailing stop to lock in profits
   - Position sizing as percentage of equity

4. **Performance Tracking**
   - Real-time performance metrics table
   - Win rate, profit factor, and average win/loss tracking
   - Visual indicators for stop loss and take profit levels

## Installation

1. Open TradingView
2. Click on "Pine Editor" at the bottom of the screen
3. Copy the contents of `fibonacci_mean_reversion_strategy.pine`
4. Paste into the Pine Editor
5. Click "Add to Chart"

## Configuration for Sharpe Ratio > 1

To achieve a Sharpe ratio greater than 1, consider the following settings:

### Recommended Starting Parameters

```
Swing Lookback Period: 50-100 bars
Fibonacci Entry Level: 0.618 (61.8% retracement)
Fibonacci Exit Level: 0.236 (23.6% retracement)
Risk/Reward Ratio: 2.5
Stop Loss %: 2.0%
Use Trailing Stop: true
Trailing Stop %: 1.5%
```

### Optimization Tips

1. **Backtest on Multiple Timeframes**
   - 15m-1h for day trading
   - 4h-1D for swing trading
   - Higher timeframes typically produce more reliable signals

2. **Asset Selection**
   - Works best on liquid assets (BTC, ETH, major forex pairs, indices)
   - Trending assets with clear swing points
   - Avoid low-volume or highly erratic assets

3. **Filter Optimization**
   - Enable both Momentum and Trend filters for higher win rate
   - Adjust RSI oversold/overbought levels based on asset volatility
   - Use 200 MA for trend on daily charts, 50 MA for intraday

4. **Risk Management Tuning**
   - Increase Risk/Reward ratio to 3:1 or higher for better Sharpe
   - Reduce position size if drawdowns are too large (try 5-8% per trade)
   - Enable trailing stop to lock in profits during strong moves

5. **Market Conditions**
   - Strategy performs best in ranging or mean-reverting markets
   - Reduce position size or disable during strong trending periods
   - Use session filter to avoid low-liquidity periods

## Parameter Guide

### Fibonacci Settings
- **Swing Lookback Period** (10-200): Number of bars to detect swing highs/lows. Larger values = smoother but slower signals
- **Fibonacci Entry Level** (0.236-0.786): Retracement level for entries. 0.618 is the "golden ratio" and most popular
- **Fibonacci Exit Level** (0-0.5): Target level for exits. Lower = quicker exits

### Risk Management
- **Risk/Reward Ratio** (1.0-5.0): Target profit as multiple of stop loss. Higher = better Sharpe but lower win rate
- **Stop Loss %** (0.5-5.0): Distance from entry to stop loss. Adjust based on asset volatility
- **Trailing Stop %** (0.5-3.0): Distance for trailing stop to lock in profits

### Filters
- **RSI Period** (5-50): Period for momentum calculation. Standard is 14
- **RSI Oversold** (20-40): Threshold for long entries. Lower = more selective
- **RSI Overbought** (60-80): Threshold for short entries. Higher = more selective
- **Trend MA Period** (50-300): Moving average for trend filter. 200 is standard

## Strategy Logic

### Entry Conditions

**LONG Entry:**
```
1. Price retraces to or below Fibonacci entry level (e.g., 61.8%)
2. Price is above swing low
3. RSI is oversold (< 30) if momentum filter enabled
4. Price is above trend MA if trend filter enabled
5. Within trading session if session filter enabled
```

**SHORT Entry:**
```
1. Price retraces to or above inverse Fibonacci level
2. Price is below swing high
3. RSI is overbought (> 70) if momentum filter enabled
4. Price is below trend MA if trend filter enabled
5. Within trading session if session filter enabled
```

### Exit Conditions

- **Take Profit**: Automatically set based on Risk/Reward ratio
- **Stop Loss**: Percentage-based from entry
- **Trailing Stop**: Optional, adjusts stop as price moves in favorable direction

## Performance Metrics

The strategy displays a real-time performance table showing:
- Total Trades
- Win Rate (target: 50%+)
- Profit Factor (target: 1.5+)
- Net Profit
- Average Win/Loss

### Sharpe Ratio Calculation

While Pine Script doesn't natively calculate Sharpe ratio in the table, you can view it in TradingView's Strategy Tester:
1. Click "Strategy Tester" tab at bottom
2. Look for "Sharpe Ratio" in the performance summary

**Target Sharpe Ratio: > 1.0**
- Sharpe > 1 = Good (acceptable risk-adjusted returns)
- Sharpe > 2 = Very Good
- Sharpe > 3 = Excellent

## Backtesting Recommendations

1. **Test Period**: Use at least 1 year of data, preferably 2-3 years
2. **Include Costs**: Strategy includes 0.1% commission and 2 ticks slippage
3. **Initial Capital**: $10,000 default, adjust based on your account size
4. **Position Size**: 10% of equity per trade (conservative)

## Common Issues and Solutions

### Low Sharpe Ratio (< 1)
- Increase Risk/Reward ratio
- Enable more filters (momentum + trend)
- Reduce trading frequency (increase lookback period)
- Use higher timeframe

### Too Few Trades
- Decrease lookback period
- Widen Fibonacci entry level range
- Relax RSI thresholds
- Disable some filters

### High Drawdown
- Reduce position size
- Tighten stop loss
- Enable trailing stop
- Add trend filter

### Low Win Rate
- Use more restrictive RSI levels
- Enable trend filter
- Increase lookback period for better swing detection

## Alert Setup

The strategy includes alert conditions for:
- Long entry signals
- Short entry signals

To set up alerts:
1. Click the "..." menu on the strategy
2. Select "Add Alert"
3. Choose "Long Entry Signal" or "Short Entry Signal"
4. Configure notification method (email, SMS, webhook, etc.)

## Version History

- **v1.0** (2025-10-27): Initial release
  - Fibonacci retracement detection
  - Mean reversion logic
  - RSI and trend filters
  - Risk management system
  - Performance metrics display

## Disclaimer

This strategy is for educational purposes only. Past performance does not guarantee future results. Always test strategies thoroughly before using real capital. Consider your risk tolerance and never risk more than you can afford to lose.

## License

MIT License - Feel free to modify and adapt to your needs.
