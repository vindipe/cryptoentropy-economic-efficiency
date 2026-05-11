# Dashboard Notes

This repository can support an interactive dashboard on a personal website.

Recommended dashboard interactions:

1. Select one or more assets.
2. Select an attribute set: `set1`, `set2`, or `set3`.
3. Compare entropy and normalized weighted entropy over time.
4. Inspect the probability-distribution components for a selected asset/set.
5. Add explanatory text that helps non-specialist users understand what entropy balance means in this context.

Recommended implementation approach:

- Keep the full CSV datasets in this GitHub repository.
- Generate smaller JSON files for the website, using monthly or quarterly aggregation.
- Store those website-ready files under the website repository, for example:

```text
public/data/cryptoentropy/
├── entropy-monthly.json
├── weighted-entropy-monthly.json
├── probability-components-monthly.json
└── latest-summary.json
```

Do not load the full repository ZIP directly in the browser. Precompute compact data files for the website.
