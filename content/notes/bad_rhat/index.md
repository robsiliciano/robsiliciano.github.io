+++
title = "Visualizing a Bad R-Hat"
date = 2026-11-29
description = "In a modern Bayesian statistics fit, you'll look at R-Hat to check for computational issues. Frequently the problem is a weird posterior geometry, which can be hard to visualize in high dimensions. This note goes over a one-dimensional example of poor mixing leading to a bad R-Hat."
[extra]
latex = true
+++

In a modern Bayesian statistics fit, you'll use a Markov Chain Monte Carlo algorithm to fit a distribution, then look at \\( \hat{R} \\) to check for computational issues. If the metric looks high, you've usually got a weird posterior geometry that's hard for the algorithm to move around.

Real distributions, especially the ones with fit problems, are hard to visualize. For this note, I've picked a nice one-dimensional distribution that can illustrate what \\( \hat{R} \\) might be telling you.

# Chains

\\( \hat{R} \\) is specifically used for diagnosing the fit of MCMC methods. These algorithms all have the basic structure: you're trying to estimate some distribution \\( F \\), but it's very hard to take draws from \\( F \\) directly.

Instead, you have some way to take conditional draws \\( x_1 \vert x_0 \\) where if \\( x_0 \sim F \\) then \\( x_1 \sim F \\). The various MCMC algorithms (Metropolis-Hastings, HMC, NUTS, etc.) all provide different ways to make this conditional draw.

Now we can't draw \\( x_0 \sim F \\), otherwise we wouldn't need anything fancy. However, we can keep drawing and hope \\( x_n \\) converges to \\( F \\) in a reasonable amount of time. These algorithms will usually have a tuning period to try to match this convergence.

The various algorithms then take \\( m = 1, \dots, M \\) chains, each of which is a sequence \\( \\{ x_n^m \\}_{n=1, \dots, N} \\) starting at a different \\( x_0^m \\). If they converge, then they should all look similar.

## R-Hat

\\( \hat{R} \\) is supposed to tell us about mixing and whether the chains look like they've fully explored the distribution.

If the chains explored properly, then they should all have produced broadly the same distribution. It shouldn't matter what chain a draw came from, so the variance of the estimated distribution shouldn't be driven by differences across chains.

However, if the chains don't explore the full distribution, then they'll probably have draws in different parts of the parameter space. Within-chain variance should be lower than the overall variance. \\( \hat{R} \\) will look for this variance mismatch for evidence of poor mixing.

## The Math

I'll define \\( \bar{x}^m = \frac{1}{N} \sum_{n} x_n^m  \\) as the average of chain \\( m \\), and \\( \bar{x} = \frac{1}{N M} \sum_{n, m} x_n^m \\) as the average across all chains.

The average **within-chain variance** is the average of the variance in each chain's draws.

{% <katex> %}
W = \frac{1}{M} \sum_{m = 1}^M \frac{1}{N-1} \sum_{n = 1}^N \left( x_n^m - \bar{x}^m \right)^2
{% </katex> %}

The **between-chain variance** is the variance of the averages across chains. Note that it's scaled up by \\( N \\) to be a rough estimate of the draw variance, since each chain's value is an average of \\( N \\) draws.

{% <katex> %}
  B = \frac{N}{M - 1} \sum_{m = 1}^M \left( \bar{x}^m - \bar{x} \right)^2
{% </katex> %}

With these terms, we can define the metric.

{% <katex> %}
\hat{R} = \sqrt{\frac{N - 1}{N} + \frac{1}{N} \frac{B}{W}}
{% </katex> %}

We'd like \\( \hat{R} \\) to be not much more than one. A value around \\( 1.005 \\) isn't too worrying, but \\( 1.2 \\) would be. You can see that this translates into the between-chain variance not being too far above the within-chain variance.

## In Practice

This simple \\( \hat{R} \\) isn't actually what people use today. You'd usually split your chains in half so you have \\( 2 M \\) chains of \\( N / 2 \\) samples. There are [various other improvements](https://projecteuclid.org/journals/bayesian-analysis/volume-16/issue-2/Rank-Normalization-Folding-and-Localization--An-Improved-Rˆ-for/10.1214/20-BA1221.full) found in [ArviZ](https://python.arviz.org/projects/stats/en/stable/api/generated/arviz_stats.rhat.html)'s measure. I'm showing the ArviZ \\( \hat{R} \\) that you'd use in the real world, but it won't match the result if you were to calculate it by hand using the calculations above.

# Twin Peaks

\\( \hat{R} \\) can flag if the Markov chain didn't explore the full distribution.

A great example is a mixture of two Gaussians. Consider \\( x_i = s_i v_i \\) where \\( s_i \sim U\\{-1, 1\\} \\) and \\( v_i \sim \mathcal{N}(\mu, 1) \\) for some mean \\( \mu \\).

The density is:

{% <katex> %}
p(x) = \frac{1}{2 \sqrt{2 \pi}} \left( e^{-(x - \mu)^2 / 2} +  e^{-(x + \mu)^2 / 2} \right)
{% </katex> %}

![Several Gaussian mixtures with different modes](gaussian_mixture.png)

For \\( \mu = 1 \\), there's still a single peak, and estimation will work smoothly.

However, we'll run into problems as \\( \mu \\) gets larger. The bigger \\( \mu \\) gets, the lower the density is at zero and the larger the "low density" area is between the peaks. As this area expands, the various MCMC algorithms will have a harder time getting across it in a given number of steps or draws. The individual peaks start to look more like a regular normal distribution, with no reason to explore far in the tails.

## PyMC

Let's start by building this model in [PyMC](https://www.pymc.io), a more Pythonic approach to computational Bayesian statistics than Stan. We can directly fit the distribution (it's like Bayesian inference on a prior and zero data).

```py
import pymc as pm

with pm.Model() as model:
    x = pm.NormalMixture("x", [0.5, 0.5], (-mu, mu), 1)
    idata = pm.sample(chains=4, random_seed=0)
```

We can then use that inference data `idata` to visualize the fit.

```py
import arviz as az

az.plot_trace(idata, var_names="x")
az.plot_dist(idata, var_names="x", aes={"color": ["chain"]})
```

## A Good Fit

We can take the case of the single-peaked \\( \mu = 1 \\) to see the Markov chain working well. The \\( \hat{R} \\) here is around 1.001, which is fine.

First, let's look at the distribution calculated by each chain. We have four chains, so four different estimates of the distribution. They won't perfectly line up, but you can see that they broadly match our expected result.

![Four chains showing posteriors roughly in line](posterior_1.png)

Next, let's look at the traces, the values of the draws from each chain. Each of the four chains is a different color, and you can see that they spread out over the parameter space. Even though subsequent draws are correlated, the draws cover the main part of the distribution over short periods of time.

![Four chains equally mixing over the range](draws_1.png)

## A Bad Fit

Now let's turn to a dual-peaked case, \\( \mu = 4 \\), where we'll run into a troubling \\( \hat{R} \\) of 1.28.

The poor fit shows up when we look at each chain's distribution. Two of the chains, red and green, only explored one of the peaks and show a single normal distribution. Another chain, orange, mostly explores the other peak, showing a large imbalance. The final chain, blue, roughly gets the two peaks, but not well balanced.

![Four chains showing different posteriors](posterior_4.png)

The traces show how each chain got those distributions. The red and green chains start in one peak, then never leave. The blue and orange chains only cross the low-density area two or three times. They see a second peak, but they can't get the relative probability, since they don't mix well. They end up with relative sizes based on the time between jumps.

![Four chains poorly mixing](draws_4.png)

Note that \\( \hat{R} \\) only caught this case because of one of two things: 
1. The gap was short enough that the sampler could get across a few times.
2. The chains didn't all start in the same region.

(Only one is necessary for \\( \hat{R} \\) to catch it, but both were true here.)

If we chose a larger \\( \mu \\), we'd have a one-in-eight chance that they all started and stayed in one peak. The \\( \hat{R} \\) would look nice, as the fit thinks it's exploring a Normal distribution.

# Reparameterization

All is not lost. We can estimate the same model if we write it differently.

The root of the problem is the multi-modal distribution with the low-probability region between the modes. We can fix this by reparameterizing the model using \\( s \\) and \\( v \\) directly.

```py
with pm.Model() as model:
    s = pm.Bernoulli("s", 0.5)
    v = pm.Normal("v", mu, 1)
    x = pm.Deterministic("x", (2 * s - 1) * v)
    idata = pm.sample(chains=4, random_seed=0)
```

If we run this, we get a nice \\( \hat{R} \\) of 1.003, and the posterior looks properly like the symmetric Gaussian mixture. Each chain agrees, which is what we were measuring with \\( \hat{R} \\).

![The correct Gaussian mixture distribution](fixed_posterior_4.png)

The chains are exploring a Normal distribution, which is nice and uni-modal. Note that we also have a discrete distribution here in \\( s \\), which has a different sampling algorithm. We can draw from \\( \textrm{Bernoulli}(0.5) \\) directly!

However, this trick works because the peaks are related to each other in a known way. If we start near one peak of \\( x \\) then we flip the sign, we end up in the other peak of \\( x \\), which has high density. If we didn't end near the peak, we'd find low density and be likely to reject the change as part of the MCMC algorithm.
