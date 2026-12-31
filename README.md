# YieldDesk — Free DeFi Yield Calculator

[**Open the working app**](https://hazakzy.github.io/yielddesk/) · [Methodology and example](https://hazakzy.github.io/yielddesk/guide.html) · [Research inquiries](https://hazakzy.github.io/yielddesk/#request)

YieldDesk is a free, browser-based workbench for DeFi strategy research. Model deposit and borrowing positions, calculate net modeled annualized returns after fees, explore adverse scenarios, and export a shareable research brief.

## Portfolio risk lab
[Open the risk lab](https://hazakzy.github.io/yielddesk/portfolio.html). Map positions and overlapping protocol, asset, oracle, chain, issuer and exit-pool dependencies; model market/debt repricing, rate spikes and withdrawal scenarios; review simplified lending health factors, shared exit bottlenecks and costs, configurable risk budgets, conditional gross size ceilings, decision flags, common dependency pair analysis, optional Pearson correlations from aligned user-provided return history, and a copyable risk brief. Import saved strategy-model aggregates, then complete and verify risk inputs. All inputs are local; missing capacity or collateral information is flagged. This is not a live portfolio monitor, liquidation simulator, or investment recommendation.

## What you can do
- Add multiple deposit and debt legs with your own verified inputs.
- Account for holding period, one-time expenses, recurring costs, and financing rates.
- Stress-test yields, borrowing rates, and asset values.
- Review an eight-part due diligence checklist, record evidence, and save strategies locally.
- Copy or download a Markdown research brief.
- Compare current, saved and illustrative strategies side by side.
- Export and import editable JSON backups across browsers.

No account, paid API, wallet connection or execution is required. The example is illustrative, not current financial data. All calculations use simple annualized accrual projections and user inputs; they do not model liquidation or guarantee outcomes.

## Research collaboration
YieldDesk is maintained as a public research tool. For protocol or liquidity research, strategy review, or custom analytical projects, use the [research inquiry workflow](https://hazakzy.github.io/yielddesk/#request). The tool prepares a brief for direct contact. No payment is collected online and no order is confirmed until the scope and quotation are agreed separately.

Report product bugs or propose improvements in [Issues](https://github.com/hazakzy/yielddesk/issues). Do not share private portfolio details, credentials or sensitive wallet data in public issues.

## Deploy
The app and portfolio risk lab are static HTML and JavaScript with no build dependencies; GitHub Pages serves the main branch. The guide and resources are separate static pages. Browser storage is local to the device.
