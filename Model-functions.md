## ARIMA

```
data %>%
  ARIMA(BoxCox(y, lambda=0.3) ~ x + z + pdq(3,1,2) + PDQ(1,0,2)) %>%
  forecast()

Defaults: pdq(0,0,0), PDQ(0,0,0) if a formula is specified
          automatically chosen if no formula

data %>% ARIMA() equivalent to auto.arima()
```

## ETS

```
data %>% 
  ETS(BoxCox(y, lambda=0.3) ~ trend(A, damped=FALSE, betarange=c(0.05,0.15)) + 
      season(A))

Defaults: error(Z), trend(N), season(N), if a formula
          error(Z), trend(Z), season(Z) if no formula 

data %>% ETS() equivalent to ets()

How to include multiplicative trend in automatic modelling?
data %>% ETS(allow.multiplicative.trend=TRUE)
```

Other model functions

```
data %>%
  naive() %>%
  forecast()

naive
random_walk
croston
cubicspline
stlm
theta
average
```
