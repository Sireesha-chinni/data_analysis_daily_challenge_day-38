# Insurance Premium Calculator

A Python program that calculates a customer's annual insurance premium from their age, policy type and claim history. Built as the Day 38 coding challenge.

## Files

| File | Description |
|---|---|
| `Day-38-Data-analytics-challenge-python.ipynb` | Jupyter notebook with the solution |
| `Day38_Coding_Challenge.pdf` | Problem statement |

## Requirements

- Python 3.6 or later (the notebook was saved with 3.9.12)
- Jupyter Notebook or JupyterLab
- No external libraries

## How to run

1. Open a terminal in the project folder.
2. Run `jupyter notebook Day-38-Data-analytics-challenge-python.ipynb`.
3. Run all cells in order.
4. Answer the four prompts.

## Inputs

1. Customer name
2. Age (positive whole number)
3. Policy type: `health`, `vehicle` or `life` (not case-sensitive)
4. Number of claims in the last year (whole number, 0 or more)

## Premium rules

| Policy type | Base premium |
|---|---|
| health | ₹8,000 |
| vehicle | ₹12,000 |
| life | ₹10,000 |

| Condition | Adjustment |
|---|---|
| Age below 25 | +20% |
| Age 25 to 45 | No change |
| Age above 45 | +15% |
| 0 claims | -10% |
| 1 or 2 claims | No change |
| More than 2 claims | +25% |

The age adjustment is applied first. The claims adjustment is then applied to that result.

## Function

`calculate_premium(age, policy_type, claims)` returns the final premium, or `None` if the policy type is invalid. It expects `policy_type` in lowercase.

```python
calculate_premium(23, "health", 0)   # about 8640
```

## Sample run

```
Enter customer name: Ravi
Enter age: 23
Enter policy type (health/vehicle/life): health
Enter number of claims in the last year: 0

Customer Name: Ravi
Policy Type: health
Base Premium: ₹8000
Final Premium: ₹8640
```

Calculation: 8000 × 1.20 = 9600, then 9600 × 0.90 = 8640.

## Error handling

| Problem | Message |
|---|---|
| Age or claims is not a whole number | `Error: Age and claims must be whole numbers.` |
| Age is 0 or less, or claims are negative | `Error: Age must be positive and claims cannot be negative.` |
| Unknown policy type | `Error: Invalid policy type. Choose health, vehicle, or life.` |

## Skills practised

Variables, input and output, conditional statements, arithmetic, input validation and functions.
