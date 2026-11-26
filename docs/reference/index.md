# Reference

- [API](api.md): every public name of `syriantaxes`.
- [Exceptions](exceptions.md): what is raised, and when.
- [Upgrading from 0.x](upgrading.md): how the old functions map to 1.0.

Everything is importable from the package root:

```python
import syriantaxes

assert sorted(syriantaxes.__all__) == [
    "Bracket",
    "Package",
    "Rounding",
    "SalaryBelowMinimumError",
    "SalaryBreakdown",
    "SocialSecurity",
    "TaxRules",
    "compensation_tax",
    "gross_compensation",
    "gross_salary",
    "round_to",
    "salary_breakdown",
    "salary_tax",
    "social_security_deduction",
    "split_net_package",
    "to_cents",
]
```
