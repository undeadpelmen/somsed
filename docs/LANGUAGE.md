# Somsed Language Specification

| | |
|---|---|
| **File** | `docs/LANGUAGE.md` |
| **Status** | Draft v1, pre-implementation |
| **Date** | 2026-11-27 |
| **Goal** | Desmos-like input UX over a numerically evaluated, real-valued language |
| **Companion** | `docs/CONCEPT.md`, `docs/SCENE_IR.md` |

Phase tags: `[MVP]` = Phases 0–4, `[P5]` = numeric analysis/regression,
`[P6]` = parametric/polar/implicit/geometry, `[Later]` = post-1.0 or research.
The surface grammar is designed for the full target language; the MVP evaluator
implements only `[MVP]` nodes. Later nodes parse but emit an `unsupported-feature`
diagnostic until their phase lands. This keeps the grammar stable.

---

## 1. Compatibility policy

Target: match the observable input conventions of the Desmos graphing calculator.

- The **2D math editor is authoritative**. Fractions, radicals, superscripts,
  subscripts, integrals and sums are structured nodes with visible boundaries.
  Ambiguity is resolved by what the user sees, not by hidden text rules.
- **Linear text is a fallback / import path.** Its rules are pinned in §6 and locked
  by tests. It is not promised to be keystroke-identical to Desmos in ambiguous
  fraction cases; the editor experience is the parity target.
- Every intentional divergence from Desmos is recorded in §16.
- Compatibility is verified by a corpus (§15), not by assumption.

---

## 2. Input model

### 2.1 Primary: structured math editor `[MVP]`

A MathQuill-style 2D field. The AST is built from structured nodes, not from a raw
string. Linear shortcuts create nodes:

| Typing | Result |
|---|---|
| `1/2` | fraction node `1 / 2` |
| `x^2` | superscript node |
| `x_1` | subscript node |
| `sqrt` | radical node |
| `pi`, `theta`, `infinity` | `π`, `θ`, `∞` glyphs |
| `<=`, `>=` | `≤`, `≥` |
| `...` | `…` (list range) |
| `|x|` | absolute-value bars |
| `sin`, `cos`, `ln`, … | function name + auto-parentheses |

Cursor semantics: `/` puts the cursor in the denominator; the user exits with the
right arrow. The fraction bar visually delimits numerator and denominator. This is
the Desmos-like behavior Somsed replicates.

### 2.2 Secondary: linear text / LaTeX import `[MVP]`

- Linear text is parsed by the rules in §6.
- A restricted LaTeX subset is accepted for import/export (fractions, radicals,
  super/subscripts, Greek letters, integrals/sums). Full LaTeX is not a goal.
- Canonical export is LaTeX; canonical internal form is the AST.

---

## 3. Evaluation model

- Real-valued `f64`. No complex numbers. `[MVP]`
- `NaN`, `±Inf`, domain errors → undefined at that sample → render gap. `[MVP]`
- Angle mode: radians by default; degrees is a document setting. `[MVP]`
- Lists are first-class values. `[MVP]`
- Points are pairs `(x, y)`. `[MVP]`
- All numeric results are approximations; display snapping is a UI affordance. `[MVP]`
- Symbolic evaluation is Track A only and never required by this language. `[Later]`

---

## 4. Lexical structure

### 4.1 Numbers `[MVP]`

- Decimal integers and reals: `42`, `3.14`, `.5`, `2.`.
- No `e` scientific notation in linear input (`e` is Euler's constant).
  Use `2*10^8` or the editor's `×10^n` template.
- Underscores are subscripts, not digit separators.

### 4.2 Identifiers `[MVP]`

- Base name: a single Latin letter (`a`–`z`, `A`–`Z`, case-sensitive) or a named
  Greek letter (`alpha`, `beta`, `theta`, `phi`, …).
- Optional subscript: `_` followed by digits (`x_1`, `a_{12}`). Letter subscripts
  are `[Later]`.
- Multi-letter sequences are **not** identifiers by default; they split into
  implicit products unless they match a reserved name (§4.4).
  `xy` → `x * y`; `sin` → function.

### 4.3 Reserved coordinate symbols `[MVP]`

- `x`, `y` are Cartesian graph variables and cannot be assigned.
- `r`, `theta` are bound by polar forms; `t` is bound by parametric forms.
  Outside those forms they behave as ordinary identifiers.

### 4.4 Reserved names `[MVP]`

Constants: `pi`, `e`, `tau` (`tau` optional), `infinity` (`[P5]` for bounds).
Functions: see §8. Reserved names cannot be redefined.

### 4.5 Operators and delimiters

| Token | Meaning | Phase |
|---|---|---|
| `+ - * / ^` | arithmetic | MVP |
| `!` | factorial postfix | MVP |
| `= < <= > >=` | relations | MVP (`=` explicit), P6 (general) |
| `~` | regression fit | P5 |
| `->` | action assignment | Later |
| `:` | piecewise branch separator | MVP |
| `,` | argument / list / condition separator | MVP |
| `...` | list range | MVP |
| `( )` | grouping, calls, points | MVP |
| `[ ]` | lists, indexing | MVP (indexing P5) |
| `{ }` | restrictions, piecewise | MVP |
| `| |` | absolute value | MVP |

---

## 5. Statement kinds and `=` dispatch

Each expression line is one statement. `=` is **not** mutable assignment; its
meaning is dispatched by the shape of the left-hand side.

| LHS shape | Kind | Example | Phase |
|---|---|---|---|
| bare identifier (not `x`/`y`) | constant definition | `a = 5` | MVP |
| function pattern `f(x)` | function definition | `f(x) = x^2` | MVP |
| `y = f(x)` | explicit Cartesian relation | `y = x^2` | MVP |
| `x = f(y)` | explicit inverse relation | `x = y^2` | P6 |
| other relation | implicit relation | `x^2 + y^2 = 25` | P6 |
| inequality | region | `y > x^2` | P6 |
| `r = f(theta)` | polar curve | `r = cos(theta)` | P6 |
| `(f(t), g(t))` | parametric curve | `(cos t, sin t)` | P6 |
| `lhs ~ rhs` | regression | `y_1 ~ m x_1 + b` | P5 |
| point literal `(a, b)` | plotted point | `(1, 2)` | MVP |
| bare expression | evaluated / plotted if plottable | `2 + 2`, `f(3)` | MVP |

Non-expression lines: table, note, folder. These are document constructs, not
language statements, but they share the expression list UX. `[MVP]`

Redefinition rules:

- Duplicate definitions of the same name → error on all involved lines. `[MVP]`
- Cycles (`a = b`, `b = a`) → SCC detection in the dependency graph → error on all
  involved lines. `[MVP]`
- A constant definition's RHS may reference only previously defined constants,
  lists, and function calls evaluated at constants. Free `x`/`y` in a constant RHS
  is a diagnostic. `[MVP]`

---

## 6. Precedence and implicit multiplication

### 6.1 Precedence (high → low) `[MVP]`

1. Postfix: factorial `!`, indexing `[i]`
2. Function application, super/subscripts (structural)
3. Exponent `^` (right-associative)
4. Unary `-`, `+`
5. Implicit multiplication, explicit `*`, `/` (left-associative, same level)
6. `+`, `-`
7. Comparisons `= < <= > >= ~`
8. Piecewise `:` and restriction attachment

Consequences pinned by tests:

- `-x^2 = -(x^2)`; `(-x)^2` is explicit.
- `2^3^2 = 2^(3^2)`.
- `2x^2 = 2 * (x^2)`.
- `1/2x = (1/2) * x` (linear fallback rule; see §6.3).
- `x y = x * y`.

### 6.2 Implicit multiplication insertion `[MVP]`

Insert `*` between adjacent operands when the left token is a number, identifier,
`)`, `]`, `}`, `!`, or closing `|`, and the right token is a number, identifier,
`(`, `[`, `{`, opening `|`, or a function name. Exceptions:

- Function name followed by `(` is application, not multiplication.
- Subscript/superscript attachment is structural, not multiplication.
- `sin x` shorthand: a function may apply to a single following atom
  (`sin x` → `sin(x)`); multi-argument or compound arguments require parentheses.
  The editor auto-inserts parentheses, so this shorthand is mainly an import path.

### 6.3 Fraction ambiguity note

In the 2D editor the fraction bar is explicit, so `1/2x` does not arise as an
ambiguous string: the user sees whether `x` is inside the denominator. The linear
fallback rule in §6.1 is pinned for import/tests only. If Desmos verification
(§16) shows a different observable convention, the editor behavior wins and the
linear rule is revisited before v1.0.

---

## 7. Variables, functions, sliders

### 7.1 Constant definitions `[MVP]`

`a = 5`, `L = [1, 2, 3]`, `c = f(2)`. The value lives in the core environment.
Slider bounds/step are document metadata, not language syntax.

### 7.2 Function definitions `[MVP]`

`f(x) = x^2`, `g_1(t) = sin(t)`. Parameters are locally bound; the body may
reference constants and other functions. Recursive function definitions are a
diagnostic in MVP. `[Later]` for guarded recursion.

### 7.3 Sliders `[MVP]`

When a line references an undefined identifier, the editor offers a slider.
Accepting creates a constant definition line. Default range `[-10, 10]`,
continuous step; bounds/step editable in the UI. Dragging updates the core
environment and invalidates only dependents.

---

## 8. Built-in constants and functions

### 8.1 Constants `[MVP]`

`pi` (π), `e` (Euler), `tau` (2π, optional). `infinity` (∞) `[P5]` for integral
bounds and limits; not a list element.

### 8.2 Core functions `[MVP]`

| Group | Names |
|---|---|
| Power / root | `sqrt`, `exp`, `ln`, `log` (base 10), `log_b` (subscript base) |
| Trig | `sin`, `cos`, `tan`, `sec`, `csc`, `cot` |
| Inverse trig | `arcsin`, `arccos`, `arctan` |
| Hyperbolic | `sinh`, `cosh`, `tanh` |
| Rounding / sign | `floor`, `ceil`, `round`, `sign`, `abs` |
| Integer | `mod`, `gcd`, `lcm`, `factorial`, `nCr`, `nPr` |
| Variadic | `min`, `max` |

Trig respects the document angle mode. `log_b(x)` uses a subscript base.

### 8.3 List / aggregate functions `[MVP]`

`length`, `total`, `mean`, `median`, `sort`, `unique`, `join`.
`[P5]`: `stddev`, `var`, `quantile`, `quartile`, `cov`, `corr`, `slice`, `random`,
`shuffle`.

### 8.4 Calculus / aggregate templates `[P5]`

`f'(x)`, `f''(x)`, `d/dx(expr)`, `∫_a^b expr dx`, `∑_{i=a}^b expr`,
`∏_{i=a}^b expr`. Numeric evaluation only in the main path.

### 8.5 Distributions / advanced stats `[Later]`

`normaldist`, `tdist`, `binomialdist`, `poissondist`, `uniformdist`, `cdf`, `pdf`.
Reserved in the grammar; not implemented before the stats track.

---

## 9. Lists and tables

### 9.1 List literals `[MVP]`

- Explicit: `[1, 2, 3]`.
- Range: `[1 ... 10]` (step 1; descending if start > end).
- Stepped range: `[1, 3 ... 10]` (step inferred from first two elements).
- Elements may be expressions; points may be elements: `[(0,0), (1,1)]`.

### 9.2 List semantics `[MVP]`

- Arithmetic and built-in functions apply elementwise.
- Scalar broadcasts over a list.
- List–list operations require equal length; mismatch is a shape diagnostic.
- Aggregates reduce a list to a scalar.
- Indexing `L[i]` is 1-based. `[P5]`; slices `L[i...j]` `[P5]`.

### 9.3 Tables `[MVP]`

A table is a document construct with column headers that are identifiers
(`x_1`, `y_1`). Each column binds a list in the core environment. Cells are
numeric or constant expressions. Computed columns are written as expression lines
referencing table columns (`y_1 = 2 x_1`). Plotting a column pair renders scatter
points; connection/visibility are document metadata.

---

## 10. Restrictions and piecewise

### 10.1 Domain restrictions `[MVP]`

Appended braces filter the domain: `y = x^2 {x > 0}`.
Multiple braces are AND: `y = x^2 {x > 0}{x < 5}`.
Comma inside braces is AND: `{x > 0, x < 5}`.
Chained comparisons are supported: `{0 < x < 5}`.
OR conditions are `[Later]`.

### 10.2 Piecewise `[MVP]`

`{cond: expr, cond: expr, default}`. Conditions are evaluated in order; the first
true branch wins. The trailing default is optional; if no branch matches, the
result is undefined (render gap). Example: `{x < 0: -x, x >= 0: x}`.

---

## 11. Calculus and aggregates `[P5]`

- `f'(a)`, `d/dx(expr)` at a point: numeric central difference with adaptive step.
- `∫_a^b f(x) dx`: adaptive quadrature; finite bounds in MVP of P5. Improper
  integrals with `infinity` are `[Later]` within P5.
- `∑`, `∏`: integer bounds; index variable is locally bound.
- All results are numeric approximations with declared tolerances.

---

## 12. Regression `[P5]`

`y_1 ~ m x_1 + b`. LHS is a list/table column; RHS is a model with free parameters.
The fit operator is least squares, not equality. Supported model families: linear,
polynomial, exponential, logarithmic, logistic, power. Fitted parameters become
defined variables (optionally sliders). Diagnostics (`R²`, residuals) are `[P5]`
extensions. This is classical optimization, not AI.

---

## 13. Advanced curves and geometry `[P6]`

- Parametric: `(f(t), g(t))` with optional `{t domain}`.
- Polar: `r = f(theta)`.
- Implicit: general relations `F(x, y) = 0`.
- Inequalities: `y > x^2`, `x^2 + y^2 <= 25`.
- Geometry: point literals `(a, b)`; `distance(A, B)`, `midpoint(A, B)`,
  `polygon(A, B, C)`, `circle(center, radius)`. Draggable points are session state;
  the language only defines their coordinates.

---

## 14. Errors and diagnostics

Per-line, typed, with source spans:

| Code | Meaning |
|---|---|
| `parse` | invalid syntax |
| `unsupported-feature` | parsed node not yet implemented in this phase |
| `domain` | undefined at evaluation (NaN/Inf/out of domain) |
| `cycle` | dependency cycle |
| `duplicate-definition` | name defined more than once |
| `shape` | list length mismatch / invalid indexing |
| `regression` | fit failed to converge |
| `numeric` | quadrature/root finder failed tolerance |

The editor underlines the offending span; the expression list shows an error icon.

---

## 15. Compatibility corpus (excerpt)

Locked by tests. Expected meanings are Somsed semantics; Desmos verification is §16.

| Input | Expected |
|---|---|
| `2x` | `2 * x` |
| `xy` | `x * y` |
| `sin x` | `sin(x)` |
| `sin(x)` | `sin(x)` |
| `2x^2` | `2 * (x^2)` |
| `-x^2` | `-(x^2)` |
| `2^3^2` | `2^(3^2)` |
| `1/2x` | `(1/2) * x` (linear fallback; editor is authoritative) |
| `(x+1)(x-1)` | `(x+1) * (x-1)` |
| `log_2(8)` | `3` |
| `x_1` | subscripted identifier |
| `[1...5]` | `[1,2,3,4,5]` |
| `[1,3...9]` | `[1,3,5,7,9]` |
| `y=x^2 {x>0}` | explicit curve, domain restricted |
| `{x<0:-x, x>=0:x}` | piecewise abs |
| `f(x)=x^2` then `f(3)` | `9` |
| `a=5` then `y=a x` | line, slider on `a` |
| `y_1 ~ m x_1 + b` | linear regression |
| `(cos t, sin t)` | parametric circle (P6) |
| `r=cos(theta)` | polar curve (P6) |
| `x^2+y^2=25` | implicit circle (P6) |

---

## 16. Editor UX contract and open verification

### 16.1 UX contract `[MVP]`

- Expression list with per-line color, visibility toggle, error icon.
- Auto-structures for fractions, radicals, super/subscripts, integrals/sums.
- Slider prompt on undefined identifiers; default range `[-10, 10]`.
- Implicit multiplication rendered as juxtaposition; explicit `*` may render as a
  centered dot.
- Keyboard: arrows navigate structured nodes; Enter/Tab next line; Ctrl+Z undo.
- Angle mode toggle (radians/degrees) in document settings.

### 16.2 Open compatibility questions (verify against Desmos before v1.0)

These are verification tasks, not MVP blockers:

1. Exact fraction/implicit-multiplication behavior in ambiguous linear input.
2. `sin x` shorthand extent (single atom vs compound).
3. List indexing/slice surface syntax.
4. Letter subscripts (`x_a`) acceptance.
5. Percent operator and `infinity` surface form.
6. Action/ticker syntax (`->`) if pursued.

Each resolved item updates §6/§8 and the corpus; divergences are recorded here.

---

## 17. Grammar sketch (MVP core)

```
statement   := definition | funcdef | relation | regression | expr
definition  := IDENT "=" expr
funcdef     := IDENT "(" params ")" "=" expr
relation    := expr ("=" | "<" | "<=" | ">" | ">=") expr restriction*
regression  := expr "~" expr
expr        := piecewise | range
piecewise   := "{" branch ("," branch)* ["," expr] "}"
branch      := condition ":" expr
condition   := comparison ("," comparison)*
comparison  := additive (("=" | "<" | "<=" | ">" | ">=") additive)?
additive    := multiplicative (("+" | "-") multiplicative)*
multiplicative := unary (("*" | "/") unary | implicit unary)*
unary       := ("-" | "+") unary | power
power       := postfix ("^" unary)?
postfix     := primary ("!" | "[" expr "]")*
primary     := NUMBER | IDENT | call | "(" expr ")" | point | list | abs | template
call        := IDENT "(" args ")"
point       := "(" expr "," expr ")"
list        := "[" (expr ("," expr)* | expr "..." expr | expr "," expr "..." expr) "]"
abs         := "|" expr "|"
restriction := "{" condition "}"
```

The 2D editor constructs the same AST directly; this grammar is the linear
fallback and the test oracle.
