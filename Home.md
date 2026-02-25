_Welcome to the official wiki of the Piège programming language!_

## About

**Piège** /ˈpɪ.eʒ/ is an interpreted language used to compute various sorts of mathematical operations, ranging from basic arithmetics to matrix operations. Piège files have the `.piege` file extension.

To run Piège code, you can use the official Python interpreter, **Piègeur**, found in this repository.

## Changelog

### v2.1 (25 February, 2026)
- Added more options to type `graph` and `quantity`/`magnitude` of function `VISUAL`

### v2.0 (22 February, 2026)
- Removed instructor calls `io{}` and `op{}`
- Changed function syntaxes (eg. `do[]` to `DO `), basically capitalised all function names and removed square brackets
- Removed `getIndex[]`
- Changed argument syntaxing for certain functions (eg. `output[directory; "a.txt"];` to `OUTPUT directory = "a.txt"`)
- Changed `ignoreIndex[]` to `IGNORE`, or two character indices for one line index

### v1.5 (18 January, 2026)
- Added function `visual[]` for data visualisation

### v1.4 (13 January, 2026)
- Added `meanAbsDev()`, `medianAbsDev()`, `modeAbsDev()` operators for the `do[]` function

### v1.3 (12 January, 2026)
- Added `neg()` for the `do[]` function
- Added 16 statistical operators for the `do[]` function
- Added `angle()` for the `do[]` function
- Changed parameters for all vector operators in `do[]`
- Added `dist()` for the `do[]` function

### v1.2 (09 January, 2026)
- Added 2 randomiser operators `rand()` and `randInt()` for the `do[]` function
- Added sign operator `sign()` for the `do[]` function
- Removed argument `type` for the `input[]` function

### v1.1 (07 January, 2026)
- Added 24 trigonometric & hyperbolic operators for the `do[]` function
- Added `lenVect()`, `exp()`, and `ln()` operators for the `do[]` function
- Removed 2 data types for the `do[]` function: `matrix`, `vector`

### v1.0 (05 January, 2026)
- Released documentation to GitHub

### pre-1.0 (04 Janurary, 2026)
- Added functions: `io{}`, `op{}`, `input[]`, `output[]`, `do[]`, `solve[]`, `return[]`, `deleteVar[]`, `getIndex[]`, `setCursor[]`, `moveCursor[]`, `loop[]`, `ignoreIndex[]`, `endCode[]`