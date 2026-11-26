# Splitting a net package

The examples use the `rules` from the [guide index](index.md#the-rules-used-in-this-guide).

Employers often agree a net total and pay part of it as salary and part as compensation,
which is taxed at a lower flat rate. `split_net_package(rules, net_total, compensation_share)`
turns that agreement into the two gross amounts to pay.

```python
from decimal import Decimal

from syriantaxes import split_net_package

package = split_net_package(rules, Decimal(4_000_000), Decimal("0.75"))

assert package.salary == 1_101_183
assert package.compensation == 3_157_900
```

How it works:

1. The net salary is `net_total * (1 - compensation_share)`, rounded down to a whole number
   (here 1,000,000).
2. The gross salary is `gross_salary(rules, net_salary)`.
3. The rest of the net total (here 3,000,000) is the net compensation, grossed up with
   `gross_compensation`.

The result is a frozen `Package` dataclass with `salary` and `compensation`.

## The minimum salary wins

If the salary part would fall below `rules.min_salary`, the salary is set to the minimum and
the compensation makes up the difference:

```python
from syriantaxes import salary_breakdown

package = split_net_package(rules, Decimal(1_000_000), Decimal("0.5"))

assert package.salary == 837_000  # 500,000 would be below the minimum
assert package.compensation == 233_300

net_salary = salary_breakdown(rules, package.salary).net
assert net_salary == 778_410
```

## All salary

A share of `0` pays everything as salary:

```python
package = split_net_package(rules, Decimal(2_000_000), Decimal(0))

assert package.salary == 2_364_302
assert package.compensation == 0
```

## Errors

- `compensation_share` outside `0..1` raises `ValueError`.
- A `net_total` below `rules.min_salary` raises `SalaryBelowMinimumError`.

```python
from syriantaxes import SalaryBelowMinimumError

try:
    split_net_package(rules, Decimal(2_000_000), Decimal(2))
except ValueError as exc:
    assert str(exc) == "compensation_share must be between 0 and 1, got 2"

try:
    split_net_package(rules, Decimal(500_000), Decimal("0.5"))
except SalaryBelowMinimumError:
    pass
```
