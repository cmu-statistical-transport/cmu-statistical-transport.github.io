---
layout: default
title: Home
---

<section class="series-hero" aria-labelledby="series-title">
  <div class="hero-copy">
    <p class="eyebrow">Carnegie Mellon University</p>
    <h1 class="series-title" id="series-title">Statistical Transport <em>Talk Series</em></h1>
  </div>
  <div class="meeting-details">
    <p><strong>When</strong><br>Wednesdays at 1:00pm EST</p>
    <p><strong>Where</strong><br>Hybrid — DeGroot Hall<br>Statistics Department, CMU / Zoom</p>
  </div>
</section>

<section class="content-section about-section" aria-labelledby="about" markdown="1">
<h2 id="about">About</h2>
<div class="section-body" markdown="1">

We are a group of students and faculty at (mostly) the Department of Statistics and Data Science at CMU interested in discussing the role of transport maps in statistics and machine learning. A non-exhaustive list of topics we have been reviewing are: statistical theory (rates of convergence), trajectory inference, applications to causal inference and genomics.

</div>
</section>

<section class="content-section upcoming-talks-section" aria-labelledby="upcoming-talks" markdown="1">
<h2 id="upcoming-talks">Upcoming Talks</h2>
<div class="section-body schedule" role="region" aria-label="Upcoming talks schedule" tabindex="0" markdown="1">

| Date | Speaker | Affiliation | Title |
|------|---------|-------------|-------|
| Spring 2027 (date TBA) | Alex Kokot | University of Washington | TBA |

</div>
</section>

<section class="content-section past-talks-section" aria-labelledby="past-talks" markdown="1">
<h2 id="past-talks">Past Talks</h2>
<div class="section-body" markdown="1">

### 12/02/2026 - Nina Vesseron - CREST, ENSAE – Institut Polytechnique de Paris ###
**On the Wasserstein Geodesic Principal Component Analysis of probability measures**

Many modern datasets have a distributional structure: each sample is better described as a probability distribution than as a point in Euclidean space. In this context, an important problem is to identify the main modes of variation in such datasets, that is, to extend principal component analysis (PCA) to the setting in which each sample is itself a probability distribution. Drawing on Otto–Wasserstein geometry, we formulate this problem as geodesic PCA: we seek geodesic curves in the space of probability measures that best capture the variability of the dataset by minimizing the sum of squared Wasserstein distances between the data distributions and these curves. We propose two algorithms to solve this problem. We first address the case of a collection of Gaussian distributions and show how to lift the computations to the space of invertible linear maps. For the more general setting of absolutely continuous probability measures, we leverage a novel approach to parameterizing geodesics in Wasserstein space with neural networks. Finally, we compare geodesic PCA with an alternative method called tangent PCA, highlighting the differences between the two methods through illustrative examples, and present applications to real-world datasets.


### 11/18/2026 - Stephen Huan - Carnegie Mellon University ###
**Mitigating error propagation in chaotic dynamics via inference-time noising: a view from backward sampling**

Injecting noise at inference time is a popular heuristic for mitigating the amplification of errors in learned models of chaotic dynamics—yet quantifying the benefits in a principled manner remains poorly understood. We study this phenomenon in the tent map—a canonical chaotic dynamical system—and show that suitable noise injection converts small one-step prediction error into accurate predictions of the distributions of trajectories for arbitrarily long horizons. Precisely, we establish Wasserstein error bounds (under a normalized path metric) that are uniform in the forecast horizon and vanish as the prediction error decreases. In stark contrast, deterministic models can have uncontrolled Wasserstein error, even with arbitrarily small one-step prediction error.

Of independent interest is a backward sampling representation of the stationary trajectory law: although the forward dynamics amplify perturbations exponentially with time, the reverse process has a time-independent Lipschitz constant. This representation allows us to construct couplings which control the distributional bias introduced by noise. Together, our results provide a rigorous setting in which inference-time stochasticity enables reliable distributional forecasting despite chaotic sensitivity. Joint work with Qiuhong (Anna) Wei and Andrej Risteski.


### 11/11/2026 - Yoonhaeng Hur - Columbia ###
**Point Matching with Distance Profiles: Robustness, Clusters, and Extensions**

In many applications of matching, the point clouds to be matched are not merely unstructured sets of points but rather samples from distributions with an intrinsic cluster structure. In such cases, as individual points are often interchangeable within a coherent region, finding a robust region-to-region alignment is more desirable than establishing a precise point-to-point correspondence. We propose and study matching methods based on the notion of distance profiles, which was originally developed as a relaxation scheme to circumvent the computational difficulty of quadratic matching and the Gromov-Wasserstein (GW) distance. We first show that the statistical complexity of the distance profile procedure suffers from the curse of dimensionality in general; however, under the cluster structure, the number of clusters serves as the effective dimension, providing a fundamental insight into why this procedure can succeed in this setting. Building on this insight, we propose and analyze a modified matching procedure that can be used to robustly match points under a specific probabilistic setting. Next, we propose a novel approach for cluster-aware matching based on Laplacian Optimal Transport (LapOT). The key idea is to regularize the optimal transport problem with quadratic Laplacian terms constructed from similarity graphs of the point clouds, which encourages the optimal coupling to respect the cluster structure of both point sets. We also introduce Refined Simultaneous Clustering (RSC), a method that leverages the cluster-aware coupling obtained from LapOT to produce consistent partitions across the point sets, which can overcome the limitations of independent clustering and yield more stable and interpretable results. Lastly, we briefly introduce a higher-order extension of distance profiles and show that it forms a hierarchy converging to the GW distance. Based on joint work with Yuehaw Khoo, Nir Sharon, Gabriel Samberg, and Jinxin Wang.


### 11/04/2026 - Leigh Preimesburger - CMU ###
**Missing-data optimal transport with applications in cosmology and particle physics**

In this talk, we consider the problem of estimating the optimal transport (OT) map between two distributions when one of the distributions is only partially observed. We propose an iterative OT algorithm for this setting based on input convex neural networks and demonstrate that it recovers the true solution on simple synthetic examples.

Our original motivation was data-driven background modeling for di-Higgs production in the four-b-jet final state. There, the four-tag distribution is observed in the control region but not in the signal region, while an auxiliary three-tag distribution is observed in both. The goal is therefore to transport the three-tag distribution to the partially observed four-tag distribution, and to use the learned map to estimate the four-tag background in the signal region. On this problem, our method does not outperform the standard density-ratio approach. Because the transport map serves only as a means of estimating the background in that setting, this result led us to consider problems in which the transport map itself is the quantity of interest.

Cosmology provides one such problem. OT has recently been used to reconstruct the early universe by relating the approximately uniform initial distribution of matter to its late-time distribution. Observational limits, however, censor faint objects, leaving an unobserved component often referred to as “dust.”  Existing approaches typically assume a model for the dust distribution, making the resulting transport map sensitive to that assumption.We discuss how our missing-data OT framework can learn the map without imposing such an assumption. This is work in progress with Mikael Kuusela and other collaborators, and its application to the cosmological dust problem is ongoing.


### 10/28/2026 - Uriel Martinez Leon - NYU ###
**Wasserstein least squares: geometry, statistics, and algorithms**

We study Wasserstein least squares, a regression method with vector-valued covariates and distribution-valued responses. Unlike other approaches to distributional regression, it has a direct interpretation in terms of random variables, as a nonparametric analogue of the random-effects model.
Using a strategy of Lavenant (2024), we show that it is the canonical extension of Euclidean least squares to the space of probability distributions from the perspective of convex analysis. This yields multimarginal and dual formulations that extend the corresponding theory for Wasserstein barycenters. On the statistical side, we show that, surprisingly, estimation is possible at the parametric n^{-1/2} rate under the template deformation model. As a special case, this gives rates for Wasserstein barycenters that are an exponential improvement over those of Ahidar-Coutrix, Le Gouic and Paris (2020).


### 10/21/2026 - Soheun Yi - CMU ###
**Minimax Estimation of Velocity Fields from Snapshots and Trajectories**

Repeated snapshots of an evolving population reveal where its mass lies at each recorded time, but not how individual particles move in between. A velocity field supplies a local evolution rule describing how a particle would move between observation times. We study estimation of the tangent velocity field, the velocity of minimum kinetic energy compatible with the marginal curve. For the snapshot experiment, in which $N$ independent samples are observed at each of $M$ regularly spaced times, we establish the minimax estimation rate and construct an estimator attaining it by minimizing a quadratic criterion. We connect velocity estimation with optimal transport map estimation by showing that an estimator based on optimal transport maps between nearby marginals converges to the quadratic estimator as the time interval shrinks. We then derive the minimax rate for the trajectory experiment, in which the same $N$ particles are observed at all $M$ times along trajectories generated by the tangent velocity field. Neither experiment uniformly dominates the other across all allocations $(M, N)$, but under a common recorded-position budget $M N\asymp B$, optimal allocation yields a strictly faster rate for trajectory data. Finally, we give a practical implementation of the quadratic estimator using general finite-dimensional bases for a potential whose gradient gives the velocity, with tuning parameters selected by cross validation, and present numerical experiments.

### 10/07/2026 - Adam Jaffe - Columbia University ###
**Constrained Denoising, Empirical Bayes, and Optimal Transport**

In latent variables models, two important goals are denoising and deconvolution: denoising aims to estimate the latent variables, whereas deconvolution aims to estimate the distribution of the latent variables. As has been recognized in the literature over the last century, these two goals are fundamentally in tension, since denoising yields a poor estimate of the distribution of the latent variables due to shrinkage, and deconvolution yields a distribution-valued estimate that carries no unit-specific information.

In this paper, we provide a systematic study of denoisers, and empirical Bayes approximations thereof, which attain optimal denoising error subject to the constraint that the distribution of the denoised data matches, in some sense, the distribution of the latent variables. Our insight is that optimal transport allows practitioners to navigate the tension between denoising and deconvolution.

More precisely, we propose a modular methodology that combines any suitable unconstrained empirical Bayes denoiser (arising, e.g., via F-modeling, G-modeling, conjugate-parametric models) with any suitable information about the distribution of the latent variables (e.g., its moments, support, or an approximation of the entire distribution via deconvolution) into a single denoised data set. We prove explicit rates of convergence for our proposed methodologies, and we apply the resulting methods in applications in astronomy, baseball analytics, and marketing. Based on joint work with Nikolaos Ignatiadis and Bodhisattva Sen.

### 09/30/2026 - Elias Hess-Childs - CMU Department of Mathematical Sciences ###
**Radon--Wasserstein gradient flows for high-dimensional sampling**

Sampling from a probability measure known only through its unnormalized density is challenging, particularly in high dimensions. A prominent approach is to discretize gradient flows on the space of probability measures. Examples include Langevin Monte Carlo and Stein Variational Gradient Descent, which correspond to gradient flows of the Kullback--Leibler (KL) divergence under the Wasserstein and Stein geometries, respectively.

In this talk, I will present recent work introducing a formal geometry on the space of measures: the Radon--Wasserstein geometry. Defined through the Radon transform, this geometry gives rise to KL gradient flows whose velocities depend only on one-dimensional projections. These flows exhibit two key features: they admit accurate interacting-particle approximations in high dimensions, and their per-step computational cost scales linearly in both the number of particles and the dimension.

I will discuss theoretical results for these flows, including well-posedness and long-time convergence of the continuum equation, as well as numerical experiments illustrating their behavior and performance. Finally, I will describe extensions that yield affine-invariant algorithms.


### 09/23/2026 - Gonzalo Mena - CMU Stats & Data Science ###
**Statistical Rates for Entropic Optimal Transport in the Discrete to SubGaussian Regime**

We study statistical rates in entropic optimal transport in the semi-discrete regime where one measure has finite support and the other is subGaussian. Our main result establishes parametric convergence rates for the empirical dual potentials to their population counterparts, with no dimension dependence in the leading term. Our result relies on tailored strong concavity analysis of the semi-dual objective, coupled with specialized bounds for the semi-discrete potentials. As a consequence, we obtain fast rates for downstream quantities derived from the optimal coupling. Chiefly,  the empirical barycentric projection achieves a squared-error rate $n^{-1}$, matching the fully compact case and improving over the less favorable $n^{-1/2}$ rate known for fully subGaussian settings. Altogether, these results may indicate a lower complexity adaptation phenomenon whereby the statistical complexity of the barycentric projection is governed by the discrete measure. As an application, we analyze Sinkhorn-EM, an EM-type algorithm in which the M-step is replaced by an entropic optimal transport problem. In a well-specified and balanced two-component Gaussian mixture model, we prove $\sqrt{n}$-consistency of the empirical iterates to their population counterparts for any fixed number of iterations, matching classical EM rates. Simulations support the theory.


### 09/16/2026 - Sivaraman Balakrishnan - CMU Stats & Data Science ###
**The Fundamental Limits of Valid Transport Map Estimation**

I will discuss some simple upper and lower bounds on the sample complexity of estimating any valid map between a pair of distributions. I will then discuss some simple implications of these results.
 
### 09/09/2026 - Tristan Saidi - CMU Stats & Data Science ###
**Second-order Sinkhorn Geometry for Applications in Statistics and Machine Learning**

Entropic optimal transport (EOT) has been widely studied and adopted due to its computational advantages over unregularized optimal transport, as well as the fact that many entropically regularized quantities admit root-n estimation. Unlike unregularized optimal transport, however, EOT does not naturally come equipped with a Riemannian interpretation. In this talk, I will discuss recent work by Lavenant et al. (2026) that proposes a geometry on the space of probability measures which provides a quadratic approximation to the Sinkhorn divergence, a central object in EOT. This construction admits a Riemannian interpretation and offers a promising framework for developing procedures on the space of probability measures that both rely on an underlying Riemannian geometry and retain favorable statistical properties such as root-n estimability. If time permits, I will also discuss ongoing work with collaborators aimed at developing the geometric and statistical infrastructure surrounding this framework.

### 05/18/2026 -  Katy Craig - UCSB Math  ### 
**Denoising with a Wasserstein Loss**

A fundamental inverse problem in the experimental sciences is to recover an unknown distribution from measurements distorted by a known noise process. In many applications, including high energy particle physics, measurements are given by empirical measures on a high dimensional ground space, making classical binned methods, such as Richardson-Lucy deconvolution, computationally intractable. Motivated by these limitations, the present work studies an alternative formulation of the unfolding problem in which a Wasserstein loss quantifies the similarity between the measurements and the output of the noise model. We establish necessary and sufficient conditions for existence and uniqueness of optimizers and develop a provably convergent Sinkhorn algorithm to compute optimizers. Our algorithm requires only empirical observations of the noise model and measured data and scales with the size of the data, rather than the ambient dimension. Numerical experiments on one- and two-dimensional problems inspired by jet mass unfolding in particle physics demonstrate that the optimal transport approach offers robust, accurate performance compared to classical Richardson–Lucy deconvolution, particularly when binning artifacts are significant.

### 04/20/2026 - Florian Gunsilius - Emory University, Department of Economics ###
**Partial Identification with Schrödinger Bridges**

In many empirical settings, the available data and maintained assumptions do not suffice to point-identify parameters of interest. Partial identification addresses this by characterizing sets guaranteed to contain the true parameter value, often through linear programs that optimize over models compatible with the observed data. These programs can become intractable when the relevant variables are multivalued or even continuous - a "curse of cardinality.'' We phrase these linear programs as optimal transport problems on the path space of hypothetical responses. This insight makes it possible to regularize the problem with an entropy penalty, recasting it as a multi-marginal Schrödinger bridge. We show the latter can be solved efficiently and without sampling via the Sinkhorn algorithm, even when all variables are continuous. We establish convergence of the regularized value to the sharpest bound, derive consistency rates for a plug-in estimator, and obtain its asymptotic distribution. The framework provides the first tractable, non-simulation-based method for computing sharp bounds in nonparametric partial identification problems defined via linear programs. One example are instrumental variable models with continuous treatments and instruments - a setting that has been out of reach for existing approaches.



### 04/13/2026 -  Nicolas Garcia Trillos  - UW Madison, Department of Statistics ###
**Wasserstein-Cramér-Rao theory of unbiased estimation and tradeoffs between accuracy and robustness of estimators**

The quantity of interest in the classical Cramér-Rao theory of unbiased estimation (i.e., the Cramér-Rao lower bound, exact efficiency in exponential families, and asymptotic efficiency of maximum likelihood estimation) is the variance, which represents the instability of an estimator when its value is compared to the value for an independently sampled data set from the same distribution. In this talk, we will be interested in a quantity that represents the instability of an estimator when its value is compared to the value for an infinitesimal additive perturbation of the original data set; we refer to this as the “sensitivity” of an estimator. The resulting theory of sensitivity is based on the Wasserstein geometry in the same way that the classical theory of variance is based on the Fisher-Rao (equivalently, Hellinger) geometry. I’ll present a collection of results which are analogous to the classical case: a Wasserstein-Cramér-Rao lower bound for the sensitivity of any unbiased estimator, a characterization of models in which there exist unbiased estimators achieving the lower bound exactly, and a guarantee that Wasserstein projection estimators achieve the lower bound asymptotically. For both the classical and Wasserstein settings a strong geometric intuition guides the corresponding statistical theories. This same geometric perspective allows us to formulate and answer a natural and important question: how can we construct estimators that, at least asymptotically, balance between accuracy (variance) and robustness (sensitivity) optimally?

### 04/06/2026 -  Aram-Alexandre Pooladian  - Yale ###
**Blind denoising diffusion models and the blessings of dimensionality**
 We provide a mathematical theory for blind denoising diffusion models (BDDMs)---generative models based on denoisers where, crucially, the denoiser is not given the noise level in either the training or sampling stage. We show that when sampling via BDDMs, the noise level can be accurately estimated from a single noisy sample, provided that the intrinsic dimension of the data is sufficiently small compared to the ambient dimension. Consequently, we show that blind denoising diffusion models implicitly track a certain noise schedule along the diffusion, allowing us to justify their correctness as samplers. This joint work with Zahra Kadkhodaie, Sinho Chewi, and Eero Simoncelli (view on arXiv:2602.09639).




### 03/23/2026 -  Romain Lopez  - NYU, Courant Institute and Department of Biology ###
**Modeling Complex System Dynamics with Flow Matching Across Time and Conditions**

Modeling the dynamics of complex real-world systems from temporal snapshot data is crucial for understanding phenomena such as gene regulation, climate change, and financial market fluctuations. Researchers have recently proposed a few methods based either on the Schroedinger Bridge or Flow Matching to tackle this problem, but these approaches remain limited in their ability to effectively combine data from multiple time points and different experimental settings. This integration is essential in real-world scenarios where observations from certain combinations of time points and experimental conditions are missing, either because of experimental costs or sensory failure. To address this challenge, we propose a novel method named Multi-Marginal Flow Matching (MMFM). MMFM first constructs a flow using smooth spline-based interpolation across time points and conditions and regresses it with a neural network using the classifier-free guided Flow Matching framework. This framework allows for the sharing of contextual information about the dynamics across multiple trajectories. We demonstrate the effectiveness of our method on both synthetic and real-world datasets, including a recent single-cell genomics data set with around a hundred chemical perturbations across time points. Our results show that MMFM significantly outperforms existing methods at imputing data at missing time points. 

### 03/16/2026 -  Sanjit Dandapanthula - CMU ###
**Towards a theoretical understanding of reward hacking in guided diffusion models**
Diffusion and flow-based models have become the dominant paradigm for generative modeling. In many practical settings, through the Doob h-transform framework, additional guidance is employed at inference time to obtain samples which maximize a reward function. Despite the widespread use of reward guidance methods, it is known that they empirically suffer from reward hacking, where the guided model over-optimizes the reward function at the cost of previously learned structure. Still, the source of the reward hacking phenomenon remains poorly understood.

In this talk, we carefully analyze the effect of two approximations to the Doob h-transform which are commonly made for computational feasibility: non-memoryless noise schedules and plug-in estimation of the Doob h-function. We demonstrate that even in the simple setting of a Gaussian target under a quadratic reward, these approximations lead to significant reward hacking. Further, we prove that exponentially many particles are required in the plug-in approximation to resolve the reward hacking problem in the tails of the distribution. We then extend our results to Gaussian mixtures and propose a simple schedule for the reward scale to mitigate within-mode reward hacking. Finally, we validate our theoretical results with experiments.

This is a work in progress, done in collaboration with Nicholas Boffi.

### 03/09/2026 - JungHo Lee - Statistics and Data Science, CMU ###
**Transporting policies across networks via Gromov-Wasserstein optimal transport**
 We consider the problem of learning a treatment rule (policy) in a source population and deploying it in a different target population. This is challenging when the two populations differ substantially and units are connected within each population, since units are not directly comparable across networks and a policy’s welfare can depend on the network-wide treatment assignment pattern (interference). We discuss a potential approach based on Gromov-Wasserstein optimal transport for policy transfer in such settings. The key idea is to align the two populations using relational dissimilarities that (i) summarize interference-relevant structure, and (ii) provide the basis for constructing a Gromov-Wasserstein coupling between the source and target. This talk will mostly be informal.

### 02/23/2026 - Jiequn Han - Flatiron Institute ###
**Generative Modeling without Clean Data: Self-Consistent Transport under Black-Box Corruptions**

Generative modeling aims to learn an underlying data distribution from samples. In many scientific and engineering settings, however, clean samples are never observed; instead, data are available only after passing through a noisy, possibly nonlinear and ill-conditioned corruption channel. The challenge is therefore to learn a generative model for the clean distribution using only corrupted observations and access to the forward process.

In this talk, I introduce the Self-Consistent Stochastic Interpolant (SCSI), a transport-based framework that inverts such corruption channels at the level of distributions. The method iteratively refines a transport map so that, when composed with the forward model, it reproduces the observed corrupted distribution. This fixed-point formulation yields an efficient and flexible algorithm requiring only black-box evaluations of the forward operator. We establish convergence guarantees under suitable assumptions and demonstrate strong empirical performance on high-dimensional problems in imaging and scientific reconstruction.

Joint work with Chirag Modi, Eric Vanden-Eijnden, and Joan Bruna (arXiv:2512.10857).

---

### 02/16/2026 - Alberto Gonzalez Sanz - Columbia University, Statistics Department ###
**Quadratically Regularized Optimal Transport**

Optimal transport is well known to suffer from the curse of dimensionality: when marginals are approximated from data, empirical optimal transport converges exponentially slowly as the dimension increases. Entropically regularized optimal transport (EOT) avoids this issue and enjoys parametric sample complexity, but at the cost of producing dense couplings and numerical instability for small regularization parameters. Quadratically regularized optimal transport (QOT) offers a compelling alternative, yielding sparse and computationally stable solutions, yet is commonly believed to inherit the curse of dimensionality due to the lack of smoothness and strong concavity in its dual formulation.

In this talk, we show that this belief is false. We prove that QOT also achieves parametric sample complexity by establishing central limit theorems for its dual potentials, optimal couplings, and transport costs. Our approach relies on new regularity results for the support of the optimal QOT coupling, including Lipschitz properties of its sections, combined with VC-theoretic arguments to control statistical complexity. Along the way, we obtain gradient estimates of independent interest, notably C^{1,1} regularity of the population potentials.

---

### 02/02/2026 - Kyle Schindl - Iowa State, Statistics Department ###
**Distributional Discontinuity Design**

We introduce distributional discontinuity design, a framework for studying distributional causal effects for a scalar outcome at the boundary of a discontinuity in treatment assignment (a generalization of the regression discontinuity design). Our causal estimand is the Wasserstein distance between limiting conditional outcome distributions above and below the treatment discontinuity; a single scale-interpretable measure of distribution shift. We show that this weakly bounds the average treatment effect, where equality holds if and only if the treatment effect is purely additive. Moreover, we show that the Wasserstein distance can be decomposed into squared differences in $L$-moments, thereby quantifying the contribution from location, scale, skewness, etc. to the overall distributional distance. This decomposition provides a novel way of encoding the heterogeneity in the treatment effect.

Next, we extend this framework to distributional kink designs by evaluating the Wasserstein derivative at a deterministic policy kink; this describes the flow of probability mass through the kink. In both settings, we allow the treatment assignment to be either sharp or fuzzy. Notably, we derive new identification results for fuzzy kink designs. Finally, we apply our method on real data by re-analyzing several natural experiments to compare our distributional effects to traditional causal estimands.

---

### 11/20/2025 - Ernesto Araya - Ludwig-Maximilians-Universität München ###
**Matching correlated VAR time series**

We study the problem of aligning time series databases, where a multivariate time series is observed along with a perturbed and permuted version, and the goal is to recover the unknown matching between them. To model this, we introduce a probabilistic framework in which both series follow a correlated vector autoregressive (VAR) process jointly. This generalizes the classical problem of matching independent point clouds to the time series setting, with envisaged applications in privacy and sensor fusion. We derive the maximum likelihood estimator (MLE), leading to a quadratic optimization over permutations, and theoretically analyze an estimator based on linear assignment.

For the linear assignment approach, we establish recovery guarantees, identifying correlation thresholds that allow for perfect or partial recovery. We also explore convex relaxations of the MLE, including relaxations over the Birkhoff polytope, which allow the joint estimation of the hidden permutation and the autoregressive process parameters. To solve it, we propose an algorithm based on alternating optimization. Empirically, we find that the linear assignment method often matches or outperforms MLE relaxations, even when the latter have oracle access to the underlying VAR parameters, for recovering the matching. These findings highlight the theoretical and practical effectiveness of efficient algorithms for structured time series alignment.

---

### 10/23/2025 - Andres Riveros - Columbia University , Statistics Department ###
**Quadratically Regularized Optimal Transport**

In optimal transport, quadratic regularization (QOT) is an alternative to entropic regularization (EOT) when sparse couplings or small regularization parameters are desired. Here, quadratic regularization means that transport couplings are penalized by the squared L2 norm, or equivalently, the χ2 divergence. In this talk, I will present results from two papers (joint work with Alberto González-Sanz and Marcel Nutz) about the analytical properties of the QOT problem. One involves quantifying the behavior of the sparsity of the support as the regularization parameter shrinks, while the other provides an efficient algorithm to compute QOT that avoids some of the few drawbacks of the celebrated Sinkhorn algorithm.

---

### 10/06/2025 - Florian Gunsilius - Emory University, Department of Economics ###
**Optimal transport and difference in differences**

---

### 09/25/2025 - Sanjit Dandapanthula - CMU, Department of Statistics and Data Science ### 
**Gromov-Wasserstein distances between Gaussian distributions**

</div>
</section>

<section class="content-section members-section" aria-labelledby="members" markdown="1">
<h2 id="members">Members</h2>
<div class="section-body" markdown="1">

### Faculty
- Sivaraman Balakrishnan
- Florian Gunsilius
- Arun Kumar Kuchibhotla
- Mikael Kuusela
- Gonzalo Mena
- Dejan Slepcev
- Larry Wasserman

### Postdocs
- Andres Riveros

### Students
- Leigh Preimesberger
- Tristan Saidi
- Soheun Yi

</div>
</section>

<section class="content-section contact-section" aria-labelledby="contact" markdown="1">
<h2 id="contact">Contact</h2>
<div class="section-body" markdown="1">

If you want to participate, attend, or present your work, please contact the organizers:

**Gonzalo Mena**
Email: [gmena@andrew.cmu.edu](mailto:gmena@andrew.cmu.edu)
**Tristan Saidi**
Email: [tsaidi@andrew.cmu.edu](mailto:tsaidi@andrew.cmu.edu)
**Soheun Yi**
Email: [soheunyi@andrew.cmu.edu](mailto:tsaidi@andrew.cmu.edu)

</div>
</section>
