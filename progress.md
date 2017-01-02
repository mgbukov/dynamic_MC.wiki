# Jan 2016
<details><summary>2 Jan 2017: Running simulated annealing for obtaining bunch or comparisions</summary><p>
 - First running zero-temperature with various evolution times <br/>
 - Saving protocols and all internal info for later use (computing order parameters and different metrics, etc.) 
 - Quenching from T=0.04 with different number of quenches
</p></details>

# Dec 2016

&nbsp; &nbsp; 15 Dec 2016: Simulated annealing set-up so it can be compared one to one with reinforcement learning.

# Nov 2016
&nbsp; &nbsp; 2 Nov 2016: Simulated annealing using QuSpin is working, can now benchmark RL!

# Oct 2016

&nbsp; &nbsp; 27 Oct 2016: corrected few bugs in ABQ (still diverges)

&nbsp; &nbsp; 26 Oct 2016: added Q-U, Q-U-TO (all converge), and Q-WIS-GTD, ABQ (both diverge)

&nbsp; &nbsp; 25 Oct 2016: added Q-TO (converges)

<details><summary>21 Oct 2016: continued exploring Q learning with t-dep states</summary><p>
1. Redefined physics params of car mountain problem. Optimal protocol for standard Q-learning contains 31 states. <br/>
2. Time-dep Q-learning converges at 40 steps for `eps=0`. 
</p></details>

<details><summary>20 Oct 2016: exploring true online (TO) learning with t-dep states</summary><p>
1. Edited function RL_QL_time in func_approx.py. Works slowly, requires many episodes to converge. <br/>
</p></details>

<details><summary>19 Oct 2016: performance metric, starting to code True Online learning</summary><p>
1. Added performance metric to compare learning methods <br/>
</p></details>

<details><summary>18 Oct 2016: playing with jupyter notebooks </summary><p>
1. [notebook](http://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/mgbukov/dynamic_MC/jupyter/example.html)
</p></details>

&nbsp; &nbsp; 17 Oct 2016: bug in the tiling resolved. Reproduced Sutton&Barto's plots for Car mountain

<details><summary>16 Oct 2016: found bug with the features vector `Theta` </summary><p>
1. `Theta` vector must contain all 2D elements of the tilings.
</p></details>

<details><summary>15 Oct 2016: started project</summary><p>
1. Q-learning converges faster than SARSA;<br/>
2. Q-learning with t-dep states learn but not efficiently;<br/>
3. problem for SARSA, QL, QL_time to converge for `eps=0.1`;<br/>
4. SARSA does not completely reproduce Fig from Sutton&Barto
</p></details>
