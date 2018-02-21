Fables (object class `fable`) are produced by tidy forecasting functions.
The object class is built on top of a tibble.

They contain at least one column containing forecast objects which is referenced to by the `forecast` quosure attribute.

A typical `fable` also contains a tibble/tsibble columns which corresponds to the dataset used to produce the model, and the models used to create the forecasts.
```R
> tsibble::pedestrian %>% fasster::fasster(Count ~ poly(1) + trig(24)) %>% forecast(h=24*7)
# A fable 4 x 4
# Keys:      Sensor [3]
   Sensor                        x         .model    .forecast
   <chr>                         <tsibble> <model>   <forecast>
 1 Birrarung Marr                <tsibble> <fasster> <forecast>
 2 QV Market-Elizabeth St (West) <tsibble> <fasster> <forecast>
 3 Southern Cross Station        <tsibble> <fasster> <forecast>
```

If there is a single row, also print the forecasts below the table.