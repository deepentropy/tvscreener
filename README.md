# tvscreener has been discontinued

On 30/11/2026, DeepEntropy received a cease-and-desist notice from TradingView, Inc. about this
repository and the `tvscreener` PyPI package. The notice states that the library breaches
TradingView's Terms of Use (automated access to its screener and data-feed endpoints, and a
published dataset of screener fields) and that the project's name, description and logo used
the TRADINGVIEW trade mark. It asks for the software to be removed from public access.

What has been done:

- The source code, releases and the Code Generator site are no longer public.
- All earlier versions were removed from PyPI. Version 1.0.0 only contains this notice.
- Development has stopped.

Forks published by other users are not under DeepEntropy's control.

Thank you to everyone who used tvscreener, reported issues and contributed.

## Looking for a screener?

[OpenTrader](https://github.com/deepentropy/opentrader) is a free, open-source charting app for
Windows, macOS and Linux, with a built-in US stock screener on its own market data (no
TradingView data). Coding agents (Claude Code, Codex, Cursor, …) can use it through MCP: screen
the market, save screens, manage watchlists, as tvscreener's MCP server did.

Download: [opentrader.markets](https://opentrader.markets)

Used tvscreener from Python or an agent? Describe your workflow in an
[OpenTrader issue](https://github.com/deepentropy/opentrader/issues): a similar approach can be
built there.
