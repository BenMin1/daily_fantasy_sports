# Daily Fantasy Sports: Simulation and Portfolio Optimization

## Overview

This project investigates the application of stochastic simulation and mathematical optimization to daily fantasy football, building on the framework proposed by Haugh and Singal in *How to Play Fantasy Sports Strategically (and Win)* (2016).

The problem is approached from a portfolio optimization perspective, accounting for uncertain player performance, correlated outcomes, opponent behavior, and nonlinear contest payout structures.

## Research Objective

Maximizing expected fantasy points does not necessarily maximize expected contest returns, particularly in large-field tournaments with top-heavy payout structures. This project investigates alternative candidate lineup selection methodologies that account for the distribution of potential outcomes.

## Methodology

- **Monte Carlo Simulation:** Simulate player performances and evaluate lineup outcomes under uncertainty.
- **Large-Field Contest Simulation:** Model competing entries and evaluate rank-based payouts.
- **Mathematical Optimization:** Generate candidate lineups subject to salary and roster constraints.
- **Portfolio Construction:** Account for correlations and diversification across multiple entries.

## Extensions

The project explores several extensions to the original research framework:

- **Lognormal Distributions:** Model player fantasy point distributions to capture positive skewness and asymmetric upside potential.
- **Importance Sampling:** Investigate candidate lineup selection through more efficient estimation of rare, high-payout outcomes.
- **Conditional Value at Risk (CVaR):** Explore alternative candidate selection objectives that incorporate tail behavior rather than relying solely on expected performance.

## Applications

The framework demonstrates the application of Monte Carlo methods, rare-event simulation, stochastic optimization, and portfolio theory to competitive decision-making under uncertainty.

## Reference

Haugh, M. B., & Singal, R. (2016). *How to Play Fantasy Sports Strategically (and Win).* Working paper.
