# Data source and reproducibility

The final notebook uses the unchanged instructor-supplied **sp500.csv** from
the ECON 3015A stock-market project. The private course program package includes
that input file beside the notebook.

The supplied project README attributes the underlying S&P 500 price and volume
data to [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/), retrieved
through [yfinance](https://ranaroussi.github.io/yfinance/). This analysis does not
download or independently verify those vendor records.

| Item | Fixed input used here |
| --- | --- |
| Rows | 9,282 |
| First date | January 2, 1990 |
| Last date | November 9, 2026 |
| Last scored forecast date | November 6, 2026 |
| Labeled rows | 9,281 |
| Test observations | 3,281 |
| File size | 1,064,197 bytes |
| SHA-256 | 6cc4330becbde12e55d594b8580df1f006fcfbfacce0f2537d247e39c6752074 |

The first CSV column is Date, followed by Open, High, Low, Close, Volume,
Dividends, and Stock Splits. The notebook uses the five price/volume predictors
only. It sorts dates, checks their uniqueness, and constructs the next-row
outcome. The last raw close is retained to label the preceding trading day.

For exact reproduction, use the instructor's fixed CSV and the package versions
in requirements.txt. A current download from Yahoo Finance may contain different
dates or revisions and will not reproduce the reported counts. The notebook
checks the checksum and stops if a different file is used.

The public website identifies the original source and this exact dataset rather
than hosting the raw course input. Course participants can obtain the fixed file
from the supplied project materials or the private course program package. Other
readers can inspect the executed notebook, exported results and original data
source. Obtain any necessary permission before redistributing a course dataset.

No live download, API key, network connection, or yfinance package is required
to run the completed program with its supplied CSV.
