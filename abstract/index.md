---
title: 'Empygrad brings gradients to empymod: CSEM inversion with anisotropy within the SimPEG framework'
abstract: |
  Anisotropy can significantly impact electromagnetic (EM) responses and, in some mineral exploration settings, cannot be neglected. We demonstrate this through a synthetic EM inversion case using the newly updated SimPEG inversion framework. A key strength is its flexibility, which allows the integration of new forward solvers. We leverage this capability by coupling it with empymod and its recently implemented Jacobian functionality in empygrad.
---

## Introduction

Controlled-source electromagnetic (CSEM) methods are sensitive to electrically conductive targets at large depths. In many exploration settings, isotropic assumptions may be insufficient to explain observed data. We demonstrate that, for a conductive sulfide target located beneath an anisotropic graphitic schist overburden, neglecting anisotropy during inversion can lead to biased interpretations.

The open-source Python package empymod provides a flexible and efficient full-3D electromagnetic modeller for layered media with 1D vertical transverse isotropy (VTI) [@werthmuller2017tle]. While forward modelling capabilities have been available through empymod for nearly a decade, the corresponding analytical Jacobian has not previously been implemented. Previously, it was necessary to numerically approximate the Jacobian, a step that can become prohibitively expensive for voxel-based inversion. For VTI media, the computational burden effectively doubles.

To address this challenge, we implemented analytical Jacobians for both isotropic and anisotropic resistivity within the new open-source package empygrad, enabling efficient gradient-based inversion workflows with empymod. These developments are integrated into the new SimPEG inversion framework [@cockett2015], whose modular architecture allows users to incorporate custom forward solvers and sensitivity calculations. We demonstrate the resulting workflow using a synthetic CSEM example representative of critical mineral exploration scenarios involving anisotropic overburden and deep conductive targets.

Beyond the specific application presented here, this work highlights the benefits of modular, open-source software development within the electromagnetic community. We provide a flexible framework for future research and invite community input to help guide further development (visit <https://github.com/emsig/empygrad>).

## Method

The workflow to produce inversion code is as follows:

1. Implement a Simulation class in which the forward model and Jacobian can be plugged in directly.

2. Leverage the existing SimPEG framework to create an entire Inverse Problem, e.g.

   ```python
   # L2 inversion: phi_d + beta * phi_m, beta cooled to a chi-factor
   target.data_misfit = DataMisfit(d_obs, noise_std, sim)
   model_norm = TikhonovZero(sim.n_params, reference_model=m0)
   inversion = create_l2_inversion(
               data_misfit,
               model_norm,
               starting_beta=STARTING_BETA,
               initial_model=m0,
               minimizer=lbfgs_minimizer,
               max_iterations=MAX_ITERATIONS,)
   ```

3. It is possible to choose your own minimizer, e.g., `lbfgs_minimizer` wraps my preferred algorithm.

4. Hit run.

## Examples

To demonstrate the impact of anisotropy on CSEM inversion, we consider a geological scenario in greenstone belt environments. A strongly anisotropic graphitic schist unit overlies a conductive sulphide target at approximately 550 m depth. Such graphitic schists commonly exhibit significantly lower resistivity parallel to foliation than perpendicular to it, with horizontal and vertical resistivities of 20 Ω·m and 200 Ω·m, respectively (anisotropy coefficient λ ≈ 3.2). Beneath the schist, a highly conductive sulphide body is embedded within a resistive granitic basement. Although simplified, this model captures an exploration challenge: the electromagnetic response of the anisotropic overburden can dominate the measured signal and, when neglected during inversion, may produce spurious deep conductors or distort the recovered geometry and location of the true mineralized target. The resulting five-layer VTI earth model consists of a weathered surface layer, anisotropic graphitic schist, conductive sulphide target, and resistive basement beneath an air half-space.

Synthetic CSEM data were generated for a grounded horizontal electric dipole source. The source length was 1 km. The receiver array consisted of inline electric-field (Ex) measurements at offsets of 1, 2, 4, and 8 km from the source. Responses were computed for 50 logarithmically spaced frequencies between 0.1 and 100 Hz. This frequency range was chosen to span the characteristic diffusion lengths associated with the conductive graphitic schist.

The data comprises both the real and imaginary components of the inline electric field measured at all receiver locations and frequencies. With four receiver offsets and 50 frequencies, this results in a total of 400 data points. 2% noise was added to the synthetic data before inversion.

To evaluate the impact of anisotropy on model recovery, we perform two inversions of the same synthetic dataset using the SimPEG inversion framework. Both inversions use identical survey geometry, data uncertainties, optimization settings, and regularization. The only difference is the physical parameterization of the subsurface and the associated sensitivity calculations.

:::{figure} figures/seg-inversion-models.png
:label: fig-models
:alt: Two panels of resistivity versus depth, for horizontal and vertical resistivity, comparing the true model with inversions that ignore anisotropy (A) and that use a VTI parameterization (B).

The inversion models obtained for an isotropic and anisotropic parameterization.
:::

[](#fig-models) demonstrates the effect of accounting for anisotropy. The blue curve (case A) shows the obtained model without anisotropy, and cannot clearly recover the target. The data misfit is 225 (chi factor). The red curve (case B) represents the VTI case and fits the data.

## Conclusions

We presented an anisotropic CSEM inversion workflow that combines the forward modelling capabilities of empymod, newly implemented analytical Jacobians in empygrad, and the flexible inversion framework provided by SimPEG. Using a synthetic mineral exploration example consisting of an anisotropic graphitic schist overburden and a conductive sulphide target, we demonstrated that neglecting anisotropy can lead to substantial inversion artefacts, including conductive smearing and mischaracterization of the target. In contrast, inversion with a VTI parameterization successfully separates the effects of anisotropic overburden from those of the underlying mineralization, resulting in a more geologically consistent model.

Beyond this case study, the work illustrates how modular open-source developments can accelerate innovation in geophysical inversion and provides a foundation for future anisotropic imaging workflows within the geoscience community [@werthmuller2026modularity].
