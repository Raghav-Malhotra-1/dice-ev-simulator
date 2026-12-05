# Dice Game Expected Value Simulator

A Python project that plays simple dice games 100,000 times each to find
their average payout (expected value) and the best strategy, then checks
the simulated results against the exact math.

## Games
1. **Roll one die:** expected value 3.5
2. **Roll two dice, keep the higher:** expected value 161/36 ≈ 4.47
3. **Roll once with one optional re-roll:** tests every re-roll rule

## Key finding
The best strategy is to re-roll on 1, 2 or 3, which gives an expected value
of 4.25. A re-roll is worth 3.5 on average, so you only keep rolls that beat it.
The simulated results matched the theoretical values within about 0.01.

## Tools
Python, random, matplotlib (Google Colab)
