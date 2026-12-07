# HHL for the 2D Poisson equation, and Poisson-based image inpainting

Undergraduate thesis notebook (`HHL_poisson_inpainting.ipynb`). It solves the 2D Poisson equation with the Harrow-Hassidim-Lloyd (HHL) quantum algorithm on a finite-difference discretization, compares it with classical solvers, and reuses the same HHL solver to fill small square holes in grayscale images.

## What is in the notebook

1. **Poisson 2D system.** `build_poisson_2d` assembles `A` and `b` (5-point stencil, Dirichlet boundary). `poisson2d_spectrum_bounds` gives the exact closed-form `lambda_min` and `lambda_max` of `A`, so HHL never needs to diagonalize it ("blind" HHL).
2. **HHL circuit.** Pauli decomposition, Trotterized Hamiltonian simulation, QFT/QPE and the ancilla rotation, assembled by `build_hhl_blind`. `hhl_run` is the single entry point: `mode='shots'` (simulator or IBM hardware, post-selecting ancilla = 1) or `mode='statevector'` (exact, no shots). `draw_circuit` plots any circuit.
3. **Method comparison.** `comparison` runs the direct solver, Gauss-Seidel and HHL on one system and reports relative error (2-norm, global phase aligned) and time. The sweep over grids and clock qubits fills a results table (`hhl_results.csv`), and `plot_results` draws time vs size, error vs size and error vs clock qubits.
4. **Inpainting.** Random square holes are filled one by one by solving a small Laplace system per hole (`restore_holes`), with either `np.linalg.solve` or `hhl_solver`. Quality is measured only on the removed pixels (`hole_metrics`: MAE, PSNR, relative L2).

## Requirements

Python 3, `numpy`, `pandas`, `matplotlib`, `Pillow`, `qiskit`, `qiskit-aer`, `qiskit-ibm-runtime`. Hardware runs need an IBM Quantum account and a backend object (`backend_qpu`); set `RUN_HW = False` in the sweep cell to skip them.

## Running it

Run the notebook top to bottom. The sweep cell is the expensive one: each (grid, clock) pair runs once on the simulator and once on hardware, so there is one IBM job per row. For plots alone, load the saved table instead of rerunning:

```python
results = pd.read_csv("hhl_results.csv")
plot_results(results, baseline=noise_baseline)
```

## Things to keep in mind

- `N = (NX-1)(NY-1)` must be a power of 2 for HHL (`NX = 3, 5, 9, 17`). Inpainting holes give `N = hole^2` (36 for `hole=6`), so `hhl_solver` pads the matrix to the next power of 2.
- Measured HHL returns only magnitudes (`sqrt` of the proportions), so signs are not recovered. This is fine here because the solutions are positive.
- Hardware time (`t_hw`) is QPU execution time read from the job's execution spans. It excludes queue and transpile time, so it is not comparable with simulator times, which include both.
- `reps` and `order` (Trotter steps and order) default to 1 in `hhl_run`; keep them equal across experiments you want to compare.

## Use of AI

I used Claude (Anthropic) models as assistants during this project implementation, mainly for:

- **Debugging.** Finding and fixing errors in the code (circuit construction, spectrum bounds, result post-processing, plotting).
- **Understanding code and theory.** Explaining existing code and the ideas behind it (HHL, QPE, finite-difference discretization, spectrum bounds).

The design decisions, the experiments and the interpretation of the results are my own. Results are checked against classical solvers (direct and Gauss-Seidel) inside the notebook, not taken from the assistant's output.

## References

- Daribayev, B., Mukhanbet, A., et al. (2023). Implementation of the HHL algorithm for solving the Poisson equation on quantum simulators. *Applied Sciences*, 13(20), 11491. https://doi.org/10.3390/app132011491
- Möttönen, M., Vartiainen, J. J., Bergholm, V., & Salomaa, M. M. (2005). Transformation of quantum states using uniformly controlled rotations. *Quantum Information & Computation*, 5(6), 467. arXiv:quant-ph/0407010. https://doi.org/10.48550/arXiv.quant-ph/0407010
- Harrow, A. W., Hassidim, A., & Lloyd, S. (2009). Quantum algorithm for linear systems of equations. *Physical Review Letters*, 103, 150502.
- Pérez, P., Gangnet, M., & Blake, A. (2003). Poisson image editing. *ACM Transactions on Graphics*, 22(3), 313-318.
- Chan, T. F., & Shen, J. (2001). Mathematical models for local nontexture inpaintings. *SIAM Journal on Applied Mathematics*, 62(3), 1019-1043.
