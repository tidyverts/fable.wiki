```
data %>%
  arimamodel(BoxCox(y, lambda=0.3) ~ x + z + drift() + ARIMA(1,2,3) + SARIMA(2,0,1)) %>%
  forecast()

data %>% 
  etsmodel(BoxCox(y, lambda=0.3) ~ ETS(Z,Z,N))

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
