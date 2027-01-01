<img src="docs/logo.png" alt="Position Planner Pro logo" width="96">

# Position Planner Pro for MetaTrader 5

A TradingView-style Long/Short position tool for MetaTrader 5.
Drag Entry / Stop / Target on the chart, get the lot size for your risk, see how the trade
would have played out on real bars, link boxes to your real trades, keep statistics and export
everything to JSON.

![Position Planner Pro – a short and a long box with Target hit on EURUSD H1](docs/position-planner-pro.png)

The indicator only draws and calculates: **no DLL, no internet access, it never places or
modifies any order.** Placing an order from a box is a separate, optional script that always
asks for confirmation.

📖 **[User guide (wiki)](https://github.com/otazniksk/PositionPlannerPro/wiki)** – every feature, setting and message explained, with pictures.

Also available in the **[MQL5 Code Base](https://www.mql5.com/en/code/81899)**.

New to the tool? Read [how to size, check and test a trade with it](https://medium.com/@programatorsk/free-long-short-position-tool-for-metatrader-5-lot-size-risk-reward-and-testing-0e02f951cdd2) on Medium.

## Features
- **Long / Short boxes** with draggable Entry, Stop and Target, lot size for your risk and risk/reward
- **Trade simulation** on real bars: Target hit, Stop hit or the open result
- **[Statistics](https://github.com/otazniksk/PositionPlannerPro/wiki/Statistics)**: win rate, total in R and money, drawdown – also for testing a strategy on past bars
- **[Boxes from your real trades](https://github.com/otazniksk/PositionPlannerPro/wiki/Box-from-a-Real-Trade)** with the result from the account history
- **[JSON export, backup and restore](https://github.com/otazniksk/PositionPlannerPro/wiki/Export-Backup-Restore)** of the boxes
- **[Entry alerts](https://github.com/otazniksk/PositionPlannerPro/wiki/Entry-Alerts)** on the screen and on your phone
- **[Orders from a box](https://github.com/otazniksk/PositionPlannerPro/wiki/Placing-an-Order)** with an optional script that always asks first

## Installation

### 1. Download
On the [GitHub page](https://github.com/otazniksk/PositionPlannerPro) click **Code → Download ZIP** and
unpack it anywhere.

### 2. Copy the files
In MetaTrader 5 open **File → Open Data Folder** and copy:

| From the ZIP | To the data folder | Needed? |
|---|---|---|
| `MQL5/Indicators/PositionPlannerPro.ex5` | `MQL5\Indicators` | yes |
| `MQL5/Scripts/PositionPlannerProOrder.ex5` | `MQL5\Scripts` | only to place orders from a box |
| `templates/black_green_red.tpl` | `MQL5\Profiles\Templates` | only for the chart look |

Then right-click the **Navigator** (Ctrl+N) → **Refresh**, or restart the terminal.

The `.mq5` files next to them are the source code – you do not need them to use the tool.

### 3. Chart template (optional)
Right-click the chart → **Templates** → *black_green_red*. It sets only the look of the chart (dark
background, green / red candles). Applying a template replaces the indicators on the chart, so do it
**before** you add Position Planner Pro.

| Default MT5 template | *black_green_red* |
|---|---|
| <img src="docs/template-default.png" alt="Chart with the default MT5 template"> | <img src="docs/template-black-green-red.png" alt="Chart with the black_green_red template"> |

### 4. Add the indicator
Drag **PositionPlannerPro** from **Navigator → Indicators** onto a chart, set your risk on the *Inputs* tab
and click **OK**. The panel with the **Long** and **Short** buttons appears on the chart. The indicator
needs neither *Algo Trading* nor DLL imports.

| 1. Navigator → Indicators | 2. *Inputs* tab |
|---|---|
| <img src="docs/install-navigator.png" alt="PositionPlannerPro in the Navigator under Indicators" width="260"> | <img src="docs/install-inputs-full.png" alt="Inputs of PositionPlannerPro" width="460"> |

**Set the risk first** – *Risk value* means something else in each *Risk mode*:

| Risk mode | *Risk value* 1.0 means |
|---|---|
| % of balance (default) | 1 % of the balance per trade |
| % of equity | 1 % of the equity per trade |
| Fixed money | 1.00 in the account currency per trade |
| Fixed lots | always 1.0 lot, whatever the Stop distance |

### 5. Set up the order script (optional)
1. Turn on **Algo Trading** in the toolbar.
2. Right-click **Navigator → Scripts → PositionPlannerProOrder** → **Set hotkey** and choose
   for example **Ctrl+O**.
3. Click a box on the chart and press **Ctrl+O**. Try it on a **demo account** first.

| 1. Navigator → Scripts | 2. Right-click → *Set Hotkey* | 3. Ctrl + letter **O** |
|---|---|---|
| <img src="docs/install-script.png" alt="PositionPlannerProOrder in the Navigator under Scripts" width="200"> | <img src="docs/install-hotkey-menu.png" alt="Set Hotkey in the right-click menu of the script" width="330"> | <img src="docs/install-hotkey.png" alt="Ctrl+O set for PositionPlannerProOrder" width="330"> |

### Updating
Copy the new indicator and script over the old ones, then remove the indicator from the chart, add it again
and click **Restore** twice. Details: [Updating](https://github.com/otazniksk/PositionPlannerPro/wiki/Installation#updating).

## How to use it
1. Click **Long** or **Short** in the panel, then click on the chart.
2. Drag the left corners to set **Target** and **Stop**, the left circle to set **Entry**, the right handle to
   change the width, or the inside of the box to move it.
3. Read the lot size, risk/reward and result on the labels.
4. **Right-click** a box to lock, export or delete it. **Ctrl+click** selects several boxes, **Undo** takes
   back the last change.

More: [Drawing and editing](https://github.com/otazniksk/PositionPlannerPro/wiki/Drawing-and-Editing) · [Reading a box](https://github.com/otazniksk/PositionPlannerPro/wiki/Reading-a-Box) ·
[Mouse and keyboard](https://github.com/otazniksk/PositionPlannerPro/wiki/Mouse-and-Keyboard) · [Settings](https://github.com/otazniksk/PositionPlannerPro/wiki/Settings)

## Placing an order (optional script)
Click a box and press the hotkey. Choose a **pending** order at the box entry or a **market** order, check the
confirmation dialog and click **Send**. Nothing is sent without your click. The script sends **real orders**
to the account you are logged in to, so try it on a demo account first.

| Long box | Short box |
|---|---|
| <img src="docs/order-long.png" alt="Confirmation dialog of a BUY STOP order from a long box"> | <img src="docs/order-short.png" alt="Confirmation dialog of a SELL STOP order from a short box"> |

More: [Placing an order](https://github.com/otazniksk/PositionPlannerPro/wiki/Placing-an-Order)

## Good to know
- Money in a box is calculated from the symbol's tick value and can differ slightly from the real one on some
  pairs. The order dialog shows the exact money.
- The simulation does not include spread, commission, swap and price gaps.
- Exported files contain your account number, broker server and balance. Remove them before you share a file.

More: [Known limitations](https://github.com/otazniksk/PositionPlannerPro/wiki/Known-Limitations) · [Troubleshooting](https://github.com/otazniksk/PositionPlannerPro/wiki/Troubleshooting)

## Support
Position Planner Pro is free. If it helps you, you can buy me a coffee ☕

[![Buy me a coffee via PayPal](https://img.shields.io/badge/Buy%20me%20a%20coffee-PayPal-0070BA?logo=paypal&logoColor=white)](https://paypal.me/otaznik)

## License

MIT – free to use, modify and share; keep the copyright notice
(© 2026 otaznik.sk - Michal Škop). See [LICENSE](LICENSE).
