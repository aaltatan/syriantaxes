# Salary tax

The examples use the `rules` from the [guide index](index.md#the-rules-used-in-this-guide).

## The full breakdown

`salary_breakdown(rules, gross, *, insured_salary=None)` works out every step from a gross
salary to the net:

1. **social security** on the insured salary (the gross, unless you say otherwise);
2. **taxable** salary: gross minus social security;
3. **tax**: the brackets applied to the taxable salary, then `rules.rounding`;
4. **net**: gross minus social security minus tax.

```python
from decimal import Decimal

from syriantaxes import salary_breakdown

slip = salary_breakdown(rules, Decimal(1_000_000))

assert slip.gross == 1_000_000
assert slip.social_security == 70_000  # 7% of 1,000,000
assert slip.taxable == 930_000
assert slip.tax == 11_900  # 11,830 rounded up to 100
assert slip.net == 918_100
```

`SalaryBreakdown` is a frozen dataclass with `gross`, `social_security`, `taxable` and `tax`
fields; `net` is a property computed from them.

## A different insured salary

Social security is often based on a registered (insured) salary rather than the full gross.
Pass it as `insured_salary`:

```python
slip = salary_breakdown(rules, Decimal(1_000_000), insured_salary=Decimal(750_000))

assert (slip.social_security, slip.taxable, slip.tax, slip.net) == (
    52_500,
    947_500,
    14_200,
    933_300,
)
```

The insured salary can't be below `rules.social_security.min_salary`:

```python
try:
    salary_breakdown(rules, Decimal(1_000_000), insured_salary=Decimal(100))
except ValueError as exc:
    assert str(exc) == "insured salary must be at least 750000, got 100"
```

## Just the tax, or just social security

`salary_tax` returns only the tax; `social_security_deduction` only the contribution.

```python
from syriantaxes import salary_tax, social_security_deduction

assert salary_tax(rules, Decimal(1_000_000)) == 11_900
assert salary_tax(rules, Decimal(1_000_000), insured_salary=Decimal(750_000)) == 14_200
assert social_security_deduction(rules, Decimal(1_000_000)) == 70_000
```

When the rules have no social security, `social_security_deduction` returns `0` and the
taxable salary is the whole gross:

```python
from dataclasses import replace

no_social_security = replace(rules, social_security=None)

slip = salary_breakdown(no_social_security, Decimal(1_000_000))

assert slip.social_security == 0
assert slip.taxable == 1_000_000
```

## Below the first taxed bracket

A salary whose taxable part stays in a 0% bracket pays no tax:

```python
slip = salary_breakdown(rules, Decimal(850_000))

assert slip.taxable == 790_500
assert slip.tax == 0
```
