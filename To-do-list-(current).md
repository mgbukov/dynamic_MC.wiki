* Marin:
## 1. Investigate convergence in the case of time-dependent states
## 2. Understand importance sampling for tabular methods ? 
## 3. Make jupyter notebook of results (template available) that contains plots, data used for the plot, py script for plot and py script to generate data. Use a fixed seed (reproducibility).
* Alex:
1. Implement a stochastic gradient descent option (annealing at zero temperature)
2. Run codes for following specifications and compute the following quantities:
- Do the F vs total time T curve
- Save the optimal protocols and the inst. fidelity vs iteration number within every run
- actions=[-0.8,0.,0.8]
- continuous protocol: +- [0,0.1,0.2,0.5,1.0,2.0,4.0,8.0] 
- psi_i=GS(hx=-1), psi_f=GS(hx=+1)
- hx\in[-4,4] [the initial field is pre-quenched to -4.0]
- Time slices: np.linspace(0.25,2.5,10). Running 2E4 episodes (Marin)
- Compute EA order parameter 
- Perform t-SNE plots of obtained bang-bang spin configurations (could be Potts spin too) 
 