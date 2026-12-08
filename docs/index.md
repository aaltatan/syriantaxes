---
title: Syrian salary income tax calculator in Python
description: "Calculate Syrian salary income tax, compensation tax and social security in Python, including the reverse problem: gross salary from a target net."
---

# syriantaxes

**Taxes and compensations for Syrian salaries, as plain functions of one set of rules.**

Everything the law fixes for a period (the brackets, rates, minimum salary and rounding)
goes into one immutable `TaxRules` value. Every calculation is a plain function of those
rules and an amount. When the law changes, you make new rules; your code stays the same.

- Progressive salary tax, with social security deducted first
- Flat tax on compensations
- The reverse problems: the gross salary or compensation that gives a wanted net
- Splitting a net package into salary and compensation
- `Decimal` in, `Decimal` out; no dependencies; fully typed (mypy strict)

## A first taste

```python
from decimal import ROUND_CEILING, Decimal

from syriantaxes import (
    Bracket,
    SocialSecurity,
    TaxRules,
    compensation_tax,
    gross_salary,
    round_to,
    salary_breakdown,
    split_net_package,
)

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
    rounding=round_to(Decimal(100), ROUND_CEILING),  # taxes are rounded up to 100
)

# Forward: what does a gross salary of 1,000,000 leave?
slip = salary_breakdown(rules, Decimal(1_000_000))

assert (slip.social_security, slip.tax, slip.net) == (70_000, 11_900, 918_100)

# Reverse: which gross salary leaves a net of 1,000,000?
assert gross_salary(rules, Decimal(1_000_000)) == 1_101_183

# Flat tax on a compensation
assert compensation_tax(rules, Decimal(1_000_000)) == 50_000

# Pay a net 4,000,000: 75% as compensation, the rest as salary
package = split_net_package(rules, Decimal(4_000_000), Decimal("0.75"))

assert (package.salary, package.compensation) == (1_101_183, 3_157_900)
```

!!! note "Example rates"
    The brackets and rates on these pages are an example. Build your `TaxRules` from the
    law that applies to the period you are calculating.

## Where to next

<div class="grid cards" markdown>

- [**Installation**](install.md): one command.
- [**User guide**](guide/index.md): every feature, one page each.
- [**Recipes**](recipes.md): payroll runs, offers and rule changes.
- [**API reference**](reference/api.md): every public name.

</div>
