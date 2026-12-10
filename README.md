# Jupyter Notebooks

Browser-ready JupyterLite notebooks and starter templates for symbolic math (SymPy) and Python experimentation.

## Quick Setup (JupyterLite / Pyodide)

Run this in the first cell of any fresh notebook to initialize SymPy as a Computer Algebra System:

```python
%pip install -q sympy
import sympy as sp
sp.init_printing()
x, y, z, t = sp.symbols('x y z t')
