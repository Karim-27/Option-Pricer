# Option Pricer

A desktop calculator for European call and put prices using the Black-Scholes model, built with Python and Tkinter.

![Black-Scholes calculator window](docs/screenshot.png)

## Run it

Needs Python 3 with Tkinter (included in the python.org installers for Windows and macOS).

```
pip install -r requirements.txt
python Main_Menu.py
```

Click **Black-Scholes Calculator**, enter the inputs and press **Calculate**.

## Inputs

| Field | Unit | Allowed |
|---|---|---|
| Stock price | $ | > 0 |
| Strike price | $ | > 0 |
| Risk-free interest rate | % per year | ≥ 0 |
| Time to maturity | years | > 0 |
| Volatility | % per year | > 0 |

Example: S = 100, K = 100, r = 5%, T = 1 year, σ = 20% gives a call of $10.45 and a put of $5.57.

## How it works

`Calculations.py` computes

d1 = [ln(S/K) + (r + σ²/2)·T] / (σ·√T),  d2 = d1 − σ·√T

C = S·N(d1) − K·e^(−rT)·N(d2),  P = K·e^(−rT)·N(−d2) − S·N(−d1)

where N is the standard normal CDF (`scipy.stats.norm`). Prices are rounded to the cent.

## Files

- `Main_Menu.py`: main window; start here.
- `Black_Scholes.py`: calculator window and input checks.
- `Calculations.py`: the pricing formulas.
