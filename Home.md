---
title: "Advanced Macro Economics"
author: "Kagan"
date: "December 18, 2019"
output: html_document
---



## Assumptions of the Solow Model

1. The constant return to scale
2. Perfect Competition
* Perfect Competition and flexible prices are assumed so, full employment hold each moment in time. 
3. Complete Information
4. No Externalities
* No low subsistence trap (Malthusian barriers)


## Solow Model Notes

The Solow Model combines the neoclassical assumptions of perfect competition and flexible prices with a Keynesian Production Function. 
# Savings are exogenous and proportional to current income. 

<a href="https://www.codecogs.com/eqnedit.php?latex=&(S_t)=&space;s*(Y_t)=(I_t)\\&space;I_t&space;&->&space;\textit{Investment}\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?&(S_t)=&space;s*(Y_t)=(I_t)\\&space;I_t&space;&->&space;\textit{Investment}\\" title="&(S_t)= s*(Y_t)=(I_t)\\ I_t &-> \textit{Investment}\\" /></a>

* Depreciation of Capital is exogenous and constant over time.

<a href="https://www.codecogs.com/eqnedit.php?latex=&(K^*_t)=\delta*(K_t)\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?&(K^*_t)=\delta*(K_t)\\" title="&(K^*_t)=\delta*(K_t)\\" /></a>


## Kaldor's Facts

Kaldor identified 6 remarkable emprical regularities characterizing modern economic growth.

1. The Output per worker (Y/L) grows over time as a sustained rate. 
*Solow Model says Output per worker is constant*
2. The Captial Stock per worker (K/L) grows over time as a sustained rate. 
*Solow Model says Output per worker is constant*
3. The capital-output ratio (Y/K) exhibits no clear trend over time.
*Consistent with the Solow MOdel f(depreciation, population growth, saving rate)*
4. The real return of capital is relatively constant over time.
*Consistent with the Solow MOdel f(alpha,K/L) *
5. The shares of labor and capital on national income are roughly constant over time.
*Consistent with the Solow MOdel f(alpha) *
6. There are wide differences in the growth rate of productivity across countries. 
*Productivity-A constant in Solow Model across countries *

## Failing of the Solow Model

The main methodological failing of the Solow Model is,
* Actions of consumers are simply assumed in a modern macro model. 
* Utility Function -> Budget constraints and deriving consumers optimal actions. 

Therefore, this model is uselessly analyzing 
1. Business Cycles
2. Monetary Policy
3. Unemployment
4. Welfare effects of policy

## Growth Accounting
Solow's model decomposed growth into 3 components:
1. Labor Force growth
2. Capital Accumulation
3. Technical Progress

## The Solow Residual
By definition, the Solow residual measures the part of actual output growth that is not accounted for by factor accumulation. 

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\dot&space;Y}{Y}=\frac{\dot&space;A}{A}&plus;\beta\frac{\dot&space;K}{K}&plus;(1-\beta)\frac{\dot&space;L}{L}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\dot&space;Y}{Y}=\frac{\dot&space;A}{A}&plus;\beta\frac{\dot&space;K}{K}&plus;(1-\beta)\frac{\dot&space;L}{L}" title="\frac{\dot Y}{Y}=\frac{\dot A}{A}+\beta\frac{\dot K}{K}+(1-\beta)\frac{\dot L}{L}" /></a>

This residual captures much more than "technological progress" in a narrow sense (changes in the "efficiency" with which existing technology and inputs are combined): it also captures unmeasured changes in the quality of inputs (skill increments in the labor force, quality of land, climate) and statistical errors. 

## the Steady State of Capital

* Steady State of Capital corresponds to a "Balanced Growth Path" for the original variables.

* Balanced Growth Path is a sequence in which all of the variables grow at a constant rate.

## Convergence

How the initial level of capital affects growth rates?
* _Convergence_: Poor countries grow faster than rich countries.
* _Divergence_: Rich countries grow faster than poor countries. 

## Stochastic Process

Stochastic Process is a sequence of random variables <a href="https://www.codecogs.com/eqnedit.php?latex=$x_{1},&space;x_{2},&space;\dots,&space;x_{n}$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$x_{1},&space;x_{2},&space;\dots,&space;x_{n}$" title="$x_{1}, x_{2}, \dots, x_{n}$" /></a> and variables associated with its history 

<a href="https://www.codecogs.com/eqnedit.php?latex=$H_t=\{x_{t},&space;x_{t-1},x_{t-2}&space;\dots\}$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$H_t=\{x_{t},&space;x_{t-1},x_{t-2}&space;\dots\}$" title="$H_t=\{x_{t}, x_{t-1},x_{t-2} \dots\}$" /></a>
## Markov Process

A Markov Process is a stochastic process with the property that
<a href="https://www.codecogs.com/eqnedit.php?latex=$Pr(x_{t&plus;1}/H_t)=Pr(x_{t&plus;1}/x_{t})$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$Pr(x_{t&plus;1}/H_t)=Pr(x_{t&plus;1}/x_{t})$" title="$Pr(x_{t+1}/H_t)=Pr(x_{t+1}/x_{t})$" /></a>
where <a href="https://www.codecogs.com/eqnedit.php?latex=$Pr(x)$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$Pr(x)$" title="$Pr(x)$" /></a> is the probability distribution of "x"

 In other words, once we know today's state, knowing history (previous to today) does not change our forecasts of the future. 
 
 * Markov Chain is a Markov Process with a countable State Space. 
 
# Linear Stochastic Process

1. White Noise: A process that satisfies the following conditions 
   
   <a href="https://www.codecogs.com/eqnedit.php?latex=&E(\epsilon_{t})=0&space;\\&space;&E(\epsilon^2_{t})=\sigma^2_{\epsilon}&space;\\&space;&E(\epsilon_{t},\epsilon_{s})=0&space;\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?&E(\epsilon_{t})=0&space;\\&space;&E(\epsilon^2_{t})=\sigma^2_{\epsilon}&space;\\&space;&E(\epsilon_{t},\epsilon_{s})=0&space;\\" title="&E(\epsilon_{t})=0 \\ &E(\epsilon^2_{t})=\sigma^2_{\epsilon} \\ &E(\epsilon_{t},\epsilon_{s})=0 \\" /></a>
  
# Moving Average (MA) Process

The Stochastic Process <a href="https://www.codecogs.com/eqnedit.php?latex=$X_t$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_t$" title="$X_t$" /></a> is a Moving Average Process of order K, if;
<a href="https://www.codecogs.com/eqnedit.php?latex=$X_t=\mu&plus;&space;\epsilon_{t}&plus;\theta_1\epsilon_{t-1},\theta_{2}x_{t-2}&space;\dots&plus;\theta_{k}x_{t-k}\}$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_t=\mu&plus;&space;\epsilon_{t}&plus;\theta_1\epsilon_{t-1},\theta_{2}x_{t-2}&space;\dots&plus;\theta_{k}x_{t-k}\}$" title="$X_t=\mu+ \epsilon_{t}+\theta_1\epsilon_{t-1},\theta_{2}x_{t-2} \dots+\theta_{k}x_{t-k}\}$" /></a>

# Autoregressive (AR) Process

The stochastic process <a href="https://www.codecogs.com/eqnedit.php?latex=$X_t$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_t$" title="$X_t$" /></a> is an autoregressive Process of order k or an AR(k) Process if;
<a href="https://www.codecogs.com/eqnedit.php?latex=$X_t=\epsilon_t&plus;\sum_{i=1}^k{a_i}X_{t-i}$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_t=\epsilon_t&plus;\sum_{i=1}^k{a_i}X_{t-i}$" title="$X_t=\epsilon_t+\sum_{i=1}^k{a_i}X_{t-i}$" /></a>
# Stationarity 

1. Stationary Stochastic Process:

*A strictly stationary is where the joint distribution of <a href="https://www.codecogs.com/eqnedit.php?latex=$x_t$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$x_t$" title="$x_t$" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=$x_t$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$x_t$" title="$x_s$" /></a> depends only on <a href="https://www.codecogs.com/eqnedit.php?latex=$(t-s)$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$(t-s)$" title="$(t-s)$" /></a>.
*Parameters such as mean and variance also do not change over time.

2. Covariance Stationary Stochastic Process: 
* Also defined as a weak stationary stochastic process which.

<a href="https://www.codecogs.com/eqnedit.php?latex=$E(X_t)=E(X_s)=\mu$&space;$Cov(X_t,X_s)=E[(X_t-u)(X_s-u)]=\sigma&space;(t-s)$&space;$Var(X_t)=\sigma(0)<\infty$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$E(X_t)=E(X_s)=\mu$&space;$Cov(X_t,X_s)=E[(X_t-u)(X_s-u)]=\sigma&space;(t-s)$&space;$Var(X_t)=\sigma(0)<\infty$" title="$E(X_t)=E(X_s)=\mu$ $Cov(X_t,X_s)=E[(X_t-u)(X_s-u)]=\sigma (t-s)$ $Var(X_t)=\sigma(0)<\infty$" /></a>
## Characteristics of RA Model

1. A unique equilibrium exists.
2. The economy follows a deterministic path.
3. The equilibrium is Pareto efficient.

## Value Function and Policy function

The value function is the unique solution of its Bellman Equation.
The optimal policy is a policy that tells us how to act to maximize return in every state. (Policy function shows how to act in every state)

## Expectations

1. Naive Expectations.
People expect tomorrow just like today.
2. Adaptive Expectations.
People use some mechanical function of past events to predict future events
3. More sophisticated adaptive Expectations
People use some evolutionary approach where new prediction rules emerge and use the previous ones as long as they work.
4. Rational Expectations.
Agents know the true probability distribution of all future events. 
5. Perfect foresight.
Agents know exactly what will happen in the future. 

## Balance Budget

1. Taxes are equal to spendings.
2. Government Revenues are equal to Government spendings.

## Distribution Effect in OLG

In OLS, labor's share of output goes to young, capital's share of output goes to old.

## Pareto Efficiency

is a state of allocation of sources from which it is impossible to reallocate so as to make anyone individual or preferences better of without making at least one individual or preference worse off. 

## Pareto Dominance

A policy x Pareto dominates another policy y if two
conditions are satisfied:
1. No one strictly prefers another policy y to policy x - that is, for all i, $U_i(x)\geq U_i(y)$.
2. At least one person strictly prefers x to y, at least one i, $U_i(x)> U_i(y)$.

## Self-fulfilling Prophecies

A model in which there are two or more distinct forecasts of the future each of which will be correct if agents in the economy think is to be correct. 

## Social Welfare Function

A social welfare funciton is a funciton
<a href="https://www.codecogs.com/eqnedit.php?latex=$W(x)=\dot&space;W(u_1(x),u_2(x),u_3(x)\dots,u_4(x))$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$W(x)=\dot&space;W(u_1(x),u_2(x),u_3(x)\dots,u_4(x))$" title="$W(x)=\dot W(u_1(x),u_2(x),u_3(x)\dots,u_4(x))$" /></a> such that <a href="https://www.codecogs.com/eqnedit.php?latex=$\dot&space;W$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\dot&space;W$" title="$\dot W$" /></a> is increasing in all of its arguments. 
This function considers welfare for a given set of individual preferences or welfare rankings.

## Walrasian Equilibrium: 

A Walrasian equilibrium is a vector of prices, and a consumption bundle for each agent, such that; 

* Every agent's consumption maximizes her utility given prices. 
* Markets clear: the total demand for each commodity just equals the aggregate endowment.

## Externalities

an externality is a cost or benefit that affects a party who did not choose to incur that cost or benefit. 

## Real Business Cycle (1982)

Principles:

1. Money has little importance in the Business Cycle.
2. Business cycles are created by rational agents responding optimally to real shocks - mostly fluctuations in productivity growth. 

## Other Cycles

* Procyclical: a variable usually increases in booms, decreases in recession (i.e. Productivity (GDP Growth))
* Countercyclical: a variable that usually decreases in booms, increases in a recession. (i.e. Unemployment)
* Acyclical: a variable shows no systematic relationship to the business cycle.

## Fiscal Policy

Government Policy about revenue and expenditure.

## Monetary Policy

Government Policy about money circulation in the economy. 
