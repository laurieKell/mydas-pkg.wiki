To follow these examples you will have to install a number of packages, either from CRAN or from [www.flr-project.org](http://www.flr-project.org) where variety of packages and [tutorials](https://www.flr-project.org/doc/) are available.

Install FLR from [https://www.flr-project.org/](www.flr-project.org/)
```{r}
install.packages(c("FLCore","FLFishery","FLasher","FLBRP","mpb","FLife"), 
             repos="http://flr-project.org/R")
```

`devtools` needs to be installed and then loaded so that the `mydas` package can be installed from this GitHub repository.

```{r}
install.packages("devtools",dependencies=TRUE)
```

```{r}
library(devtools)

devtools::install_github("lauriekell/mydas-pkg")
```

## Load Libraries
```{r}
library(plyr)
library(reshape)
library(ggplot2)
```

```{r}
library(FLCore)
library(FLasher)
library(FLBRP)
library(FLife)
library(mydas)
```
