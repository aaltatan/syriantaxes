# Recipes

Complete, runnable programs for common jobs. Each one is self-contained.

## A monthly payroll run

Work out every employee's social security, tax and net from their gross salary and insured
salary, and the totals the employer files.

```python
from dataclasses import dataclass
from decimal import ROUND_CEILING, Decimal

from syriantaxes import Bracket, SocialSecurity, TaxRules, round_to, salary_breakdown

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


@dataclass(frozen=True)
class Employee:
    name: str
    gross: Decimal
    insured: Decimal


staff = [
    Employee("Rania", Decimal(900_000), Decimal(900_000)),
    Employee("Omar", Decimal(1_000_000), Decimal(750_000)),
    Employee("Lina", Decimal(1_500_000), Decimal(1_500_000)),
]

slips = {
    employee.name: salary_breakdown(rules, employee.gross, insured_salary=employee.insured)
    for employee in staff
}

for name, slip in slips.items():
    print(f"{name:6} {slip.gross:>10} {slip.social_security:>8} {slip.tax:>8} {slip.net:>10}")

total_tax = sum(slip.tax for slip in slips.values())
total_social_security = sum(slip.social_security for slip in slips.values())

assert slips["Omar"].net == 933_300
assert total_tax == sum(slip.gross - slip.social_security - slip.net for slip in slips.values())
```

## A net offer

A candidate is offered a net 3,000,000 a month: half as salary, half as compensation.
HR needs the gross amounts for the contract and the cost of each tax.

```python
from syriantaxes import compensation_tax, split_net_package

offer = split_net_package(rules, Decimal(3_000_000), Decimal("0.5"))

assert (offer.salary, offer.compensation) == (1_731_828, 1_579_000)

salary_slip = salary_breakdown(rules, offer.salary)
compensation_tax_paid = compensation_tax(rules, offer.compensation)

net_paid = salary_slip.net + offer.compensation - compensation_tax_paid

assert net_paid == 3_000_000
assert offer.salary + offer.compensation - net_paid == (
    salary_slip.social_security + salary_slip.tax + compensation_tax_paid
)
```

## When the law changes

Keep one `TaxRules` per period and pick the one in force on the pay date. Nothing else in
the payroll code changes.

```python
from dataclasses import replace
from datetime import date

raised_minimum = replace(
    rules,
    min_salary=Decimal(900_000),
    brackets=(
        Bracket(lower=Decimal(0), rate=Decimal(0)),
        Bracket(lower=Decimal(900_000), rate=Decimal("0.10")),
        Bracket(lower=Decimal(1_200_000), rate=Decimal("0.15")),
    ),
)

periods = [
    (date(2025, 1, 1), rules),
    (date(2026, 7, 1), raised_minimum),
]


def rules_on(day: date) -> TaxRules:
    return [period_rules for start, period_rules in periods if start <= day][-1]


before = salary_breakdown(rules_on(date(2026, 6, 30)), Decimal(1_000_000))
after = salary_breakdown(rules_on(date(2026, 7, 1)), Decimal(1_000_000))

assert before.tax == 11_900
assert after.tax == 3_000  # 10% of the 30,000 above 900,000
```

## Checking a payslip from another system

Recompute an imported payslip and flag differences.

```python
imported = {"gross": "1000000", "social_security": "70000", "tax": "12000"}

expected = salary_breakdown(rules, Decimal(imported["gross"]))

differences = {
    field: (Decimal(imported[field]), getattr(expected, field))
    for field in ("social_security", "tax")
    if Decimal(imported[field]) != getattr(expected, field)
}

assert differences == {"tax": (Decimal(12_000), Decimal(11_900))}
```
