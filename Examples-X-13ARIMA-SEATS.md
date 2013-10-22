This page collects the R translations of the examples in the X-13ARIMA-SEATS [manual][manual]. It is not yet exhaustive, but will grow over time. If you have reproduced an example, you are invited to add it to the wiki.

### 7.1 ARIMA

#### Example 1

    series { title  =  "Quarterly Grape Harvest" start = 1950.1
             period =  4
             data  = (8997 9401 ... 11346) }
    arima { model = (0 1 1) }
    estimate { }

R-code:

    seas(AirPassengers,
         method = "x11",
         arima.model = "(0 1 1)"
    )

#### Example 2

    series { title = "Monthly sales" start = 1976.jan
             data = (138 128 ... 297) }
    transform { function = log } arima{model =(210)(011)} estimate { }

R-code:

    seas(AirPassengers,
         method = "x11",
         transform.function = "log",
         arima.model = "(2 1 0)(0 1 1)"
    )

#### Example 3

    Series { Title = "Monthly Sales"  Start = 1976.jan
             Data = (138 128 ... 297)  }
    Transform { Function = log }
    Regression { Variables= (seasonal const) } Arima {Model=(011)}
    Estimate { }

R-code:

    seas(AirPassengers,
         method = "x11",
         transform.function = "log",
         regression.variables = c("season", "const"),
         arima.model = "(0 1 1)"
    )

#### Example 4

    series{title = "Annual Olive Harvest" start = 1950
            data = (251 271 ... 240)  }
    arima{model  = ([2] 1 0)}
    estimate{ }

R-code:

    seas(AirPassengers,
         method = "x11",
         transform.function = "log",
         regression.variables = c("season", "const"),
         arima.model = "([2] 1 0)"
    )

#### Example 5

    series { title = "Monthly sales"  start = 1976.jan
             data = (138 128 ... 297) }
    transform { function = log }
    regression { variables = const }
    arima { model  = (0 1 1)12 }
    estimate { }

R-code:

    seas(AirPassengers,
         method = "x11",
         transform.function = "log",
         regression.variables = c("variables", "const"),
         arima.model = "(0 1 1)12"
    )

#### Example 6

    series { title = "Monthly sales"  start = 1976.jan
              data = (138 128 ... 297) }
    transform { function = log }
    regression { variables = (const seasonal)} arima{model =(110)(100)3(001)} estimate { }

R-code:

    seas(AirPassengers,
         method = "x11",
         transform.function = "log",
         regression.variables = c("const", "seasonal"),
         arima.model = "(110)(100)3(001)"
    )

#### Example 7

    series { title = "Monthly sales"  start = 1976.jan
             data = (138 128 ...  297) }
    transform{ function = log }
    arima  { model = (0 1 1)(0 1 1)12
                ma = ( ,1.0f)}
    estimate { }

R-code:

    seas(AirPassengers,
         method = "x11",
         transform.function = "log",
         arima.model = "(0 1 1)(0 1 1)12",
         arima.ma = "( ,1.0f)"
    )

### 7.2 AUTOMDL
### 7.3 CHECK
### 7.4 COMPOSITE
### 7.5 ESTIMATE
### 7.6 FORCE
### 7.7 FORECAST
### 7.8 HISTORY
### 7.9 METADATA
### 7.10 IDENTIFY
### 7.11 OUTLIER
### 7.12 PICKMDL
### 7.13 REGRESSION
### 7.14 SEATS
### 7.15 SERIES
### 7.16 SLIDINGSPANS
### 7.17 SPECTRUM
### 7.18 TRANSFORM
### 7.19 X11
### 7.20 X11REGRESSION


[manual]: http://www.census.gov/ts/x13as/docX13AS.pdf "Reference Manual"