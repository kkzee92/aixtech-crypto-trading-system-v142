# Enhanced Trading Strategies by Asset Class (v142)

All strategies are multi-factor, regime-aware (multi-window clustering with short/long consensus + entropy weighting + volume oscillators + multi-horizon agreement), and return structured signals with bias, score, size_factor. Position sizing is volatility-targeted, adaptive, and anomaly-aware.

## Majors (BTC, ETH)
Hybrid trend (EMA short/long + Supertrend/Ichimoku/Keltner + HMA/TSI/Aroon/TRIX/MFI/ROC/StochRSI/Vortex/Elder Ray/Chaikin proxies + multi-horizon consensus + TSI/Klinger/Awesome Oscillator/Force Index/CMF) + mean reversion (RSI, Stoch, Williams, CCI, BB, MFI) with volume confirmation (OBV, CMF, Klinger, Force, MFI, Chaikin), price-RSI divergence proxies, funding rate adjustment, on-chain activity proxy, and volatility scaling/targeting. Enhanced regime filter (incl. entropy + volume + multi-horizon) suppresses signals in stress/chaos. Adaptive ADX boost for strong trends.

## Large Alts / Alts
Relative strength proxies + MACD + volume + momentum indicators (AO, Force, TSI, Aroon, ROC, Vortex, multi-horizon) + BTC regime filter. Reduced size when BTC is stressed; multi-window confirmation and volume oscillator alignment.

## DeFi
Protocol metrics proxies (TVL/fee via on-chain) + price/RSI + on-chain activity + divergence + MFI + volume oscillators (Klinger, Force, AO, CMF, MFI, Chaikin). Exit on fundamental deterioration or high volatility; tighter anomaly thresholds.

## Stablecoins
Peg premium arbitrage and yield differential signals. Very low directional risk; size based on deviation magnitude. Bias suppressed near peg; enhanced depeg detection with multi-window, entropy, and volume proxies.

## High Volatility
Strict filters: extreme volume spike + moderate ATR + regime check + divergence caution + multi-window anomaly + volume oscillator caution. Tiny position sizes only; higher anomaly threshold.

## Perpetuals
Funding rate bias heavily weighted + momentum + trend + multi-window funding extremes + volume oscillators (Klinger, AO, Force, CMF, MFI, Vortex, Chaikin). Reduced size overall; liquidation risk proxies.

See `src/crypto_trading/strategies.py` for implementation details. All research/paper only.
