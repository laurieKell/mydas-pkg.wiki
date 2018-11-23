# Install FLR packages

```{r}
library(devtools)

install.packages(c("FLCore","FLFishery","FLasher","FLBRP","mpb","FLife"), repos="http://flr-project.org/R")
devtools::install_github(c("flr/FLCore", "flr/FLFishery", "flr/mpb", "flr/kobe", "flr/diags"))
devtools::install_github("lauriekell/mydas", subdir="pkgs/mydas")
```

# Load Libraries
```{r}
library(plyr)
library(reshape)
library(ggplot2)

library(FLCore)
library(FLasher)
library(FLBRP)

library(FLife)
library(mydas)
```

# Operating Model Conditioning

## Life history parameters
Get fishbase database
```{r}
load(url("https://github.com//fishnets//fishnets//blob//master//data//fishbase-web//fishbase-web.RData?raw=True"))
```

Select turbot as case study
```{r}
lh=subset(fb,species=="Psetta maxima")

names(lh)[c(14,17)] = c("l50","a50")
lh=lh[,c("linf","k","t0","a","b","a50","l50")]

head(lh)
```

The life history parameters are used to derive default parameters, estimate natural mortality-at-age, based on Gislason et al. (2008), and and relationships for selection pattern and stock recruitment.

First create an FLPar object
```{r}
lh=as(lh,"FLPar")

par
```

and fill in any missing values
```
par=lhPar(lh)

par
```

## Equilibrium
The parameters are then used by lhEql to simulate the equilibrium dynamics by combining the spawner/yield
per recruit relationships with a stock recruitment relationship.

Get the average values
```{r}
par=aaply(par,2)
```

Then create an FLBRP object
```{r}
eq = lhEql(par)
plot(eq)
```

## Forward projection 
Dynamics, i.e. a forward projection. To go from equilibrium to time series dynamics the FLBRP object created by lhEql can be coerced to an FLStock object.

First create an fishing mortality time series so that it represents a stock that was originally lightly exploited, effort then increased until the stock was overfished and then fishing pressure was reduced to recover the stock biomass to $B_{MSY}$.

```{r}
eq@fbar = refpts(eq)["msy","harvest"]%*%FLQuant(c(rep(.1,19),
                                              seq(.1,2,length.out = 30),
                                              seq(2,1.0,length.out = 10),
                                              rep(1.0,61)))[,1:105]

om=as(eq,"FLStock")

om=fwd(om,fbar=fbar(om)[,-1], sr=eq)
```

```{r}
plot(om)
```

