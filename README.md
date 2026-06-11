# Numerical Methods from Scratch

![Language](https://img.shields.io/badge/language-Python%203-blue.svg)
![Stack](https://img.shields.io/badge/stack-NumPy%20%7C%20Matplotlib-orange.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

Three Jupyter notebooks implementing the fundamentals of scientific computing from scratch: no SciPy, no black boxes, just NumPy, math and clean visualizations. Every algorithm is hand-written, verified against a reference implementation where one exists, and demonstrated on a problem where its behavior actually matters.

All notebooks are committed with their outputs, so every plot below and many more are viewable directly on GitHub without running anything.

![Gradient descent with momentum](assets/gradient_descent.gif)

## The notebooks

### [01 Interpolation](notebooks/01_interpolation.ipynb)

Piecewise linear interpolation, Lagrange polynomials, the Runge phenomenon and its two cures: Chebyshev nodes and natural cubic splines (with the tridiagonal system solved explicitly).

The centerpiece is a side by side demonstration of why "just use a higher degree polynomial" fails catastrophically on equidistant nodes, and how a cubic spline on the very same nodes is two orders of magnitude more accurate:

![Runge phenomenon](assets/interpolation_runge.png)

### [02 Fast Fourier Transform](notebooks/02_fft.ipynb)

The naive O(N²) DFT straight from the definition, a recursive radix-2 Cooley-Tukey FFT, and the inverse transform via the conjugation trick. Both are verified against `numpy.fft` to machine precision and benchmarked, making the O(N²) vs O(N log N) gap visible as two different slopes on a log-log plot.

Two applications close the notebook: recovering three sine frequencies buried in heavy noise, and denoising a signal by thresholding its spectrum.

![Spectrum analysis](assets/fft_spectrum.png)

### [03 Optimization](notebooks/03_optimization.ipynb)

Golden section search (linear convergence), Newton's method in 1D (quadratic convergence, with an error table where the correct digits visibly double each step), then the main event on the Rosenbrock banana valley: vanilla gradient descent vs momentum vs full Newton's method.

![Convergence comparison](assets/optimization_convergence.png)

The punchline: at identical per-step cost, momentum reaches machine precision where vanilla gradient descent is still at 1e-7, and Newton solves the whole problem in 6 iterations by paying for the Hessian.

## Why from scratch

Calling `scipy.interpolate.CubicSpline` is one line. Deriving the tridiagonal system for the spline's second derivatives, solving it, and watching it tame the Runge phenomenon teaches what that line actually does, what it costs, and when it breaks. The notebooks are written to be read: every method comes with the math in LaTeX, an implementation short enough to fit on one screen, and a plot showing its characteristic behavior.

These topics map directly to robotics practice: cubic splines generate joint trajectories, the FFT filters sensor and vibration data, and Newton-type optimizers run inside inverse kinematics, SLAM and model predictive control.

## Running locally

```bash
git clone https://github.com/<your-username>/numerical-methods-python.git
cd numerical-methods-python

pip install -r requirements.txt
jupyter lab
```

Then open any notebook in the `notebooks/` folder and run all cells. Total runtime is well under a minute; the FFT benchmark and the GIF rendering take a few seconds each.

## Project structure

```
numerical-methods-python/
├── notebooks/
│   ├── 01_interpolation.ipynb
│   ├── 02_fft.ipynb
│   └── 03_optimization.ipynb
├── assets/              # figures and animations exported by the notebooks
├── requirements.txt
└── README.md
```

## License

MIT, see [LICENSE](LICENSE).
