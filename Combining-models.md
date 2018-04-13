## Decomposition models (STL/X11/SEATS)
```r 
data %>%
  STL(f(y) ~ trend(window = t.window) + season(window = s.window)) %>%
  modelcomponents(ETS(seasadj), SNAIVE(season))

# A tibble: 2 x 3
  comp    data               model       
  <chr>   <list>             <list>      
1 seasadj <tsibble [72 × 2]> <S3: ETS>   
2 season  <tsibble [72 × 2]> <S3: SNAIVE>
```

Forecast method has `recombine` option to forecast individually without recombining.

## Boosted models (Dynamic regression, NNETAR)
```r
data %>%
  NN(f(y) ~ g(x)) %>%
  boost(ARIMA, tau = 0.5, repeat = 10)

# A tibble: 2 x 3
  split data               model      
  <chr> <list>             <list>     
1 data  <tsibble [72 × 2]> <S3: NN>   
2 boost <tsibble [72 × 2]> <S3: ARIMA>
```

## Ensemble models
```r
data %>%
  ensemble(ARIMA(y ~ pdq()),
           ETS(f(y)),
           SNAIVE(g(y)),
           weights = weight_fn()
  )
# A tibble: 1 x 4
  data               `ARIMA(y ~ pdq())` `ETS(f(y))` `SNAIVE(g(y))`
  <list>             <list>             <list>      <list>        
1 <tsibble [72 × 2]> <S3: ARIMA>        <S3: ETS>   <S3: SNAIVE>  
```