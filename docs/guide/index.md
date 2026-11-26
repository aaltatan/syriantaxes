# User guide

syriantaxes has one value type for the law and a few functions that use it. Each page
covers one of them with examples you can paste and run.

| Piece | What it is | Page |
| --- | --- | --- |
| `TaxRules`, `Bracket`, `SocialSecurity` | everything the law fixes for one period | [Tax rules](rules.md) |
| `salary_breakdown`, `salary_tax`, `social_security_deduction` | gross salary to net | [Salary tax](salary.md) |
| `gross_salary` | net salary to gross | [Gross salary from net](gross-salary.md) |
| `compensation_tax`, `gross_compensation` | flat tax on compensations, both ways | [Compensation](compensation.md) |
| `split_net_package`, `Package` | a net total split into salary and compensation | [Splitting a net package](package.md) |
| `round_to`, `to_cents`, `Rounding` | how amounts are rounded | [Rounding and Decimal](rounding.md) |

## The mental model

```mermaid
flowchart LR
    L["the law for a period"] --> R["TaxRules"]
    R --> F["salary_breakdown / salary_tax<br/>compensation_tax"]
    R --> B["gross_salary / gross_compensation<br/>split_net_package"]
    G["gross amount"] --> F --> N["tax and net"]
    T["wanted net"] --> B --> X["gross amounts"]
```

1. You describe the law once, as a frozen `TaxRules`. It is validated when created.
2. Every calculation takes the rules as its first argument and a `Decimal` amount.
3. Nothing is stored or cached: the same rules and amount always give the same answer.

## The rules used in this guide

Every page starts from these example rules:

```python
from decimal import ROUND_CEILING, Decimal

from syriantaxes import Bracket, SocialSecurity, TaxRules, round_to

rules = TaxRules(
    brackets=(
        Bracket(lower=Decimal(0), rate=Decimal(0)),
        Bracket(lower=Decimal(837_000), rate=Decimal("0.11")),
        Bracket(lower=Decimal(850_000), rate=Decimal("0.13")),
        Bracket(lower=Decimal(1_100_000), rate=Decimal("0.15")),
    ),
    min_salary=Decimal(837_000),
    compensation_tax_rate=Decimal("0.05"),
    social_security=SocialSecurity(
        rate=Decimal("0.07"),
        min_salary=Decimal(750_000),
        rounding=round_to(Decimal(1), ROUND_CEILING),
    ),
    rounding=round_to(Decimal(100), ROUND_CEILING),
)
```
