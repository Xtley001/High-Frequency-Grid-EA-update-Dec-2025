# HFT Grid Trading Bot (MQL5 Expert Advisor)

## Overview

This is a High-Frequency Trading (HFT) bot implemented as an Expert Advisor (EA) for MetaTrader 5 (MT5). The bot is designed for trading major forex pairs (EURUSD, GBPUSD, USDJPY, AUDUSD) and gold (XAUUSD). It uses a grid-like strategy with pending stop orders, trailing stops, and risk management features to capitalize on market movements during specific trading sessions.

The strategy involves placing buy/sell stop orders at calculated distances from the current price, modifying them dynamically based on spreads and market conditions, and managing open positions with trailing stops. It incorporates money management options like fixed lots or percentage-based risking.

**Author:** Christley Olubela  
**Contact:** @xtley001  
**Version:** 2.03  

**Important Disclaimer:** This bot is for educational and testing purposes only. Trading involves significant risk of loss and is not suitable for all investors. Past performance is not indicative of future results. Use at your own risk, and always backtest thoroughly before deploying on a live account. The author is not responsible for any losses incurred.

## Features

- **Multi-Symbol Support:** Trades on up to 5 symbols (EURUSD, GBPUSD, USDJPY, AUDUSD, XAUUSD), configurable via inputs.
- **Session-Based Trading:** Restricts trading to optimal hours for each symbol (in Nigeria time, WAT/UTC+1), avoiding low-liquidity periods.
- **Dynamic Order Placement:** Places and modifies pending buy/sell stop orders based on spreads, distances, and market volatility.
- **Trailing Stops:** Implements dynamic trailing stops that adjust based on price movement, with buffers and increments for protection.
- **Risk Management:**
  - Lot sizing: Fixed lots or percentage of balance/equity/free margin.
  - Maximum drawdown shutdown.
  - Maximum concurrent positions.
  - Spread filters to avoid high-cost trades.
- **Spread and Commission Handling:** Monitors average spreads and incorporates commissions into calculations.
- **Market Hours Filter:** Only trades during weekdays (Sunday evening to Friday evening in WAT).
- **Error Handling and Logging:** Prints errors and key events for debugging.

## Requirements

- MetaTrader 5 platform.
- A broker account with support for the selected symbols.
- Sufficient account balance for the chosen risk settings (recommended minimum: $1000 for micro lots).

## Installation

1. Download the `.mq5` file containing the code.
2. Open MetaTrader 5.
3. Go to **File > Open Data Folder**.
4. Navigate to **MQL5 > Experts** and paste the `.mq5` file there.
5. Compile the EA in the MetaEditor (F7).
6. Attach the EA to a chart for one of the supported symbols (e.g., EURUSD M1 timeframe).
7. Configure the input parameters as needed.

## Usage

- Attach the EA to a chart. It will initialize and start trading based on the configured symbols and sessions.
- Monitor the Experts tab in MT5 for logs.
- The EA automatically shuts down if maximum drawdown is reached and closes all positions.
- Backtest in MT5 Strategy Tester with historical data for your broker.

### Input Parameters

#### GENERAL SETTINGS
- **InpMagic (int):** 12345 - Unique magic number for identifying trades.
- **Slippage (int):** 1 - Maximum slippage in points for order execution.
- **MaxPositions (int):** 10 - Maximum open positions across all symbols.
- **MaxDrawdown (double):** 20.0 - Percentage drawdown to shut down the EA.

#### SYMBOL SETTINGS
- **TradeEURUSD (bool):** true - Enable trading EURUSD.
- **TradeGBPUSD (bool):** true - Enable trading GBPUSD.
- **TradeUSDJPY (bool):** true - Enable trading USDJPY.
- **TradeAUDUSD (bool):** true - Enable trading AUDUSD.
- **TradeXAUUSD (bool):** true - Enable trading XAUUSD.

#### MONEY MANAGEMENT
- **LotType (enum):** Fixed_Lots - Lot sizing method (Fixed_Lots, Pct_of_Balance, Pct_of_Equity, Pct_of_Free_Margin).
- **FixedLot (double):** 1.0 - Fixed lot size if LotType is Fixed_Lots.
- **RiskPercent (double):** 0.5 - Risk percentage for dynamic lot sizing.

#### TRADE SETTINGS
- **Delta (double):** 0.5 - Multiplier for order distance based on spread.
- **MaxDistance (double):** 7 - Maximum multiplier for order placement distance.
- **Stop (double):** 10 - Multiplier for stop loss size based on spread.
- **MaxTrailing (int):** 4 - Multiplier for when trailing stop activates.
- **MaxSpread (int):** 9999 - Maximum allowed spread in points.
- **Secs (int):** 60 - Interval (seconds) for order modifications.

## Trading Logic

1. **Initialization:** Sets up sessions, symbols, and dynamic arrays for each symbol.
2. **Market Check:** Ensures market is open and within symbol-specific sessions.
3. **Spread Monitoring:** Calculates average spread over 30 ticks, adjusts distances and stops accordingly.
4. **Order Management:**
   - Places buy/sell stop orders if none pending and conditions met.
   - Modifies pending orders to follow price while respecting freezes and mins.
5. **Position Management:** Applies trailing stops to open positions based on profit thresholds.
6. **Risk Controls:** Limits positions, checks drawdown, and filters high spreads.

## Performance Notes

- Backtested on historical data, but live performance may vary due to slippage, spreads, and execution delays.
- Optimized for low-latency brokers; high spreads can reduce profitability.
- Commission is factored into pip value calculations from history.

## Suggested Improvements

For better performance, especially in live markets:
- **Spread and Commissions Optimization:** Focus on integrating more advanced spread monitoring, such as adaptive deltas based on broker-specific costs. High spreads from native brokers can significantly impact profitability—test with multiple brokers to find low-spread options.
- **Direct Market Access (DMA) Refactoring:** Refactor the bot to support DMA brokers (e.g., via FIX API or custom integrations) instead of relying on MT5's broker bridge. Native broker spreads often "kill" strategies in live trading due to markups; DMA can provide tighter spreads and faster execution.
- **Additional Enhancements:**
  - Add volatility filters (e.g., using ATR) to adjust deltas dynamically.
  - Implement news event avoidance to skip high-impact periods.
  - Enhance lot sizing with compounding or martingale options (with caution).
  - Integrate machine learning for predicting optimal entry distances.

If you'd like to contribute or report issues, feel free to reach out!

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details (if applicable). Use and modify at your own risk.
