# Tax rules

`TaxRules` holds everything the law fixes for one period. It is a frozen dataclass: build it
once, share it everywhere, and build a new one when the law changes.

```py
TaxRules(
    brackets: tuple[Bracket, ...],
    min_salary: Decimal,
    compensation_tax_rate: Decimal,
    social_security: SocialSecurity | None = None,
    rounding: Rounding = to_cents,
)
```

| Field | Meaning |
| --- | --- |
| `brackets` | the progressive salary tax bands, in order |
| `min_salary` | the legal minimum salary; reverse calculations refuse a net below it |
| `compensation_tax_rate` | the flat rate on compensations |
| `social_security` | the employee's social security contribution, or `None` for none |
| `rounding` | how salary tax and compensation amounts are rounded |

## Brackets

`Bracket(lower, rate)` is a band from `lower` up to the next bracket's `lower`. The last
bracket has no top. `rate` applies only to the part of the taxable salary inside the band.

```python
from decimal import Decimal

from syriantaxes import Bracket

brackets = (
    Bracket(lower=Decimal(0), rate=Decimal(0)),  # 0 .. 837,000: tax free
    Bracket(lower=Decimal(837_000), rate=Decimal("0.11")),  # 837,000 .. 850,000: 11%
    Bracket(lower=Decimal(850_000), rate=Decimal("0.13")),  # 850,000 .. 1,100,000: 13%
    Bracket(lower=Decimal(1_100_000), rate=Decimal("0.15")),  # above 1,100,000: 15%
)
```

A taxable salary of 930,000 pays 11% of 13,000 plus 13% of 80,000, which is 11,830 before
rounding.

## Social security

`SocialSecurity(rate, min_salary, rounding=to_cents)` is the employee's contribution. It is
taken from the gross salary **before** tax, so the taxable salary is the gross minus social
security.

- `rate`: the share of the insured salary.
- `min_salary`: the lowest insured salary allowed; a lower one raises `ValueError`.
- `rounding`: how the contribution is rounded (to the cent by default).

```python
from decimal import ROUND_CEILING

from syriantaxes import SocialSecurity, round_to

social_security = SocialSecurity(
    rate=Decimal("0.07"),
    min_salary=Decimal(750_000),
    rounding=round_to(Decimal(1), ROUND_CEILING),
)
```

Leave `social_security` out of `TaxRules` (or pass `None`) when no contribution applies.

## Putting it together

```python
from syriantaxes import TaxRules

rules = TaxRules(
    brackets=brackets,
    min_salary=Decimal(837_000),
    compensation_tax_rate=Decimal("0.05"),
    social_security=social_security,
    rounding=round_to(Decimal(100), ROUND_CEILING),
)
```

The rules are frozen, so changing a field means making a copy:

```python
from dataclasses import FrozenInstanceError, replace

try:
    rules.min_salary = Decimal(0)  # type: ignore[misc]
except FrozenInstanceError:
    pass

next_year = replace(rules, min_salary=Decimal(900_000))

assert next_year.min_salary == 900_000
assert rules.min_salary == 837_000
```

## Validation

The rules are checked when they are created, so a bad table never reaches a calculation:

- the brackets must start at 0 and their `lower` values must strictly go up;
- every rate (bracket, social security, compensation) must be at least 0 and below 1;
- `lower` and both `min_salary` values can't be negative.

Each check raises `ValueError`:

```python
def error(make):
    try:
        make()
    except ValueError as exc:
        return str(exc)

    return None


assert error(lambda: Bracket(lower=Decimal(0), rate=Decimal(1))) == (
    "rate must be at least 0 and below 1, got 1"
)

assert error(
    lambda: TaxRules(
        brackets=(Bracket(lower=Decimal(5), rate=Decimal(0)),),
        min_salary=Decimal(0),
        compensation_tax_rate=Decimal(0),
    )
) == "brackets must start with a bracket whose lower is 0"

assert error(
    lambda: TaxRules(
        brackets=(
            Bracket(lower=Decimal(0), rate=Decimal(0)),
            Bracket(lower=Decimal(0), rate=Decimal("0.1")),
        ),
        min_salary=Decimal(0),
        compensation_tax_rate=Decimal(0),
    )
) == "brackets must be in strictly increasing order of lower"

assert error(lambda: SocialSecurity(rate=Decimal("0.07"), min_salary=Decimal(-1))) == (
    "min_salary must be >= 0, got -1"
)
```

!!! info "Why a rate of 1 is refused"
    A rate of 100% or more leaves nothing after tax, so no gross amount could ever reach a
    wanted net.
