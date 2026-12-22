# strataVerse

A family of R packages for survey design and the statistics behind it: optimum
stratification, sample allocation, distribution fitting and clustering.

Each package is on its own, with its own repository, documentation and CRAN page.
Together they cover one workflow: understand the distribution of a variable, use it to
design strata, extend the design to several variables, and find natural groups in data.

## Packages

| Package | What it does | CRAN |
| --- | --- | --- |
| [stratifyR](https://github.com/karunaredz/stratifyR) | Optimum strata boundaries and sample allocation for one stratification variable, by dynamic programming and derivative-free optimisation, with a Shiny app | [![CRAN](https://www.r-pkg.org/badges/version/stratifyR)](https://CRAN.R-project.org/package=stratifyR) |
| [multistrata](https://github.com/karunaredz/multistrata) | Joint multivariate optimum stratification and sample allocation for complex surveys, across several stratification and study variables | Submitted |
| [FitVerse](https://github.com/karunaredz/FitVerse) | Parametric distribution fitting across 52 families: maximum likelihood, method of moments and L-moments, model selection by AIC, BIC and goodness-of-fit tests, with a Shiny app | [![CRAN](https://www.r-pkg.org/badges/version/FitVerse)](https://CRAN.R-project.org/package=FitVerse) |
| [clusta](https://github.com/karunaredz/clusta) | Exact, structure-guided and distribution-aware clustering, including the spectral S-MPDP method | [![CRAN](https://www.r-pkg.org/badges/version/clusta)](https://CRAN.R-project.org/package=clusta) |

## How they fit together

```
                FitVerse
      which distribution fits the data?
                    |
        +-----------+-----------+
        |                       |
    stratifyR                 clusta
  strata boundaries        natural groups,
  and allocation for       guided by the
  one variable             fitted distribution
        |
   multistrata
  boundaries and allocation
  for several variables at once
```

- **FitVerse** answers the first question in any design: what does this variable's
  distribution look like?
- **stratifyR** uses a fitted distribution, or the data directly, to place strata
  boundaries that minimise the variance of the estimate, and allocates the sample
  across strata.
- **multistrata** extends this to surveys that stratify on, and estimate, several
  variables at once.
- **clusta** applies the same dynamic-programming ideas to clustering, and uses
  FitVerse for its distribution-aware methods.

## Install

```r
install.packages(c("stratifyR", "FitVerse", "clusta"))

# multistrata, until it is on CRAN
# install.packages("remotes")
remotes::install_github("karunaredz/multistrata")
```

## Background

The methods come from work on optimum stratification with Professor M. G. M. Khan
(The University of the South Pacific). Published papers behind stratifyR:

- Reddy, K. G., & Khan, M. G. M. (2020). stratifyR: An R package for optimal
  stratification and sample allocation for univariate populations. *Australian & New
  Zealand Journal of Statistics*, 62(3), 383–405. https://doi.org/10.1111/anzs.12301
- Reddy, K. G., Khan, M. G. M., & Khan, S. (2018). Optimum strata boundaries and sample
  sizes in health surveys using auxiliary variables. *PLOS ONE*, 13(4), e0194787.
  https://doi.org/10.1371/journal.pone.0194787
- Reddy, K. G., & Khan, M. G. M. (2019). Optimal stratification in stratified designs
  using Weibull-distributed auxiliary information. *Communications in Statistics:
  Theory and Methods*, 48(12), 3136–3152. https://doi.org/10.1080/03610926.2018.1473609

Methods and software papers for the newer packages are in review. Each package's own
`citation()` gives the reference to use.

## Author

[Karuna Reddy](https://github.com/karunaredz), University of Auckland.
[ORCID 0000-0002-9467-4668](https://orcid.org/0000-0002-9467-4668).
