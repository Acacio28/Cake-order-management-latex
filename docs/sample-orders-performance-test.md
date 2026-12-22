# Sample Orders for Performance Testing (Table 5.2)

Use these 10 orders for both methods: **livru kadernu** and **Cake Order App**.
All prices come from the seeded price table in `SeedData.kt`.

## Seeded price table

| Shape | 6 in | 8 in | 10 in | 12 in |
|---|---:|---:|---:|---:|
| Circle | 30.00 | 45.00 | 60.00 | 80.00 |
| Square | 35.00 | 50.00 | 70.00 | 95.00 |
| Heart | 40.00 | 55.00 | 75.00 | 100.00 |

## Sample orders (10)

| # | Client name | Phone | Address | Delivery date/time | Cake title | Tiers (level, shape, size, color, price) | Total (USD) |
|---:|---|---|---|---|---|---|---:|
| 1 | Maria da Silva | +670 7712 3456 | Dili | 2027-01-05 10:00 | Bolu Aniversáriu Ana | 1. Circle, 8 in, White, 45.00 | 45.00 |
| 2 | José Santos | +670 7823 4567 | Becora | 2027-01-06 14:00 | Wedding Cake | 1. Square, 10 in, White, 70.00; 2. Square, 8 in, Pink, 50.00 | 120.00 |
| 3 | Ana Costa | +670 7934 5678 | Metiaut | 2027-01-08 09:00 | Heart Birthday | 1. Heart, 8 in, Red, 55.00 | 55.00 |
| 4 | Manuel Pereira | +670 7545 6789 | Comoro | 2027-01-10 16:00 | Tiered Party Cake | 1. Circle, 12 in, Blue, 80.00; 2. Circle, 10 in, White, 60.00; 3. Circle, 8 in, Pink, 45.00 | 185.00 |
| 5 | Sofia Martins | +670 7656 7890 | Farol | 2027-01-12 11:00 | Chocolate Cake + Bolu Kafe | Cake A: Square, 8 in, Brown, 50.00; Heart, 6 in, Red, 40.00. Cake B: Circle, 6 in, Cream, 30.00 | 120.00 |
| 6 | Domingos Soares | +670 7767 8901 | Balide | 2027-01-15 13:00 | Anniversary Cake | 1. Heart, 10 in, Pink, 75.00; 2. Heart, 8 in, White, 55.00 | 130.00 |
| 7 | Rosa Fernandes | +670 7878 9012 | Lahane | 2027-01-18 10:00 | Bolu Simples | 1. Circle, 6 in, Yellow, 30.00 | 30.00 |
| 8 | Carlos Alves | +670 7989 0123 | Taibesi | 2027-01-20 15:00 | Wedding Tier | 1. Square, 12 in, White, 95.00; 2. Square, 10 in, Blue, 70.00; 3. Square, 8 in, Gold, 50.00 | 215.00 |
| 9 | Isabel Gomes | +670 7490 1234 | Vila Verde | 2027-01-22 12:00 | Bolu Korasaun | 1. Heart, 12 in, Red, 100.00; 2. Circle, 8 in, Pink, 45.00 | 145.00 |
| 10 | António Lopes | +670 7591 2345 | Bidau | 2027-01-25 09:30 | Bolu Aniversáriu | 1. Circle, 10 in, White, 60.00; 2. Square, 8 in, Blue, 50.00 | 110.00 |

## How to use these for Table 5.2

1. Write all 10 orders in the notebook (or prepare them as the "manual" set).
2. Enter the same 10 orders in the app.
3. Measure with a stopwatch, 3 trials per activity, then average.

### Target order for "Buka pedidu ida"
Use order **#9 — Isabel Gomes, delivery 2027-01-22** (or any fixed order).
Find it in the notebook by flipping pages, and in the app via Orders search.

### Recording sheet

| Activity | Livru (média) | Aplikasaun (média) | Diferensa |
|---|---:|---:|---:|
| Buka pedidu ida | ___ min | ___ s | ___ |
| Rejistu pedidu foun | ___ min | ___ min | ___ |
| Kalkula folin bolu ho tier barak | ___ min | ___ s | ___ |
| Sala iha folin/detallu pedidu | ___ % | ___ % | ___ |

### Error check for "Sala iha folin/detallu pedidu"
Check each order against the table above and count any order with at least one error
(wrong total, wrong tier shape/size, wrong delivery date, missing client detail).

```
Error % = (orders with at least one error / 10) × 100
```

Record which order(s) had errors so the report analysis can mention the cause honestly.
