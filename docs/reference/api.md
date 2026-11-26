# API

All amounts and rates are `decimal.Decimal`. All value types are frozen dataclasses.

## Rules

### `TaxRules`

```py
TaxRules(
    brackets: tuple[Bracket, ...],
    min_salary: Decimal,
    compensation_tax_rate: Decimal,
    social_security: SocialSecurity | None = None,
    rounding: Rounding = to_cents,
)
```

Everything the law fixes for one period.

Raises `ValueError` when `brackets` is empty, doesn't start at `lower == 0` or isn't strictly
increasing, when `min_salary < 0`, or when `compensation_tax_rate` isn't in `[0, 1)`.

Guide: [Tax rules](../guide/rules.md).

### `Bracket`

```py
Bracket(lower: Decimal, rate: Decimal)
```

A tax band from `lower` up to the next bracket's `lower`; the last one has no top.

Raises `ValueError` when `lower < 0` or `rate` isn't in `[0, 1)`.

### `SocialSecurity`

```py
SocialSecurity(rate: Decimal, min_salary: Decimal, rounding: Rounding = to_cents)
```

The employee's social security contribution: `rounding(insured_salary * rate)`.

Raises `ValueError` when `rate` isn't in `[0, 1)` or `min_salary < 0`.

## Salary

### `salary_breakdown`

```py
salary_breakdown(
    rules: TaxRules, gross: Decimal, *, insured_salary: Decimal | None = None
) -> SalaryBreakdown
```

Social security on `insured_salary` (default: `gross`), taxable salary, tax and net.

Raises `ValueError` when the insured salary is below `rules.social_security.min_salary`.

Guide: [Salary tax](../guide/salary.md).

### `SalaryBreakdown`

```py
SalaryBreakdown(gross: Decimal, social_security: Decimal, taxable: Decimal, tax: Decimal)
```

| Member | Description |
| --- | --- |
| `gross` | the gross salary |
| `social_security` | the contribution deducted before tax |
| `taxable` | `gross - social_security` |
| `tax` | bracket tax on `taxable`, rounded with `rules.rounding` |
| `net` | property: `gross - social_security - tax` |

### `salary_tax`

```py
salary_tax(rules: TaxRules, gross: Decimal, *, insured_salary: Decimal | None = None) -> Decimal
```

`salary_breakdown(...).tax`.

### `social_security_deduction`

```py
social_security_deduction(rules: TaxRules, insured_salary: Decimal) -> Decimal
```

The contribution on `insured_salary`; `0` when `rules.social_security` is `None`.

Raises `ValueError` when `insured_salary` is below `rules.social_security.min_salary`.

### `gross_salary`

```py
gross_salary(rules: TaxRules, net: Decimal) -> Decimal
```

The smallest whole gross salary whose net (social security based on the gross itself) is at
least `net`.

Raises `SalaryBelowMinimumError` when `net < rules.min_salary`.

Guide: [Gross salary from net](../guide/gross-salary.md).

## Compensation

### `compensation_tax`

```py
compensation_tax(rules: TaxRules, amount: Decimal) -> Decimal
```

`rules.rounding(amount * rules.compensation_tax_rate)`.

### `gross_compensation`

```py
gross_compensation(rules: TaxRules, net: Decimal) -> Decimal
```

`rules.rounding(net / (1 - rules.compensation_tax_rate))`.

Guide: [Compensation](../guide/compensation.md).

## Packages

### `split_net_package`

```py
split_net_package(rules: TaxRules, net_total: Decimal, compensation_share: Decimal) -> Package
```

Pays `compensation_share` of `net_total` as compensation and the rest (rounded down to a
whole number) as salary. If that salary is below `rules.min_salary`, the salary is the
minimum and the compensation makes up the difference.

Raises `ValueError` when `compensation_share` isn't in `[0, 1]`, and
`SalaryBelowMinimumError` when `net_total < rules.min_salary`.

Guide: [Splitting a net package](../guide/package.md).

### `Package`

```py
Package(salary: Decimal, compensation: Decimal)
```

The gross salary and gross compensation to pay.

## Rounding

### `Rounding`

```py
Rounding = Callable[[Decimal], Decimal]
```

### `round_to`

```py
round_to(step: Decimal, method: str = ROUND_HALF_EVEN) -> Rounding
```

A function rounding to the nearest multiple of `step` with a `decimal` rounding mode
(`ROUND_CEILING`, `ROUND_FLOOR`, `ROUND_HALF_UP`...).

Raises `ValueError` when `step <= 0`.

### `to_cents`

```py
to_cents: Rounding = round_to(Decimal("0.01"))
```

The default rounding: half-even to the cent.

Guide: [Rounding and Decimal](../guide/rounding.md).
