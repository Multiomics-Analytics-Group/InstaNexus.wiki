# Testing reproducibility of the InstaNexus!

## First check: check conda environment
Running dbg.py and greedy.py scripts that use all the packages required

- Any problems with any packages?
- Can you run the scripts with no breaks?

## Second check: dbg.py and greedy.py scripts
Consider a specific combination of values for a specific dataset

- Do we obtain the same statistical results?
- Do we obtain the same number of outputs?

## Third check: check grid search optimization
Considering specific samples and combinations release same results

- gridseach.py on greedy
- gridsearch.py on DBG

