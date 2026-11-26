# Installation

syriantaxes needs **Python 3.10 or newer** and has no dependencies.

=== "uv"

    ```bash
    uv add syriantaxes
    ```

=== "pip"

    ```bash
    pip install syriantaxes
    ```

## Check it works

```python
from decimal import Decimal

from syriantaxes import Bracket, TaxRules, compensation_tax

rules = TaxRules(
    brackets=(Bracket(lower=Decimal(0), rate=Decimal(0)),),
    min_salary=Decimal(0),
    compensation_tax_rate=Decimal("0.05"),
)

assert compensation_tax(rules, Decimal(1000)) == Decimal("50.00")
```
