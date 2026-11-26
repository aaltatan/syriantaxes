# Gross salary from net

The examples use the `rules` from the [guide index](index.md#the-rules-used-in-this-guide).

Contracts are often agreed in net terms: "the employee takes home 1,000,000". 
`gross_salary(rules, net)` answers the reverse question: which gross salary leaves that net
after social security and tax?

```python
from decimal import Decimal

from syriantaxes import gross_salary, salary_breakdown

gross = gross_salary(rules, Decimal(1_000_000))

assert gross == 1_101_183
assert salary_breakdown(rules, gross).net == 1_000_000
```

## What "the" gross means

Because tax and social security are rounded, several gross salaries can share one net, and
some nets can't be hit exactly. `gross_salary` returns **the smallest whole gross whose net is
at least the target**:

```python
assert salary_breakdown(rules, gross - 1).net < 1_000_000
```

It solves the brackets exactly (each band is a straight line) and then steps up past the
rounding, so there is no search range to tune and no iteration limit.

!!! note
    In the reverse direction social security is always based on the gross salary itself;
    there is no `insured_salary` argument.

## Below the minimum salary

A target below `rules.min_salary` raises `SalaryBelowMinimumError`, a `ValueError`:

```python
from syriantaxes import SalaryBelowMinimumError

try:
    gross_salary(rules, Decimal(500_000))
except SalaryBelowMinimumError as exc:
    assert str(exc) == "Can't be calculated for salary less than 837000."
```
