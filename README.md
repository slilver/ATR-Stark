# ATR-Stark

This repository maintains Sage code for numerical computations of Stark units over almost totally real (ATR) fields. I use Shintani's method as in my PhD dissertation (Black, 2025), and build upon 2009 work by Ren and Sczech. Bergeron, Charollois, and Garcia (2023) and Morain (2024) work in the same setting, but use entirely different methods.

The Jupyter notebook `Signed_fundamental_domain_Espinoza.ipynb` computes a signed Shintani domain for the action of the group of $\mathfrak{f}$-units inside an ATR field $K$ (using Espinoza's 2014 algorithm).

The Jupyter notebook `Computations_of_Ls.ipynb` takes as input a signed Shintani domain for $K$ and an implementation of numerical approximations of log gamma functions, and computes formulas for Stark units using my conjectural formula.

The Jupyter notebook `Log_gamma_Ruijsenaars.ipynb` contains an in-progress implementation of numerical approximations of log gamma functions using asymptotic formulas developed by Ruijsenaars (2000). 
