# WI2easy 2.0

Numerical curvature spectrum of warm inflation, in Fortran and in Mathematica.

WI2easy 2.0 solves the background and the coupled inflaton–radiation perturbations of warm inflation and gives:

- G(Q*) = P_R(numerical) / P_R(slow roll);
- the potential amplitude V0, normalized at every Q* on the **numerical** spectrum;
- n_s and dn_s/dln k, from a cubic fit of integrated modes;
- r, from an integrated tensor mode;
- the full P_R(k).

The perturbations are evolved deterministically through their covariance matrix (Fokker–Planck), in the uniform-curvature gauge. The noise matrix includes the energy-conserving correlation between the dissipative noise in the inflaton equation and in the radiation equation.

| folder | what it is | use it for |
|---|---|---|
| `fortran/` | Fortran 2008 + OpenMP program, with a graphical launcher (`python3 wi2easy.py`) | speed: G(Q) sweeps, parameter scans, users without Mathematica |
| `mathematica/` | Wolfram Language package with the same equations, options and output files | ease of use: notebooks, plots, single points, extending the equations |

The two implementations agree to better than 1e-6 in V0, G and n_s. The Fortran program is a few hundred times faster (see `USER_MANUAL.md`, sec. 8).

## Quick start

Fortran, from a terminal in `fortran/`:

```
make MODEL=models/quartic_T3.f90
./wi2easy namelists/quartic_T3_spectrum.nml     # one Q*: V0, G, ns, dns/dlnk, r, P_R(k)
./wi2easy namelists/quartic_T3_GQ.nml           # G(Q*) for 1e-9 <= Q* <= 4000
```

To use the launcher instead, run `python3 wi2easy.py` in `fortran/`. It needs Python 3.9 or newer and gfortran.

Mathematica, in `mathematica/`:

```
Get["WI2easy.wl"];
m = WIr3LoadModel["models/quartic_T3.wl"];
WIr3Run[m, 0.1, 60.]
```

## Test run

The folder `test_run/` has a complete run with its input, the expected output of both programs and a script that compares your output with it. Run it first, to check your installation.

## Documentation

- `paper_figures/`: scripts that reproduce the figures and tables of the paper.
- `USER_MANUAL.md`: installation, all run modes, namelist and options, output columns, adding a model, validation, troubleshooting.
- `SUMMARY.md`: list of features, options, file names, model interface and example outputs.
- `fortran/README.md` and `mathematica/README.md`: details of each implementation, the changes with respect to WI2easy v1.0, and the validation figures.

## Tested platforms

The code was tested on Linux (Ubuntu 24.04 and Linux Mint 22.3) with gfortran 13.3.0, Python 3.12 and Wolfram 14.3 and 15.0. The following were **not tested**: macOS, Windows, and the free Wolfram Engine.

## Reference

- G. S. Rodrigues, R. O. Ramos, WI2easy: warm inflation dynamics made easy, JCAP 09 (2025) 014 (version 1.0).
- Version 2.0: G. S. Rodrigues, R. O. Ramos, WI2easy 2.0: Mathematica and Fortran programs for the primordial spectrum of warm inflation, arXiv:XXXXX

## License

MIT license, as version 1.0. See the file `LICENSE`.
