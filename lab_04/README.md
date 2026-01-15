# Resolution with Unification (lab_04)

Small Python project that demonstrates resolution with unification over simple first-order-like clauses.

**Purpose**
- Represent logical terms, atoms and disjunctive clauses.
- Parse clause strings into an internal representation.
- Perform pairwise resolution with unification and produce resolvents.

**Requirements**
- Python 3.10 or newer (uses modern type hints).

**Repository structure**
- `items.py` — data model: `Term`, `Atom`, `Disjunct` classes and `copy`/`__repr__` helpers.
- `utils.py` — `create_disjunct(exp: str)` parses clause strings to `Disjunct` objects.
- `unification.py` — `Unification` class: clause-to-clause unification and resolvent construction.
- `main.py` — example knowledge base, main resolution loop and runner.
- `report/` — LaTeX report and listings (not required to run the example).

**Quick start**
Open PowerShell in the project folder and run:

```powershell
python -u "d:\bmstu-expert-systems\lab_04\main.py"
```

Or from the project directory:

```powershell
python -u main.py
```

This prints the knowledge base, then shows step-by-step unification and the final resolvent.

**How it works (high level)**
- `utils.create_disjunct` accepts strings like `"~P1(A, B, C)"` or
  `"P2(x1, y1)| P5(z1) | ~P6(w1)"` and builds a `Disjunct` containing `Atom`s and `Term`s.
- `items.Term` distinguishes constants vs variables by the first character's capitalization (uppercase→constant).
- `Unification.unificateDisjunct(left, right)` tries to find complementary atoms between two clauses, unify them, remove the complementary pair, apply substitutions to remaining atoms, and return the resolvent plus the substitutions made.
- `main.resolve` repeatedly unifies the current resolving clause against the knowledge base until no more unifications are possible or a maximum iteration count is reached.

**Example knowledge base (in `main.py`)**
```
 P2(x1, y1)|  P5(z1) | ~P6(w1)
 P3(C)     | ~P4(z2) |  P1(x2, y2, z2)
~P2(A, B)  |  P5(x3) |  P6(y3)
 P4(x4)    | ~P3(x4)
```
Starting with `~P1(A, B, C)` the script will attempt to resolve/unify repeatedly and print intermediate steps.

**Limitations / Known issues**
- Variables are not standardized-apart between clauses. If two clauses use the same variable names but mean different variables, the algorithm may behave incorrectly.
- No occurs-check is implemented — substitutions that would create cycles are not prevented.
- Substitution map is not fully normalized/transitively collapsed; chained substitutions may not be fully resolved.
- `create_disjunct` assumes a simple well-formed input (each atom has parentheses and argument list). It does not handle zero-arity predicates or nested terms.
- Parsing uses `term[0].capitalize() == term[0]` to detect constants vs variables — a clearer approach is `term[0].isupper()`.

**Suggested improvements**
- Standardize variables in the second clause (rename variables to unique names) before unification.
- Implement occurs-check and substitution normalization.
- Improve parser robustness (regex-based or use a small grammar parser) and support zero-arity predicates.
- Add unit tests and a small CLI or library wrapper to run as a module with quiet/logging modes.

**Contact / next steps**
If you'd like, I can:
- Implement variable standardization and/or occurs-check.
- Harden `create_disjunct` parsing.
- Add a quiet mode (no prints) and unit tests demonstrating correctness.

---
Generated on 2025-11-21
