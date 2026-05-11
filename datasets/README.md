# Datasets

This folder contains the normalized and entropy-derived datasets released with CryptoEntropy.

## `normalized/`

Normalized metric-level CSV files. Most files use the following structure:

```text
time, ada, btc, doge, eth, usdc, xrp
```

Some metrics do not include every asset, depending on data availability or metric applicability.

## `entropy/`

Entropy-ready and entropy-derived files for each asset and attribute set.

File naming convention:

```text
{asset}_{set}.csv                    # normalized input attributes for the selected asset/set
{asset}_{set}-prob.csv               # probability distribution over attributes
{asset}_{set}-entr.csv               # entropy contribution terms
{asset}_{set}-weight-entr.csv        # weighted entropy contribution terms
entropy_{asset}_{set}.csv            # entropy time series
norm_weighted_entropy_{asset}_{set}.csv # normalized weighted entropy time series
```

Available assets:

```text
ada, btc, doge, eth, usdc, xrp
```

Available sets:

```text
set1, set2, set3
```

USDC is available for `set1` and `set2`, but not for `set3`.

The raw Coin Metrics data used to prepare these derived datasets are not included.
