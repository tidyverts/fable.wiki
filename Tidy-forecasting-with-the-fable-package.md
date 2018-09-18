## The motivation
The **tidyverts** aims to bridge the gap between the **tidyverse** and time series analysis. In particular, the **fable** package attempts to implement "tidy" models in the time-based domain, as a tidy renovation of the **forecast** package. The concept of tidy modelling has been evolving from **broom**, to **modelr**, to **tidymodels** in the R community. [The model implementation principles](https://tidymodels.github.io/model-implementation-principles/) provides the most recent "tidy modelling" principles in terms of user interfaces, model objects, and output structures.

In spirit of "tidy modelling", the development of **fable** sheds the light on "tidy forecasting" and brings a new perspective to forecasting practice and teaching. The goal of **fable** is to provide a cohesive and coherent framework, as well as a transparent and human-friendly workflow for time series forecasting.

## High-level batch forecasting
> Should we apply univariate models to multiple time series by default?

Yes. Large collections of time series more often occur to us for analysing and forecasting. There also exists a large number of event data (actions/states associated with a timestamp) in the corporate world and in the wild, for example flights and accidents data I've worked with recently. Event data naturally fits into the tsibble structure, and they can be aggregated in many ways to an extent that can be forecast. Data analysts, who are not familiar with time series, would slide into time series analysis sooner or later. Independent forecasting for multiple time series is a reasonable default. It is easier for new users to work with high-level API in the beginning.

However, a mid-level API, which allows advanced users to manually specify the model setups for multiple time series with **purrr**, should also be available and encouraged.

## Model API

Using formula interface to specify the model is a great feature. The main arguments so far look great to me. Argument `...` involving model tuning should be replaced with `control`.

ToDo: there's room for improving the `period` API.

## Mable and fable
Key variables serve the linking between tsibble, and mable/fable. In order words, the `key` is sufficient to link from mable/fable back to the data input; saving data input in the mable/fable is discouraged. A `mable` (in header; class `mbl`) contains columns "key" and `.model / <mdl>` (e.g. `<ETS>` in cells). A `fable` (in header; class `fbl`) contains columns "key" and `.forecast / <fct>` (`<tsibble*>` in cells).

The components of model objects hasn't been clearly defined in anywhere yet. It differs from one model to another. But it should be minimally sufficient. Regarding organising odds and bits in `<ETS>` or other models, `group_data()` in **dplyr**-dev sets a nice example. S3 generics from **broom** can be dynamically registered, so that **broom** remains a weak dependency. `tidy()`/`glance()`/`augment()` extracts the corresponding components and returns a tsibble.

```r
pedestrian %>% 
  ETS(Count)
#> # A mable: 4 x 2 [1h]
#> # Key:     Sensor [4]
#>  Sensor                         .model     
#>  <chr>                          <mdl>   
#> 1 Birrarung Marr                <ETS(A,N,A)>
#> 2 Bourke Street Mall (North)    <ETS(A,N,A)>
#> 3 QV Market-Elizabeth St (West) <ETS(M,N,M)>
#> 4 Southern Cross Station        <ETS(A,N,A)>
```

With respect to the `fable` structure, column `.forecast` is a list-columns `<fct>` that contains columns future `Date_Time` and `Count`, `.PI_80` `.PI_95`. Users could use `unnest(fable)` to get a tsibble including the predictions in cells.

```r
pedestrian %>% 
  ETS(Count) %>% 
  forecast()
#> # A fable: 4 x 2 [1h]
#> # Key:     Sensor [4]
#>   Sensor               .forecast 
#>   <chr>                <fct>     
#> 1 Birrarung Marr       <tsibble* [48 x 3]>
#> 2 Bourke Street Mall … <tsibble* [48 x 3]>
#> 3 QV Market-Elizabeth… <tsibble* [48 x 3]>
#> 4 Southern Cross Stat… <tsibble* [48 x 3]>
## where `tsibble*` is a "fbl_ts".
```

## Visualising forecast

The suggested visuals code is

```r
ggplot(pedestrian, aes(x = Date_Time, y = Count)) +
  geom_line() +
  geom_forecast(data = fbl) +
  facet_wrap(~ Sensor)
```

This clearly suggests that `geom_forecast()` provides an additional data and graphic layer to the data input. 


## Forecasting performance

ToDo:

* `accurary(train, test)`
* `accuracy.fbl`
* `accurary.fbl_ts`

## Reporting

ToDo

## Advanced forecasting

ToDo





