Mables (object class `mable`) are produced by tidy modelling functions.
The object class is built on top of a tibble.

They contain at least one column containing model objects which is referenced to by the `model` quosure attribute.

A typical `mable` also contains a tibble/tsibble column which corresponds to the dataset used to produce the model.
```R
> tsibble::pedestrian %>% fasster::fasster(Count ~ poly(1) + trig(24))
# A mable: 4 x 3
   Sensor                        x         .model 
   <chr>                         <tsibble> <model>
 1 Birrarung Marr                <tsibble> <fasster>
 2 QV Market-Elizabeth St (West) <tsibble> <fasster>
 3 Southern Cross Station        <tsibble> <fasster> 
```

If there is a single row, also print the model below the table.