# Rounding and Decimal

## Rounding rules are functions

A rounding rule is any function from `Decimal` to `Decimal`; its type alias is `Rounding`.
`TaxRules.rounding` rounds salary tax and compensation amounts, and
`SocialSecurity.rounding` rounds the contribution.

`round_to(step, method=ROUND_HALF_EVEN)` makes one that rounds to a multiple of `step`, with
any of the `decimal` module's rounding modes:

```python
from decimal import ROUND_CEILING, ROUND_FLOOR, Decimal

from syriantaxes import round_to

up_to_100 = round_to(Decimal(100), ROUND_CEILING)
down_to_1000 = round_to(Decimal(1000), ROUND_FLOOR)
nearest_500 = round_to(Decimal(500))  # half-even: ties go to the even multiple

assert up_to_100(Decimal(12_301)) == 12_400
assert down_to_1000(Decimal(12_999)) == 12_000
assert nearest_500(Decimal(1_250)) == 1_000
assert nearest_500(Decimal(1_750)) == 2_000
```

`step` must be greater than 0:

```python
try:
    round_to(Decimal(0))
except ValueError as exc:
    assert str(exc) == "step must be > 0, got 0"
```

### The default: `to_cents`

Without a rounding rule, amounts are rounded half-even to the cent:

```python
from syriantaxes import to_cents

assert to_cents(Decimal("1.005")) == Decimal("1.00")
assert to_cents(Decimal("1.015")) == Decimal("1.02")
```

### Your own rule

Any callable works, for example "no rounding at all":

```python
from syriantaxes import Bracket, TaxRules, compensation_tax

exact = TaxRules(
    brackets=(Bracket(lower=Decimal(0), rate=Decimal(0)),),
    min_salary=Decimal(0),
    compensation_tax_rate=Decimal("0.05"),
    rounding=lambda amount: amount,
)

assert compensation_tax(exact, Decimal("333.33")) == Decimal("16.6665")
```

## Decimal only

syriantaxes doesn't convert inputs: turn ints, floats or strings into `Decimal` yourself.
Build decimals from strings or ints, never from floats:

```python
assert Decimal("0.11") == Decimal(11) / 100
assert Decimal(0.11) != Decimal("0.11")  # the float 0.11 isn't exactly 0.11
```

Results are `Decimal` too, and compare equal to ints, so `assert tax == 11_900` works.
