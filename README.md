<h1>MoWa: Text-to-Image Synthesis via Momentum-Guided Wasserstein Geometry</h1>
<div>
<img src="Figure\fig1.jpg" alt="fig1"  />

# The core innovation points of the paper

1. We propose an OT-based attention alignment loss, which treats cross-attention as a probability distribution and computes the Wasserstein transport cost between the attention map and the target layout via the regularized Sinkhorn algorithm. This approach systematically addresses the spatial alignment challenge in training-free scenarios from a global geometric perspective.

2. We design a momentum-based latent update strategy for diffusion inference. This strategy significantly improves the stability and convergence efficiency of inverse optimization, effectively mitigating the oscillations and image degradation commonly encountered in traditional training-free methods.

3. Extensive qualitative and quantitative experiments demonstrate that MoWa outperforms various state-of-the-art methods in terms of object localization accuracy, attribute binding consistency, and the quality of complex scene generation. Our method remarkably enhances the spatial controllability and semantic fidelity of T2I generation without retraining the base model.

# TODO List
- [x] Figure of results
- [ ] Code and datasets
- [ ] Release Code
- [ ] Inference code and checkpoint



# Core Module Description

<img src="Figure\fig3.jpg" alt="fig2"  />

Driven by the Sinkhorn algorithm, the optimization process dynamically sharpens the geometric boundaries throughout the denoising steps. The visualized transport plans rigorously enforce the directional predicate, progressively restricting the feasible region for the apple to the left hemisphere while anchoring the dog to the right. This demonstrates how the Wasserstein cost effectively steers the probability mass into the geometrically valid subspaces defined by the text prompt.





# Result

<img src="Figure\fig6.jpg" alt="fig3"  />

Qualitative comparison on GenEval. The results demonstrate that our method can effectively handle diverse tasks via spatial transport optimization.





<img src="Figure\fig7.jpg" alt="fig3"  />

Qualitative comparison on the CoCo dataset. Results show that our method delivering higher visual quality and structural consistency compared with sota baselines.
