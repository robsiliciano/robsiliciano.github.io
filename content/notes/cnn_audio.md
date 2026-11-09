+++
title = "Why CNNs Work Well for Audio Processing"
date = 2026-11-08
description = "If you're detecting a sound in audio clips, you'll probably want some convolution in your neural network. So I wondered \"why can't a basic neural network do the job?\" This note digs into the answer with some synthetic audio samples, handmade to get at the convolutional advantage."
[extra]
latex = true
+++

Let's say we want to detect something in a fixed audio clip. Maybe you're trying to identify a certain animal or building a wake word detector. The typical path has you reach for a convolutional neural network over a more traditional neural network that just stacks linear layers and an activation function. 

I think the best way to understand _why_ convolution is the way to go is with a stylized example that you can play with. Real world audio files are just too complex for this. Let's make some simple signals that we can reason about, then see how different models react. 

# Synthetic Samples

To train, let's make some synthetic samples of audio files. Some with a certain signal that we'd like to identify, and some with random noise.

We'll start with one second at 1 kHz.

```py
Hz = 1_000
sample = torch.zeros(Hz)
```

For nice reproducibility, let's use a PyTorch RNG.

```py
generator = torch.Generator()
generator.manual_seed(1)
```

## Positives

We get to make up the sound to identify, so let's pick a brief burst at 120 Hz. The sound can happen anywhere within the audio sample and at varying volumes.

```py
volume = torch.rand(1, generator=generator) * 0.4 + 0.4
freq = 120
cycles = 15
length = min(int(cycles * Hz / freq), sample.shape[0])
offset = torch.randint(
    0, sample.shape[0] - length, [1], generator=generator
).item()

sample[offset : offset + length] += (
    volume
    * 2**0.5
    * torch.sin(2 * torch.pi * freq / Hz * torch.arange(length))
)
```

Note that we're scaling up the volume by \\( \sqrt{2} \\). I'll come back to that once we make the negative samples.

## Background Noise

No audio sample data would be complete without some background noise. We'll do two types: random Gaussian noise and a couple of low-frequency waves.

```py
volume = torch.rand(1, generator=generator) * 0.2
sample += volume * torch.randn(sample.shape, generator=generator)

time = torch.arange(Hz) / Hz
for _ in range(2):
    volume = torch.rand(1, generator=generator) * 0.1
    offset = torch.rand(1, generator=generator) * 2 * torch.pi
    freq = torch.rand(1, generator=generator) * 25 + 5
    sample += volume * torch.sin(2 * torch.pi * freq * time + offset)
```

Note the volume here ranges from zero to 0.4, while the audio sample we want to identify ranges from 0.4 to 0.8, before the \\( \sqrt{2} \\) scaling. The background noise isn't drowning out the signal here, so it's not too challenging. However, we could exceed the range [-1, 1], which is fine for a model but would not be a "real" audio signal. We can deal with that with a quick clamp at the end.

```py
sample = sample.clamp(-1, 1)
```

## Negatives

For the negatives, we still want some level of noise. Otherwise, the positive audio samples are louder than the negatives, so identification comes down to the volume.

Let's reuse the same distribution for `offset` and `volume` from the positives (but different draws) to get data that looks similar but lacks the core pattern.

```py
sample[offset : offset + length] += volume * torch.randn(
    length,
    generator=generator,
)
```

## The Square Root of Two

Now let's get back to that \\( \sqrt{2} \\). Remember the goal of the negatives was to make sure the volume was broadly consistent with the positive clips.

For an audio interpretation, we'll use energy (or rather, the square root of it). For the normal noise, the energy is proportional to the volume. For noise of length \\( s \\) with volume \\( v \\), the expected energy is:

{% <katex> %}
  \sqrt{s \int (v x)^2 \; d\Phi(x)} = v \sqrt{s}
{% </katex> %}

We need the positive signal to match. However, it's off by a factor of \\( \sqrt{2} \\):

{% <katex> %}
  \sqrt{\int_0^s v^2 \sin(2 \pi f x)^2 \; dx} = \frac{v \sqrt{s}}{\sqrt{2}}
{% </katex> %}

Why? The trick here is to use the [half-angle formula](https://mathworld.wolfram.com/Half-AngleFormulas.html) for sine (a straightforward derivation from Euler's formula).

{% <katex> %}
  \int_0^s v^2 \sin(2 \pi f x)^2 \; dx = \int_0^s v^2 \frac{1 - \cos(4 \pi f x)}{2} \; dx = \frac{v^2 s}{2}
{% </katex> %}

That's why we have to scale up the positive sample volume: now there's no volume difference between positive and negative samples. The model has to recognize the shape of the signal to tell.

## Training Data

We'll want a training set (`X_train`, `y_train`) and a testing set (`X_test`, `y_test`) to separate memorization, where the model does well on the training set only, from learning, where the model can generalize to the never-seen test data.

To start, let's take about 100 samples for training. (We'll get back to that number later.)

# A Simple Neural Network

Let's try a basic neural network first.

```py
model = nn.Sequential(
    nn.Linear(X_train.shape[1], 128),
    nn.ReLU(),
    nn.Linear(128, 1),
)
```

We can then run a basic training loop. Note the model is predicting the log odds, not the probability itself. 

```py
opt = torch.optim.Adam(model.parameters(), lr=0.01)
for step in range(1_000):
    opt.zero_grad()
    pred = model(X_train)
    loss = nn.functional.binary_cross_entropy_with_logits(pred, y_train)
    loss.backward()
    opt.step()
```

Running this should get the training loss super low, about `1e-10`, with 100% accuracy. Nice!

However, run this on the _test_ dataset and instead the loss will be huge. In my run, I get a loss above `1` and just around 50% accuracy, which is what you'd get by randomly guessing.

These losses and accuracies tell a story of memorization: the model has memorized the exact samples in the dataset, but not the actual pattern we built in. When we move to the test data, there are none of the memorized samples, so the model's memorization is useless. The pattern is still there, but it's of no use to the model, which didn't learn anything.

You may have noticed that I left out any early stopping from this training loop. If you log the loss throughout, you can see that it wouldn't help much at all: the training is all overfitting, no actual transferable learning.

## Memorization

My favorite way to see that a model is memorizing is by feeding it arbitrary labels. A model that picks up the pattern will get confused and do worse when the labels don't match a pattern, while a model that memorizes will have no problem memorizing any arbitrary labels.

Before training, permute the labels.

```py
perm = torch.randperm(y_train.shape[0], generator=generator)
y_train = y_train[perm]
```

When I run the neural network here, I get exactly the same thing: 100% accuracy on the training data, but only about 50% accuracy on the held-out testing data. Memorization.

# Convolution

Alright, now let's get to the model that's supposed to handle this better.

We'll use a [1D convolutional layer](https://docs.pytorch.org/docs/stable/generated/torch.nn.Conv1d.html) instead of the linear layer in the first model.

`Conv1d` operates on a 3D tensor, but we have 2D tensors for our data. To adjust, we'll add the `Unflatten` and `Flatten`, which are just the module form of `unsqueeze` and `squeeze` or `reshape` for tensors.

```py
model = nn.Sequential(
    nn.Unflatten(1, (1, Hz)),
    nn.Conv1d(1, 1, kernel_size=25),
    nn.ReLU(),
    nn.AdaptiveMaxPool1d(1),
    nn.Flatten(),
    nn.Linear(1, 1),
)
```

When I swap out the model, the accuracy for both the training and test datasets goes to almost 100% with low losses. On my data, the losses were on the order of magnitude of 0.1, far higher than the perfectly memorized losses shown above. The model has clearly learned the signal we wanted to identify here!

The permutation destroys this performance. Memorization is just not possible here in a model that has only 28 parameters.

# Data Starvation

As a last note, we only gave 100 training samples, so memorization was possible in the neural network.

Let's try cranking that training data up, say to 5,000 samples. The basic model is going to do fairly well now! On my samples, I see accuracies close to 100% that generalize to the unseen test data.

This fit shouldn't be surprising, since the neural network has the parameters to detect the signal. The frequency is a fixed 120 Hz, so projecting it onto waves of that frequency in the first layer can get a good guess at what's happening.

In this stylized example, we just need to detect 15 cycles of a 120 Hz wave. We can use a baby version of a Fourier transform to take our sine wave with frequency \\( f \\) and offset \\( \phi \\) and make two fixed waves.

{% <katex> %}
\sin(2 \pi f x + \phi) = \cos(\phi) \sin(2 \pi f x) + \sin(\phi) \cos(2 \pi f x)
{% </katex> %}

So if the burst occurs on some interval \\( [a, a + 15 / f] \\), then we can take the dot product of the sine wave at 120 Hz with our signal. The cosine part drops out since it's orthogonal to the sine wave!

{% <katex> %}
\begin{align*}
    &\int_a^{a + 15 / f} \sin(2 \pi f x + \phi) \sin(2 \pi f x) \; dx \\
    &=\int_a^{a + 15 / f} \left( \cos(\phi) \sin(2 \pi f x) + \sin(\phi) \cos(2 \pi f x) \right) \sin(2 \pi f x) \; dx \\
    &= \int_a^{a + 15 / f} \cos(\phi) \sin(2 \pi f x)^2 \; dx \\
    &= \cos(\phi) \frac{15}{2 f}
\end{align*}
{% </katex> %}

Similarly, the dot product with the cosine is \\( \sin(\phi) 15 / 2 f \\).

In contrast, the expected dot product of either wave with the Gaussian noise is zero (disclaimer: the expected value may not be realized in practice). We can get a reasonable identification of the signal by looking at the dot product with just two series. The Gaussian noise will rarely hit so high.

We can implement this in the neural network as follows:

```py
sine_wave = torch.sin(2 * torch.pi * freq * time)
cosine_wave = torch.cos(2 * torch.pi * freq * time)

with torch.no_grad():
    model[0].weight.zero_()
    model[0].weight[0].copy_(sine_wave)
    model[0].weight[1].copy_(cosine_wave)
    model[0].weight[2].copy_(-sine_wave)
    model[0].weight[3].copy_(-cosine_wave)
    model[0].bias.zero_()
    model[2].weight.fill_(1)
    model[2].bias.fill_(-25.0)
```

Note that there's actually _four_ waves here, not the two we talked about. We have a one-sided threshold from the ReLU, so we really want the absolute value of the dot products. We can get this by having both the regular and negative sine wave. Only one of the two will give a positive value, and the other will be zeroed out. Sum them, and we get the absolute value.

All together, we end up with an output layer value of:

{% <katex> %}
\left( \vert \cos(\phi) \vert + \vert \sin(\phi) \vert \right) \frac{15}{2 f}
{% </katex> %}

We just need to pick the right bias for the last layer, so that positive samples give positive log odds, while the negative samples give negative log odds. Minus twenty five will about do it.

Run this hand-crafted model, no training, and you should see perfect accuracy on both train and test!

# Why Convolution

At this point, both models can work, producing high accuracy on unseen samples. Convolution is not strictly necessary, provided you can throw enough parameters at the problem. Oh, you also need significantly more data to stop all those parameters from just memorizing your training set.

Of course, this was a stylized example. If we poke at the model's simplifications, we break the basic model's performance. However, more parameters and more data will get us back to the same place.

The simple neural network can be something useful, but it needs a lot of parameters and even more data. Maybe some other tricks like dropout. However, the CNN is able to handle more complex audio tasks without much more data or parameters by having the structure that better matches the problem space.
