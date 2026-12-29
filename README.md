# Filling the Gaps in the US Census

The US only does a full census every 10 years. This project compares three interpolation methods for estimating the population in the years between, then uses the best one to find when the population reached a certain size.

This was my numerical methods final at San Diego State University. The write-up is on [my portfolio](https://james-hagerman.github.io/2026-12-18-Filling-The-Gaps-In-The-Census/).

![All three methods compared to the yearly population](images/methods.png)

## Results

Each method was given only the 10 decade populations from 1900 to 1990, then compared to the Census Bureau's numbers for the 81 years in between.

| Method | Average error | Average error in people |
|---|---|---|
| Cubic spline | 0.33% | 414,000 |
| Linear | 0.45% | 618,000 |
| Lagrange | 1.76% | 1,621,000 |

To find when the population reached 224,000,564, I shifted the spline down by that number and looked for where it crosses zero. All three root finding methods landed on January 14, 1979. Bisection needed 27 guesses to get within one person, while the secant method and Newton's method each needed 4.

![Error at each step for each root finding method](images/root-finding.png)

## How it works

- **Interpolation:** linear, Lagrange, and natural cubic splines are written from scratch with NumPy. The spline is a system of 36 equations solved with `np.linalg.solve`.
- **Root finding:** bisection, secant, and Newton's method are also written from scratch.

## Run it

```
pip install -r requirements.txt
jupyter lab census_interpolation.ipynb
```

## Data

National population from the [US Census Bureau](https://www.census.gov/programs-surveys/popest.html).

- `popclock_decades.csv`: the 10 decade years the methods were given
- `popclock_between.csv`: the years in between, used to check them

The yearly numbers are Census Bureau estimates, not full counts, so the errors show how close each method gets to those estimates.
