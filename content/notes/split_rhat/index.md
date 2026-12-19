+++
title = "Why Use Split R-Hat"
date = 2026-12-19
description = "This note has an example where split R-hat catches something that a basic R-hat wouldn't be able to catch. Despite the split being the standard practice, I had trouble finding out if the problems it's supposed to catch could actually show up in a real fit. Turns out, they can!"
[extra]
latex = true
+++

While the use of split \\( \hat{R} \\) is [ubiquitous in Bayesian computational statistics](https://sites.stat.columbia.edu/gelman/book/), there [don't seem to be any examples](https://statmodeling.stat.columbia.edu/2026/07/02/the-high-cost-of-split-r-hat/) of distributions where it would catch something. There may have been one years ago, but it has been lost to time.

This note has a simple, but stylized, example where the basic \\( \hat{R} \\) says a fit is fine, but the split properly catches the problem.

# The Idea of the Split

We use \\( \hat{R} \\) when looking at \\( M \\) chains, which are just vectors of length \\( N \\).

The calculation involves the within-chain variance \\( W \\) and the between-chain variance \\( B \\). Let's define \\( \bar{x}^m = \frac{1}{N} \sum_{n} x_n^m  \\) as the average of chain \\( m \\), and \\( \bar{x} = \frac{1}{N M} \sum_{n, m} x_n^m \\) as the average across all chains.

{% <katex> %}
\begin{align*}
  W &= \frac{1}{M} \sum_{m = 1}^M \frac{1}{N-1} \sum_{n = 1}^N \left( x_n^m - \bar{x}^m \right)^2  \\
  B &= \frac{N}{M - 1} \sum_{m = 1}^M \left( \bar{x}^m - \bar{x} \right)^2
\end{align*}
{% </katex> %}

The basic \\( \hat{R} \\) calculation is:

{% <katex> %}
\hat{R} = \sqrt{\frac{N - 1}{N} + \frac{1}{N} \frac{B}{W}}
{% </katex> %}

For more details, see [this note](@/notes/bad_rhat/index.md).

## The Problem

If we're interested in the distribution \\( U[0, 2000] \\), a good chain will look like a series of independent draws. Well, MCMC has some correlation between one draw and the next, but it shouldn't be too apparent. However, a really bad chain might look like a line: not stationary but covering the same values.

![One independent draw and one line](example.png)

Unfortunately, both of these examples have roughly the same values in their sequence. The order doesn't matter anywhere in calculating \\( W \\) or \\( B \\). If all the chains are of the same type, then we'll end up with similar \\( \hat{R} \\). A bunch of lines could pass the test as well as truly independent draws!

## Splitting

The idea in split \\( \hat{R} \\) is that we can split our chains in half to make \\( 2M \\) chains of length \\( N/2 \\).

In the case of the perfect chain \\( x_n \sim U[0, 2000] \\), the first and second halves have the same distribution, the intended \\( U[0, 2000] \\). We'll get approximately the same \\( W \\) and \\( B \\) here, for the same \\( \hat{R} \\).

However, the linear case spawns one chain \\( (x_1, \dots, x_{N/2}) \\) on the range \\( [0, 1000] \\) and one chain \\( (x_{N/2 +1}, \dots, x_N) \\) on the range \\( [1000, 2000] \\). The within-chain variances here will be smaller, as each half chain looks like draws from a uniform on a smaller interval. However, the between-chain variance will increase, as the mean of the first half is \\( 500 \\) while the mean of the second half is \\( 1500 \\). Higher \\( B \\) and lower \\( W \\) lead to a much higher \\( \hat{R} \\) after we split. Problem found!

# An Example

To see this problem in an actual distribution, let's start with a very simple [Laplace distribution](https://en.wikipedia.org/wiki/Laplace_distribution). Here's the setup with PyMC.

```py
import pymc as pm

with pm.Model() as model:
    x = pm.Laplace("x", mu=2_000, b=1)
```

We can sample this distribution directly, without adding in observational data.

## The Algorithm

To find a bad fit with a simple example, we'll also need a simple MCMC algorithm. We'll have to move away from the commonly used NUTS and the standard defaults.

We won't have to go too far, though. We'll replace NUTS with a basic Hamiltonian Monte Carlo, a reasonable but outdated algorithm. Most statistics packages add in sensible modifications, like adaptive step sizes. The example here will be easier if we get the step size wrong, so we'll turn that off and use the basic HMC.

Finally, we'll only use 100 draws for tuning, rather than the standard 1,000. This length will be too short for the HMC to get a sense of the distribution.

```py
step = pm.HamiltonianMC(adapt_step_size=False)
idata = pm.sample(
    chains=4,
    random_seed=0,
    step=step,
    tune=100,
    initvals={"x": 0},
)
```

The final setting is the initial values, here manually set to zero, to get around some of PyMC's good behavior. PyMC is smart and chooses initial points for the chain in a way that [makes sense with the prior](https://www.pymc.io/projects/docs/en/stable/contributing/implementing_distribution.html), like choosing the mean, median, or mode. In a simple example, like the one we're constructing with no data, we don't want to start in the most sensible area.

In practice, the prior's mode won't be the posterior's mode, so the perfect starting point is an artifact of the simple example.

## A Bad Run

When we run this model, we see the chains moving slowly towards the mean at 2,000. The basic \\( \hat{R} \\) comes out at about 1.003, which we'd usually consider good. Because the chains are moving from the same start to the end at roughly the same rate, they cover the same distribution.

![Several chains moving in a line](draws_2000_1_False_100.png)

However, the split \\( \hat{R} \\) is terrible at 2.112! The first half of each chain occupies a disjoint range from the second half, because the chains move linearly from zero to the distribution mean of 2,000.

You can see how bad the fit is by looking at the implied posterior. Had we not checked the split \\( \hat{R} \\), we'd think the distribution was uniform with a mean of about 1,000.

![A uniform distribution around 1,000](posterior_2000_1_False_100.png)

## A Good Run

If we turn back on the adaptive step sizes, we'll get back to properly mixed chains. Both the split and the basic \\( \hat{R} \\) are just about one in this case.

![Several chains mixing normally](draws_2000_1_True_100.png)

Even with the other limitations we made in terms of tuning, we'll end up roughly getting the target Laplace distribution.

![The Laplace distribution](posterior_2000_1_True_100.png)

## Why Laplace

The choice of the distribution is important here. The "Hamiltonian" in HMC refers to a physics-inspired algorithm that uses Hamiltonian dynamics to approximate an object moving around on a distribution.

Imagine hills where the high parts are where the distribution has low density, and the low parts are where the distribution has high density. An object moving around here will tend to be in the high-density areas, which is what we want from our chains.

HMC specifically sets the potential energy of a point to be the negative log density, \\( U(x) = -\log f(x) \\). The step is based off of numerically integrating the system of momentum \\( p \\) and location \\( x \\).

{% <katex> %}
\begin{align*}
  \frac{dp}{dt} &= - \frac{dU}{dx} = \frac{d}{dx} \log f(x)  \\
  \frac{dx}{dt} &= p
\end{align*}
{% </katex> %}

In the case of our Laplace distribution with mean 2,000, the density is:

{% <katex> %}
f(x) = \frac{1}{2} e^{-\vert x - 2000 \vert}
{% </katex> %}

This exponential form plays really nicely with the log, giving us a very nice absolute value plus a constant.

{% <katex> %}
\begin{align*}
  -\log f(x) &= \vert x - 2000 \vert + \log (2) \\
  \frac{d}{dx}\log f(x) &= \left\{ \begin{array}{c c} 1 & \textrm{if } x < 2000 \\ -1 & \textrm{if } x > 2000 \end{array} \right.
\end{align*}
{% </katex> %}

There's a fixed force that affects the momentum at a constant rate towards the distribution mean of 2,000. HMC starts with a random momentum each step, so the expected change per draw is roughly constant on the Laplace. If we used a distribution with a different tail shape, e.g., a normal, then we wouldn't always have the same expected change for a nice line.

# In the Real World

Of course, this was a stylized and silly example, but only a couple things had to go wrong.

First, we needed our chains to start too far away from the main region of the distribution. I forced it with manual initial values, but you could easily run into this with a weak prior.

Next, I needed the algorithm to slowly converge from the starting point. I forced it by using a less-sophisticated algorithm, basic HMC, with imperfect tuning. Poor tuning is certainly not unusual in the real world, so part of this could be a normal worry.

The main difference between this example and a real-world fit is that I don't use NUTS or other modern versions of MCMC. I don't know how hard it would be to construct such an example on the more complex algorithms, if it's even possible.
