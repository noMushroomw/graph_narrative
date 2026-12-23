# Example: why 1900 was not a leap year

The rule explains which year gets a leap day. The amount of drift explains why the rule is useful.

## Question

Why was 1900 not a leap year when 2000 was?

## Input: a dense draft answer

The Gregorian calendar skips century years. Actually, that is not quite right: century years are skipped unless they are divisible by 400. 2000 was divisible by 400, so it was a leap year, while 1900 was divisible by 100 but not by 400. People born on February 29 usually celebrate on February 28 or March 1 in common years. The Julian calendar added a leap day every four years, giving an average year of 365.25 days, while the tropical year, measured from one March equinox to the next, is 365.2422 days to four decimal places. The difference, 0.0078 days per year, adds up to 3.12 days every 400 years. By 1582 the March equinox fell on March 11, ten days earlier than in the fourth century, when it fell on March 21. This mattered to the church because the date of Easter is computed from the March equinox. The reform of 1582 under Pope Gregory XIII introduced the century rule. With 97 leap years in every 400, the average year is 365.2425 days, which leaves an error of 0.0003 days per year, so the calendar gains a full day only after more than 3,000 years. So, in short, the century rule exists to correct the drift.

## Output

In the Gregorian calendar, a century year gets a leap day exactly when it is divisible by 400. **1900** leaves a remainder of 300 when divided by 400, so February had 28 days. **2000** equals 5 × 400, so February had 29.

Why 400? The Julian calendar added a leap day every four years. Its average year of 365.25 days was a little longer than the roughly 365.2422 days between March equinoxes. Over 400 years the calendar gained about **400 × (365.25 − 365.2422) = 3.12 days**, pushing the equinox earlier on the calendar.

The Gregorian reform kept just one of the four century leap days in each 400-year cycle. Removing three leap days leaves 97 instead of 100 and brings the average year down to 365.2425 days, just 0.0003 days too long.

```mermaid
flowchart TD
  A["3.12 days of drift in 400 years"] -->|remove three leap days| B["Keep one century leap year in four"]
  B -->|Gregorian rule| C{"Is the century year divisible by 400?"}
  C -->|No| D["1900 · 28 days in February"]
  C -->|Yes| E["2000 · 29 days in February"]
```

## How the graph was built

The calendar rule and each year's remainder together determine the answer. The drift calculation explains why the reform removes three leap days per cycle. It cannot by itself pick which century keeps its leap day. That choice comes from the Gregorian rule. The draft's aside about birthdays does no work in either explanation.

See [testing a deletion](../references/pruning.md) and [ordering prerequisites](../references/ordering.md).
