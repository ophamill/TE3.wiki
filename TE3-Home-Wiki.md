**# Quoting premiums on tabular rating algorithms should be simple. **

## Welcome to the TE3 wiki!

TE3 (the Tabular Extension of Exposures Ecosystem) is an open-source effort born out of frustration with expensive vendor rating engines and the difficulty of standing up rating engines from scratch. If your rating algorithm is primarily made of tables and you're contemplating creating or improving your rating engine using internal resources, you're in the right company. If your rating algorithm is primarily model-driven or you require immediate production-level results with staff assistance, you're likely better served elsewhere.

TE3 is built on an idea that reaches across computing languages. Tabular rating systems have three pieces: the Rating Tables, Underlying Book Data, and Algorithm dictating the rate order of calculation. All three of those pieces are coding-language agnostic. The ultimate aspiration of this project is to define a set of rules for those three inputs and develop a handful of rating engines across different coding languages that can all be ran on exactly identical Rating Tables, Underlying Book Data, and Algorithms. Python, R, and Julia are the candidates for the first languages.

TE3 is meant to run on Python, R, and Julia. The aspiration of this project is to contain three very similar but distinct rating engines, one contained in a Python package(te3_python), one in R (te3_r), and one in Julia (te3_julia), but that all three rating engines run on the identical inputs: the rating tables, the data underlying a book of policies being written, and the algorithm to dictate the logical order of steps. 

## TE3 only works if we adhere to a few very specific principles:
1. The Algorithm is contained in a csv
2. Each new row of the Algorithm defines a new variable or staging point in the rate order of calculation
3. There are 3 columns to the Algorithm variable_name, variable_calculation_method, variable_definition_source
4. The Rating Tables must be organized in long format, meaning the target variable must be on the far right and all other columns must provide the "lookup" (ranged lookups are supported)
5. The Underlying Book Data must be flat; one row for each quote including all coverages and endorsements

And that's the wiki! 

