# Landmark dynamics

L3 internship, 2018–2019. Given a few observations of a changing shape, how much can one infer about the deformation between observations, the random forces driving it, and their parameters?

The internship began with deterministic landmark registration. A Gaussian kernel maps landmark momenta to a smooth velocity field. Choosing the initial momenta determines the deformation. Later experiments introduced friction, restoring forces and random momentum increments, then attempted to infer the disturbances and model parameters from noisy positions.

1. [Landmark matching](landmark_matching.ipynb) develops Hamiltonian shooting and fits initial momenta to corresponding points on two curves.
2. [Adjoints, flow and potentials](adjoint_flow_and_potentials.ipynb) compares Euler, midpoint and Ralston integration, checks a backward gradient, and follows passive points under a restoring potential.
3. [Stochastic landmark dynamics](stochastic_landmark_dynamics.ipynb) varies friction and noise and measures the resulting spread in landmark positions.
4. [Estimation from sparse observations](estimation_from_sparse_observations.ipynb) describes the internship's latent-noise estimation attempts and tests parameter recovery in a one-landmark reduction.

These Python notebooks reconstruct experiments using synthetic curves. The sparse-observation problem for interacting landmarks remained unresolved during the internship. The one-landmark recovery test is a later experiment with an exact Gaussian likelihood.

Run each notebook independently with Python, NumPy, SciPy and Matplotlib.
