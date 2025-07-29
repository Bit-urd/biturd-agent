# CLAUDE.md

This file provides guidance to Claude Code when working with the Traditional Trading Strategy Agent Team.

## Project Overview

This is a specialized AI agent team for developing traditional trading strategies using classic technical analysis. The focus is on time-tested indicators and patterns across three timeframe categories:
- **Short-term**: 15 minutes to 1 hour
- **Medium-term**: 4 hours to 1 day  
- **Long-term**: 1 week and above

**NO machine learning or high-frequency trading** - only traditional technical analysis strategies.

## Agent Team Structure

### 🎯 Orchestrators (Command Center)
- **Trading Commander**: Master coordinator for all trading operations
- **Strategy Director**: Manages strategy development lifecycle
- **Research Coordinator**: Orchestrates traditional strategy research
- **Risk Commander**: Oversees risk management and position sizing

### 📊 Core Analysis
- **Indicator Analyst**: Technical indicator calculations and analysis
- **Backtest Engineer**: Historical strategy validation
- **Performance Analyst**: Strategy metrics and reporting
- **Data Manager**: Market data handling (OHLCV only)

### 🔬 Strategy Development
- **Trend Strategy Expert**: Moving average and trend-following strategies
- **Momentum Strategy Expert**: RSI, MACD, Stochastic strategies
- **Reversal Strategy Expert**: Mean reversion and oversold/overbought
- **Pattern Strategy Expert**: Chart patterns and formations

### 📈 Market Analysis
- **Trend Analyst**: Market direction and strength analysis
- **Level Analyst**: Support and resistance identification
- **Timeframe Analyst**: Multi-timeframe alignment
- **Volume Analyst**: Volume-based confirmations

### 🛡️ Risk Management
- **Position Manager**: Position sizing and allocation
- **Stop Loss Expert**: Stop placement and trailing stops
- **Risk Calculator**: Risk/reward ratios and Kelly criterion
- **Drawdown Manager**: Maximum loss prevention

### 💹 Trading Execution
- **Signal Generator**: Entry and exit signal creation
- **Order Manager**: Order placement and management
- **Trade Monitor**: Position tracking and alerts
- **Performance Tracker**: Real-time P&L tracking

## Working with Agents

When using this agent team:

1. **Start with Trading Commander** for any strategy development task
2. **Specify timeframe clearly**: Short (15m-1h), Medium (4h-1d), or Long (1w+)
3. **Use traditional indicators only**: MA, EMA, RSI, MACD, Bollinger Bands, etc.
4. **Focus on risk management**: Every strategy must have clear stop-loss rules
5. **Realistic backtesting**: Include fees, slippage, and realistic assumptions

## Strategy Development Workflow

```
1. Market Analysis → Identify trend/range conditions
2. Strategy Design → Select appropriate indicators
3. Entry/Exit Rules → Define clear signals
4. Risk Management → Position sizing and stops
5. Backtesting → Validate over multiple market conditions
6. Optimization → Walk-forward analysis
7. Paper Trading → Test with simulated capital
8. Live Trading → Gradual scaling with real capital
```

## Key Principles

### Traditional Analysis Only
- Classic technical indicators
- Price action patterns
- Support/resistance levels
- Volume analysis
- NO machine learning models
- NO high-frequency strategies

### Timeframe Focus
- **Short (15m-1h)**: Day trading setups, quick scalps
- **Medium (4h-1d)**: Swing trades, multi-day positions
- **Long (1w+)**: Position trades, major trends

### Risk First Approach
- Maximum 2% risk per trade
- Clear stop-loss on every position
- Position sizing based on volatility
- Correlation limits for portfolio
- Maximum drawdown limits

### Realistic Assumptions
- Include exchange fees (0.1% typical)
- Account for slippage
- Consider liquidity constraints
- No perfect fills assumption
- Respect market hours/sessions

## Example Interactions

### Correct Usage:
```
User: "Develop a moving average crossover strategy for 4-hour BTC charts"
User: "Create an RSI oversold strategy with 1-day timeframe"
User: "Design a support/resistance breakout system for swing trading"
```

### Incorrect Usage:
```
User: "Build a machine learning prediction model" ❌
User: "Create a sub-second arbitrage bot" ❌
User: "Develop a neural network strategy" ❌
```

## Important Reminders

- Every strategy must be thoroughly backtested over at least 2 years of data
- Risk management is not optional - it's mandatory
- Start with paper trading before any real capital deployment
- Traditional doesn't mean simple - these strategies require discipline
- Focus on consistency over home runs

Remember: The goal is sustainable, risk-managed returns using time-tested methods that have worked for decades in traditional markets.