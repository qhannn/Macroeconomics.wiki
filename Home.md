---
title: "Advanced Macro Economics"
author: "Kagan"
date: "December 18, 2019"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

## Assumptions of Solow Model

1. Constant return to scale
2. Perfect Competition
* Perfect Competition and flexible prices are assumed so, full employment hold each moment in time. 
3. Complete Information
4. No Externalities
* No low subsistence trap (Malthusian barriers)


## Solow Model Notes

The Solow Model combines the neoclassical assumptions of perfect competition and flexible prices with a Keynesian Production Function. 
# Savings are exogenous and proportional to current income. 

$$\begin{align}
&(S_t)= s*(Y_t)=(I_t)\\
I_t &-> \textit{Investment}\\
\end{align}$$

* Depreciation of Capital is exogeneous and constant over time.

$$\begin{align}
&(K^*_t)=\delta*(K_t)\\
\end{align}$$


## Kaldor's Facts

Kaldor identified 6 remarkable emprical regularities characterizing modern economic growth.

1. The Output per worker (Y/L) grows over time as a sustained rate. 
*Solow Model says Output per worker is constant*
2. The Captial Stock per worker (K/L) grows over time as a sustained rate. 
*Solow Model says Output per worker is constant*
3. The captial output ratio (Y/K) exhibits no clear trend over time.
*Consistent with the Solow MOdel f(depreciation,population growth,saving rate)*
4. The real return of capital is relatively constant over time.
*Consistent with the Solow MOdel f(alpha,K/L) *
5. The shares of labor and capital on national income are roughly constant over time.
*Consistent with the Solow MOdel f(alpha) *
6. There are wide differences in the growth rate of productivity across countries. 
*Productivity-A constant in Solow Model across countries *

## Failing of Solow Model

The main methodological failing of Solow Model is,
* Actions of consumers are simply assumed in a modern macro model. 
* Utility Function -> Budget constraints and deriving consumers optimal actions. 

Therefore, this model is useless analysing 
1. Business Cycles
2. Monetary Policy
3. Unemployment
4. Welfare effects of policy

## Growth Accounting
Solow's model decomposed growth into 3 components:
1. Labor Force growth
2. Capital Accumulation
3. Technical Progress

## The Solow Residiual
By definition, the solow residual measures the part of actual output growth that is not accounted for by factor accumulation. 

$$\begin{align}
& \frac{\dot Y}{Y}=\frac{\dot A}{A}+\beta\frac{\dot K}{K}+(1-\beta)\frac{\dot L}{L}\\
\end{align}$$

This residual captures much more than "technological progress" in narrow sense (changes in the "efficiency" with which existing technology and inputs are combined): it also captures unmeasured changes in the quality of inputs in the quality of inputs (skill increments in the labor force, quality of land, climate) and statistical errors. 

## Steady State of Capital

* Steady State of Capital corresponds to a "Balanced Growth Path" for the original variables.

* Balanced Growth Path is a sequence in which all of the variables grow at a constant rate.

## Convergence

How the initial level of capital affect growth rates?
* _Convergence_:Poor countries grow faster than rich countries.
* _Divergence_:Rich countries grow faster than poor countries. 

## Stochastic Process

Stochastic Process is a sequence of random variables $x_{1}, x_{2}, \dots, x_{n}$ and variables associated with its history 
$H_t=\{x_{t}, x_{t-1},x_{t-2} \dots\}$

## Markov Process

A Markov Process is a stochastic process with the property that
$Pr(x_{t+1}/H_t)=Pr(x_{t+1}/x_{t})$
where $Pr(x)$ is the probability distribution of "x"

 In other words, once we know today's state, knowing history (previous to today) does not change our forecasts of future. 
 
 * Markov Chain is a Markov Process with a countable State Space. 
 
# Linear Stochastic Process

1. White Noise: A process that satisfies the following conditions 
   
   $$\begin{align}
   &E(\epsilon_{t})=0 \\
   &E(\epsilon^2_{t})=\sigma^2_{\epsilon} \\
   &E(\epsilon_{t},\epsilon_{s})=0 \\
   \end{align}$$ 
  
# Moving Average (MA) Process

The Stochastic Process $X_t$ is a Moving Average Process of order K, if;
$X_t=\mu+ \epsilon_{t}+\theta_1\epsilon_{t-1},\theta_{2}x_{t-2} \dots+\theta_{k}x_{t-k}\}$

# Autoregressive (AR) Process

The stochastic process $X_t$ is an autoregressive Process of order k or an AR(k) Process if;
$X_t=\epsilon_t+\sum_{i=1}^k{a_i}X_{t-i}$

# Stationarity 

1. Stationary Stochastic Process:

*A strictly stationary is where the joint distribution of $x_t$ and $x_s$ depends only on $(t-s)$.
*Parameters such as mean and variance also do not change over time.

2. Covariance Stationary Stochastic Process: 
* Also defined as weak stationary stochastic process which .

$E(X_t)=E(X_s)=\mu$
$Cov(X_t,X_s)=E[(X_t-u)(X_s-u)]=\sigma (t-s)$
$Var(X_t)=\sigma(0)<\infty$

## Characteristics of RA Model

1. An unique equilibrium exists.
2. The economy follows a deterministic path.
3. The equilibrium is Pareto efficient.

## Value Function and Policy function

The value function is the unique solution of its Bellman Equation.
The optimal policy is a policy which tells us how to act to maximize return in every state. (Policy function hsows how to act in every state)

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

1. Taxes are equal to spendings .
2. Govenrment Revenues are equal to Government spendings.

## Distribution Effect in OLG

In OLS, labor's share of output goes to young, capital's share of output goes to old.

## Pareto Efficiency

is a state of allocation of sources from which it is impossible to reallocate so as to make any one individual or preferences better of without making at least one individual or preference worse off. 

## Pareto Dominance

A policy x Pareto dominates another policy y if two
conditions are satisfied:
1. No one strictly prefers another policy y to policy x - that is, for all i, $U_i(x)\geq U_i(y)$.
2. At least one person strictly prefers x to y, at least one i, $U_i(x)> U_i(y)$.

## Self-fullfilling Prophecies

A model in which there are two or more distinct forecasts of the future each of which will be correct, if agents in the economt thinks is to be correct. 

## Social Welfare Function

A social welfare funciton is a funciton
$W(x)=\dot W(u_1(x),u_2(x),u_3(x)\dots,u_4(x))$ such that $\dot W$ is increasing in all of its arguments. 
This function considers welfare for a given set of individual preferences or welfare rankings.

## Walrasian Equilibrium: 

A Walrasian equilibrium is a vector of prices, and a consumption bundle for each agent, such that; 

* Every agent's consumption maximizes her utility given prices. 
* Markets clear: the total demand for each commodity just equals the aggregate endowment.

## Externalities

an externality is the cost or benefit that affects a party who did not choose to incur that cost or benefit. 

## Real Business Cycle (1982)

Principles:

1. Money has a little importance in Business Cycle.
2. Business cycles are created by retional agents responding optimally to real shocks - mostly fluctuations in productivitiy growth. 

## Other Cycles

* Procyclical: a variable usually increases in booms, decreases in recession (i.e. Productivity (GDP Growth))
* Countercyclical: a variable that usually decreases in booms, increases in recession. (i.e. Unemployment)
* Acyclical: a variable shows no systematic relationship to the business cycle.

## Fiscal Policy

Government Policy about revenue and expenditure.

## Monetary Policy

Government Policy about money circulation in the economy. 
