# Exceptions

```text
ValueError
└── SalaryBelowMinimumError
```

syriantaxes raises only `ValueError` and its subclass `SalaryBelowMinimumError`, so
`except ValueError` catches everything:

```python
from syriantaxes import SalaryBelowMinimumError

assert issubclass(SalaryBelowMinimumError, ValueError)
```

## When each one is raised

| Exception | Raised by | Message |
| --- | --- | --- |
| `SalaryBelowMinimumError` | `gross_salary`, `split_net_package` when the net is below `rules.min_salary` | `Can't be calculated for salary less than 837000.` |
| `ValueError` | `Bracket`, `SocialSecurity`, `TaxRules` with a rate outside `[0, 1)` | `rate must be at least 0 and below 1, got 1` |
| `ValueError` | `Bracket`, `SocialSecurity`, `TaxRules` with a negative amount | `min_salary must be >= 0, got -1` |
| `ValueError` | `TaxRules` with no bracket at 0 | `brackets must start with a bracket whose lower is 0` |
| `ValueError` | `TaxRules` with unsorted or repeated brackets | `brackets must be in strictly increasing order of lower` |
| `ValueError` | `salary_breakdown`, `salary_tax`, `social_security_deduction` with a low insured salary | `insured salary must be at least 750000, got 100` |
| `ValueError` | `split_net_package` with a share outside `[0, 1]` | `compensation_share must be between 0 and 1, got 2` |
| `ValueError` | `round_to` with `step <= 0` | `step must be > 0, got 0` |

`SalaryBelowMinimumError(min_salary)` takes the minimum salary as its only argument.
