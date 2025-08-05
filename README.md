# Moving Average Crossover Strategy - Backtest Report

## Strategy Overview
This implementation tests a simple moving average crossover strategy on 1-minute ETHUSDT price data. The strategy uses two simple moving averages (SMAs) to generate trading signals:
- **Short-term SMA**: Variable periods (5, 10, or 30)
- **Long-term SMA**: Variable periods (20, 50, or 120)

## Trading Logic
- **Buy Signal**: When the short-term SMA crosses above the long-term SMA
- **Sell Signal**: When the short-term SMA crosses below the long-term SMA
- **Position Sizing**: All-in, all-out approach (100% of available capital on each signal)

## Key Assumptions
1. **No Transaction Costs**: Trades are executed without any fees or slippage
2. **Perfect Execution**: All trades are executed at the exact close price
3. **Liquidity**: Sufficient liquidity to execute all trades at desired prices
4. **Data Quality**: The provided 1-minute OHLCV data is accurate

## Implementation Details
- **Data Period**: 1-minute intervals for ETHUSDT
- **Initial Capital**: $10,000 USD
- **Position Management**: Fully invested or fully in cash (no partial positions)
- **Signal Detection**: Uses shift comparison to detect actual crossovers

## Performance Metrics
The strategy performance is evaluated using:
- Total return percentage
- Number of trades executed
- Win rate (percentage of profitable trades)
- Maximum drawdown
- Comparison to buy-and-hold strategy

## Experimental Results

### SMA Period Combinations Tested
Three different SMA period combinations were tested to optimize strategy performance:

1. **5-20 SMA**: Short-term (5-period) and long-term (20-period)
2. **10-50 SMA**: Short-term (10-period) and long-term (50-period)
3. **30-120 SMA**: Short-term (30-period) and long-term (120-period)

### Performance Comparison

| Metric | 5-20 SMA | 10-50 SMA | 30-120 SMA |
|--------|----------|-----------|------------|
| Total Return (%) | 44.07 | 33.66 | -8.13 |
| Number of Trades | 17,035 | 7,510 | 2,918 |
| Win Rate (%) | 34.47 | 32.73 | 33.93 |
| Maximum Drawdown (%) | 36.62 | 45.55 | 39.42 |
| Strategy vs Buy & Hold (%) | -2.18 | -12.59 | -54.38 |

### Key Findings

**Best Performing Combination**: The 5-20 SMA combination achieved the highest total return (44.07%) and lowest maximum drawdown (36.62%), making it the most effective configuration.

**Trade Frequency Impact**: Shorter SMA periods (5-20) generated significantly more trades (17,035) compared to longer periods (30-120) which produced only 2,918 trades. Higher trade frequency led to better performance in this case.

**Win Rate Consistency**: All three combinations maintained similar win rates (32-35%), indicating that the strategy's accuracy is relatively stable across different timeframes.

**Drawdown Analysis**: The 10-50 SMA combination experienced the highest maximum drawdown (45.55%), while the 5-20 SMA showed the most favorable risk-adjusted performance.

## Files Generated
1. `backtest_report.csv`: Detailed trade-by-trade analysis
2. `backtest_summary.csv`: Summary statistics and performance metrics
3. Results for each SMA combination in separate sub-folders within the 'results' directory, with the 10-50 combination results and plots (output.png) also available in the main project folder 

## Limitations and Considerations
- This is a simplified backtest that doesn't account for real-world trading constraints
- No consideration of market impact or slippage
- Assumes continuous market access and instant execution
- Past performance doesn't guarantee future results

## Next Steps for Enhancement
- Add transaction costs (e.g., 0.1% per trade)
- Add risk management features (stop-loss, position sizing)
- Include additional technical indicators
- Perform out-of-sample testing