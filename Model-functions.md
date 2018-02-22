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
  ETS(BoxCox(y, lambda=0.3) ~ error(A) + dampedtrend(A) + season(N))

Defaults: error(Z), trend(N), season(N), dampedtrend(N) if a formula
          error(Z), trend(Z), dampedtrend(Z), season(Z) if no formula 
Forbidden combination: dampedtrend and trend in same formula

data %>% ETS() equivalent to ets()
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
