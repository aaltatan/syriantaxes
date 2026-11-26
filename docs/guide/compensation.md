# Compensation

The examples use the `rules` from the [guide index](index.md#the-rules-used-in-this-guide).

Compensations (allowances, bonuses and similar payments) pay a flat tax of
`rules.compensation_tax_rate`, rounded with `rules.rounding`. No social security applies.

## Tax on a compensation

```python
from decimal import Decimal

from syriantaxes import compensation_tax

assert compensation_tax(rules, Decimal(1_000_000)) == 50_000  # 5%
```

## Gross compensation from net

`gross_compensation(rules, net)` returns `net / (1 - rate)`, rounded with `rules.rounding`:

```python
from syriantaxes import gross_compensation

gross = gross_compensation(rules, Decimal(1_000_000))

assert gross == 1_052_700
assert gross - compensation_tax(rules, gross) == 1_000_000
```

!!! warning "Rounding can move the net"
    The gross is rounded, then the tax on it is rounded again, so with a coarse rounding the
    net after tax can land a little away from the target. Here 1,052,631.58 rounds up to
    1,052,700, whose tax of 52,700 leaves exactly 1,000,000; other amounts may not.
