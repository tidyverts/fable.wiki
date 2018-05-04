Based on a tsibble object, which contains a POSIXct index column, mean forecast column, and distribution function (which takes the level as an argument, and returns a hilo object)

### quantile class
An atomic vector (or probably a list) which contains the arguments necessary to use a given quantile function.
For the user, entries in the forecast tibble would be display minimal distribution information: e.g. N(mean, var).

Possible ways to extract quantiles is discussed in [#7](https://github.com/tidyverts/tidyforecast/issues/7)