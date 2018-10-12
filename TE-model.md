The complete description of the simulator is in [a separated repository](https://github.com/KamilSJaron/TEAscus).

We have explored three models using the simulator. Modeling of the TE loads ...
 - [[using Dolgin & Charlesworth model|basic model]]
 - [[using different mitotic and meiotic transposition rates|meiotic transposition model]]
 - [[with a presence of general modifier allele in yeast genome|general modifier model]]

All three models share some fixed parameters:
 - number of chromosomes: 16
 - number of loci per chromosome (potential TE slots): 500
 - high recombination rate during sex: 5.4 (modeled as Poisson distribution)
 - constant population size: 100,000

The parameter choice was vastly based on empirical observations of [[transposons in yeast]].