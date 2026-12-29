# Introduction to Julia for Data Science

## Parallel processing data with Julia

Day 1 (Tuesday, January 19, 2027, 13:00–14:30 EST)

**Lecturer** Julian Samaroo

This module discusses parallel computing options for Julia.

Before launching Jupyter Notebook you will need to set the number of threads.

This can be done in Julia REPL by setting a specific variable:

```
ENV["JULIA_NUM_THREADS"]=8
using IJulia
notebook(dir=".")
```

Note that the variable needs to be set before launching the notebook (it is not possible to update the thread number in a running Julia process)

[Course schedule](../README.md#schedule)
