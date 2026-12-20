# W03 · Formal acoustic-geometry bounds on paired starts (Z3 verification)

**Status:** Plan (verification script not yet run).  
**Owner:** @Darknesslog

## Question

[W03](../../discoveries/paired-starts.md) notes that in three paired starts (`1784->1785`, `1917->1918`, `A6->b6`), the later voice began before the earlier voice's second click reached the recorder, *"subject to the sound paths being direct."*

We use an SMT solver (**Z3**) and exact triangle-inequality bounds on [experiments/paired-starts.csv](../../experiments/paired-starts.csv) to:
1. Formally prove (`UNSAT`) that no 3D positions $(P_1, P_2, R)$ with direct-path propagation ($c \in [1450, 1550]\text{ m/s}$) and non-negative reaction time ($\tau \ge 0$) can produce a negative `margin_ms`.
2. Quantify the **exact minimum multipath/reflection excess path length** $\Delta L_{\min}$ (at $c = 1500\text{ m/s}$ and worst-case $c = 1450\text{ m/s}$, for $\tau = 0\text{ ms}$ and $\tau = 50\text{ ms}$) required to rescue the "waited for click 2" explanation on each negative-margin case.
3. Verify (`SAT`) that all 16 positive-margin rows remain geometrically feasible under direct-path waiting.
