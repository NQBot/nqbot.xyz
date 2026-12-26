# PhillyFranksTools Indicators for NinjaTrader 8

A collection of utility indicators for NinjaTrader 8 focused on time/session awareness and market analysis.

## Indicators Included

### Manual follow indicators

Six indicator-only downloads. Each marks a setup on a 1-minute NQ chart and prices an entry,
a stop and a target; none of them places an order. The strategy versions that used to ship with
them were withdrawn because automated trading is no longer allowed on evaluation accounts.

#### Trend Pullback Signal  (TrendPullbackSignal.zip)
Trend plus a pullback to the EMA or the window VWAP. Presets: European, Asian, US, Custom hours.
Optional cooldown after each trade (on by default: 15 min after a win, 45 after a loss).

#### VWAP Reclaim Follow  (VwapReclaimFollow.zip)
A break of the session VWAP and a reclaim of it, marked in the reclaim direction. Presets: Asian
(no ATR filter), US (ATR 15-30), Custom hours. The VWAP is window-anchored, so use the ETH template.

#### Donchian Breakout Follow  (DonchianBreakoutFollow.zip)
A close beyond the previous 30 bars' channel, taken only with the 5-minute trend. A stop-out
disarms that direction until price trades back through the channel midpoint.

#### Ichimoku Follow  (IchimokuFollow.zip)
A Tenkan/Kijun cross on a 7/22/44 cloud, taken only when price is already outside the cloud. Presets:
Asian, European, US (same rules, different hours) and Custom. The cloud is plotted and shaded.

#### EMA Pullback Follow  (EmaPullbackFollow.zip)
A 9/20 EMA cross on the right side of the 200 EMA, with a limit at the 9 EMA that can rest for up to 20
bars. Presets: Geo US and Geo EU (40 point stop and target), Standard US (ATR stop, 1R) and Standard EU
(ATR stop, target 3 times the stop), plus Custom. Use the ETH template.

#### Momentum PM Follow  (MomentumPmFollow.zip)
An afternoon momentum burst (three bars of one colour moving 12 points or more), a short pullback and the move
resuming, between 12:05 and 15:30 ET, entered at market with a 40 point stop and an 80 point target. One call a
day at most. Use the ETH template.

**Notes:**
- Every indicator is a rule set to study, not a prediction. No edge is claimed.
- Simulated outcomes drawn on the chart are a model, not a record of any trade.

---

### Session & Time Tools

#### WorldClock
Advanced world trading sessions indicator displaying live market status for 20+ global exchanges.

**Features:**
- Real-time market open/closed status with countdown timers
- Holiday calendar engine (2026-2030) for NYSE, CME, LSE, JPX, and more
- CME Globex special handling (maintenance windows, evening reopens)
- Early close detection and alerts
- Customizable display (colors, fonts, position)
- Built-in test harness for calendar validation

#### FloatingLocalClock
Draggable floating clock overlay showing multiple time zones.

**Features:**
- Display local time and up to 3 additional time zones
- Draggable positioning on chart
- Customizable colors and font

#### LocalClock
Fixed-position clock displaying current time with multiple time zones.

#### FloatingBarTimer
Shows countdown timer for current bar completion.

**Features:**
- Supports Tick, Minute, and Second chart types
- Floats near the current bar
- Customizable font and position

#### AsianEuropeanSessionHighLow
Draws session high/low boxes for Asian and European trading sessions.

**Features:**
- Configurable session times
- Visual session range boxes
- Customizable colors

---

### Analysis Tools

#### BollingerBandWidth
Displays Bollinger Band width with squeeze detection.

**Features:**
- Band width calculation (upper - lower band)
- Squeeze detection (low volatility)
- Expansion/contraction coloring
- Keltner Channel squeeze method

#### PFHistoricalDownloader
Downloads historical bar data to CSV files.

**Features:**
- Export minute or tick data
- Configurable date ranges
- Automatic chunking for large requests
- Progress feedback

---

## Installation

Before importing a ZIP, verify its SHA-256 digest against the repository's
[`SHA256SUMS`](../SHA256SUMS) manifest.

1. Copy all `.cs` files to:
   ```
   Documents\NinjaTrader 8\bin\Custom\Indicators\
   ```

2. Restart NinjaTrader 8, or compile manually:
   - **Tools → New NinjaScript → Compile**

3. Add indicators to charts via:
   - Right-click chart → **Indicators** → Look under **PhillyFranksTools** folder

---

## Indicator Details

### WorldClock

| Setting | Description |
|---------|-------------|
| Show [City] | Toggle display for each trading center |
| Show Trading Hours | Display CME futures session times |
| Show Holiday Checker | Show upcoming holidays/early closes |
| Font Size | Text size (8-48) |
| Colors | Customize Live, Closed, Alert, Opening Soon colors |
| Position | Horizontal/Vertical offset from corner |

**Supported Markets:**
- Americas: NYSE, CME Globex, Toronto, Sao Paulo
- Europe: London, Frankfurt, Paris, Zurich, Moscow
- Middle East: Dubai, Riyadh
- Asia: Tokyo, Hong Kong, Shanghai, Singapore, Mumbai
- Pacific: Sydney, Wellington

### BollingerBandWidth

| Setting | Description |
|---------|-------------|
| Period | Bollinger Band period (default: 20) |
| StdDev | Standard deviation multiplier (default: 2) |
| Squeeze Threshold | Width level indicating squeeze |
| Show Squeeze Dots | Visual squeeze indicator |

### FloatingBarTimer

| Setting | Description |
|---------|-------------|
| Text Font | Font family, size, style |
| Text Color | Timer text color |
| MarginToRight | Distance from bar to timer |
| HeightMargin | Vertical offset from bar center |

### PFHistoricalDownloader

| Setting | Description |
|---------|-------------|
| Days Back | 1 to 365 calendar days before the export starts. Default 365. |
| Chunk Days | 1 to 90 days per request. Default 30. Smaller chunks can help with provider limits. |
| Include Minutes | Export 1, 5 or 15 minute bars to an OHLCV file. |
| Include Ticks | Export individual ticks to a separate price and volume file. |
| Output Folder | Destination for the CSV files. Both filenames use the same date range. |
| Append to Files | Off by default. Appending an overlapping export can duplicate rows. |

---

## Screenshots

*Add screenshots of each indicator here*

---

## Requirements

- NinjaTrader 8
- Windows (indicators use WPF rendering)
- Market data subscription (for live features)

---

## Notes

### WorldClock Calendar Updates
The WorldClock indicator includes embedded holiday data for 2026-2030. To update for future years:

1. Open `WorldClock.cs`
2. Find the `InitializeHolidayData()` method
3. Add new year's holidays following the existing pattern
4. Update `DATA_END_DATE` constant
5. Recompile

### Testing WorldClock
To run the built-in test harness:
1. Set `EnableDebugOutput = true` in the code
2. Set `RunTestsOnStartup = true` in the code
3. Add indicator to chart
4. Check Output window (Ctrl+O) for results

---

## License

MIT License - See LICENSE file

---

## Author

PhillyFrank

---

## Contributing

Issues and pull requests welcome!
