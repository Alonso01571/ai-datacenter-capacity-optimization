# AI Compute Capacity Optimization

Mixed-integer optimization of an inference computing infrastructure across Europe and the United States. This academic project models where to activate data centers, which GPU nodes to install, and how to allocate demand while respecting latency, capacity, budget, and resilience constraints.

## Deployment map

![World map with regional insets for the eight market hubs, eight candidate data centers and four selected centers](docs/deployment-map.svg)

Green markers show the selected centers and their installed node counts. Orange diamonds mark approximate reference locations for the markets. [Natural Earth basemap](https://www.naturalearthdata.com/downloads/110m-physical-vectors/110m-land/).

## Model

- **Objective**: multi-objective weighted sum with goal programming. Cost is an attribute to minimize: data-center activation, hardware and electricity over 2027–2029. Latency is an "at most" goal for each market–center pair, with a 60 ms target. A positive deviation variable measures how far each pair exceeds it, in HEH·ms/day. The objective is λ_C · cost + λ_L · Σ deviations.
- **Decisions**: active locations, integer numbers of H100, H200 and B200 nodes, workload allocation by market, location and technology, and latency deviations.
- **Constraints**: demand coverage, 80% maximum utilization, power and hardware availability, a €18 million CAPEX budget, geographic resilience and the latency goal. Latency is no longer a hard limit.
- **Tools**: Python, Pyomo, Gurobi and pandas.

The case uses fixed input data from the course project. Electricity costs cover 1,095 days without discounting, following the supplied formulation. Energy coefficients already include PUE. The full formulation is in [docs/Formulacion_Proyecto_Optimizacion.pdf](docs/Formulacion_Proyecto_Optimizacion.pdf).

## Result

With λ_C = 1 and λ_L = 5·10⁻⁵ M€ per HEH·ms/day, the solver finds a cost of **€16.185164 million**, including €15.24 million in CAPEX. The latency deviation totals 94.7 HEH·ms/day, or €0.004736 million once weighted. The solution activates Madrid, Eemshaven, Columbus and Dallas with 29 nodes. Only 2.96 HEH/day of US East demand goes above the latency goal, served from Madrid at 92 ms. The notebook contains the workload allocation, cost breakdown, constraint checks and a parametric sweep over λ_L. From about λ_L = 5.9·10⁻⁴, the sweep recovers the strict 60 ms solution at €16.206904 million.

## Run

Install Python, Jupyter, Pyomo, pandas and gurobipy. A valid Gurobi license is required.

```bash
pip install jupyter pyomo pandas gurobipy
jupyter notebook Proyecto_Final_Optimizacion.ipynb
```

Run the cells in order. All case data are embedded in the notebook. This is a classroom case study, with no claim of affiliation with OpenAI.

## Authors

Miguel Pajuelo and Alonso Bernabé.
