# ULVZ Imaging

**How does an ultra-low velocity zone change a seismic wave reflected from the core–mantle boundary?**

A compressional wave that reflects from the core–mantle boundary and returns to the surface is called **PcP**. A thin layer of unusually low seismic velocities just above that boundary can alter the returning waveform. This project uses one-dimensional Earth models to study the imprint of such an **ultra-low velocity zone (ULVZ)** on PcP.

## Research question

Given a new ULVZ model, can we reconstruct the PcP waveform more accurately by predicting just the change relative to a reference Earth model? I compare three approaches using the same numerical simulation as the benchmark for each target model.

| Approach | How it reconstructs the PcP waveform |
| --- | --- |
| Predict the perturbation | Predict the waveform difference and add it to the reference trace. |
| Predict the full waveform | Predict the entire trace directly from the target model parameters. |
| Interpolate | Estimate the trace from simulations with similar model parameters. |

## How I measure the perturbation

1. **Simulate a pair of seismograms.** Use the [Preliminary Reference Earth Model (PREM)](https://doi.org/10.1016/0031-9201%2881%2990046-7) for the reference simulation and add an ultra-low velocity layer for the second simulation.
2. **Check the pairing.** Verify that the simulations use the same actual source depth, receiver location and sample times. Then extract the same PcP time window from both traces.
3. **Subtract the reference trace.** At each time sample, compute the difference between the ULVZ trace and the PREM trace.

```text
Δu(t) = u_ULVZ(t) − u_PREM(t)
```

The first approach predicts this difference, Δu(t). Adding the prediction back to the PREM trace gives a full waveform that can be compared directly with the other two estimates.

## Project status

This repository currently contains the research overview only. Source code, synthetic waveforms and experimental results have not yet been released.
