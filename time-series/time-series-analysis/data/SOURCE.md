# Data source

There is no data file for this project. The notebook downloads Apple (AAPL) daily stock prices
from Yahoo Finance at run time with `yfinance` (`yf.download('AAPL', ...)`), so it needs an internet
connection, and the results will differ from the saved outputs depending on the date you run it.
