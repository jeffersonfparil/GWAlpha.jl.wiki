# GWAlpha module

## Main function
`PoolGPAS(filename_sync::String, filename_phen::String, MAF::Float64, DEPTH::Int64; MODEL="FIXED_GWAlpha", COVARIATE=nothing)`

```
using DelimitedFiles
using GWAlpha
covariate = DelimitedFiles("POOLS_GENO_COVARIATE_FST.csv", ',')
PoolGPAS("POOLS_GENO.sync", "POOLS_PHENO.py", 0.001, 10, MODEL="FIXED_GWAlpha", COVARIATE=covariate
```


## Sub-functions
