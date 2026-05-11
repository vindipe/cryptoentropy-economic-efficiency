# Data Dictionary

This document summarizes the main dataset families and naming conventions.

## Assets

| Symbol | Asset |
|---|---|
| `btc` | Bitcoin |
| `eth` | Ethereum |
| `xrp` | XRP / Ripple |
| `usdc` | USD Coin |
| `doge` | Dogecoin |
| `ada` | Cardano |

## Normalized metrics

The `datasets/normalized/` folder contains normalized time series derived from Coin Metrics data and intermediate metrics used by the EB-index workflow.

Important families include:

- market and price metrics, such as `PriceUSD` and `CapMrktCurUSD`;
- transfer/activity metrics, such as `TxTfrCnt`, `TxTfrValNtv`, and `AdrActSentCnt`;
- supply and balance metrics, such as `SplyCur`, `SplyAct1d`, and balance-threshold metrics;
- EB-index quality dimensions, named `DQ1` to `DQ7`;
- raw intermediate variants, such as `DQ2-raw`, `DQ3-raw`, and `DQ4-raw`.

Most normalized CSV files follow this structure:

```text
time, ada, btc, doge, eth, usdc, xrp
```

Some metrics may omit one or more assets where the metric is unavailable or not applicable.

## Entropy files

The `datasets/entropy/` folder contains files grouped by asset and attribute set.

### `{asset}_{set}.csv`

Input attributes for the entropy computation. Example:

```text
btc_set1.csv
```

### `{asset}_{set}-prob.csv`

Probability distribution over the selected attributes for the corresponding asset/set.

These files do not contain a `time` column. The matching `{asset}_{set}.csv` file provides the aligned timestamps.

### `{asset}_{set}-entr.csv`

Per-attribute entropy contribution terms.

### `{asset}_{set}-weight-entr.csv`

Per-attribute weighted entropy contribution terms.

### `entropy_{asset}_{set}.csv`

Final entropy time series for the asset/set.

Expected structure:

```text
time, entropy
```

### `norm_weighted_entropy_{asset}_{set}.csv`

Normalized weighted entropy time series for the asset/set.

Expected structure:

```text
time, weighted_entropy
```
