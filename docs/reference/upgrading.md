# Upgrading from 0.x

1.0 is a new API. The brackets, rates, minimum salary, social security and rounding that 0.x
took as separate arguments now live in one [`TaxRules`](api.md#taxrules) value.

| 0.x | 1.0 |
| --- | --- |
| `calculate_brackets_tax(amount, brackets, min_allowed_salary, rounder, ss_obj, ss_salary=...)` | `salary_tax(rules, gross, insured_salary=...)` |
| `calculate_fixed_tax(amount, rate, rounder)` | `compensation_tax(rules, amount)` |
| `calculate_gross_compensation(target, rate, rounder)` | `gross_compensation(rules, net)` |
| `calculate_gross_salary(target, brackets, min_allowed_salary, rounder)` | `gross_salary(rules, net)` |
| `calculate_gross_components(target, rate, brackets, min_allowed_salary, tax_rate, rounder=...)` | `split_net_package(rules, net_total, compensation_share)` |
| `Bracket(min, max, rate)` | `Bracket(lower, rate)` |
| `Rounder(RoundingMethod.CEILING, 100)` | `round_to(Decimal(100), ROUND_CEILING)` |

## Behavior changes

- `gross_salary` never returns a gross whose net is below the target. Where tax is rounded to
  the cent, 0.x could return a gross 1 lower, whose net fell up to 0.15 short of the target.
- When more than one gross gives the exact target net, `gross_salary` returns the smallest.
- Custom social security objects are replaced by `SocialSecurity` rules. Custom rounders are
  plain functions (see [Rounding and Decimal](../guide/rounding.md)).
- Brackets have no `max`: each one ends where the next begins.
