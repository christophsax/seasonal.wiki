### 7.1 ARIMA

#### Example 1

    series { title  =  "Quarterly Grape Harvest" start = 1950.1
             period =  4
             data  = (8997 9401 ... 11346) }
    arima { model = (0 1 1) }
    estimate { }

R-code:

    seas(AirPassengers,
         x11 = list(),
         arima.model = "(0 1 1)"
    )
 
- If the `x11` spec is specified (here, as an empty `list`), the default `seats` spec is automatically disabled. 

#### Example 2

    series { title = "Monthly sales" start = 1976.jan
             data = (138 128 ... 297) }
    transform { function = log } arima{model =(210)(011)} estimate { }

R-code:

    seas(AirPassengers,
         x11 = list(),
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
         x11 = list(),
         transform.function = "log",
         regression.variables = c("seasonal", "const"),
         arima.model = "(0 1 1)"
    )


#### Example 4

    series{title = "Annual Olive Harvest" start = 1950
            data = (251 271 ... 240)  }
    arima{model  = ([2] 1 0)}
    estimate{ }

R-code:

    seas(AirPassengers,
         x11 = list(),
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
         x11 = list(),
         transform.function = "log",
         regression.variables = c("const"),
         arima.model = "(0 1 1)12"
    )

#### Example 6

    series { title = "Monthly sales"  start = 1976.jan
              data = (138 128 ... 297) }
    transform { function = log }
    regression { variables = (const seasonal)} arima{model =(110)(100)3(001)} estimate { }

R-code:

    seas(AirPassengers,
         x11 = list(),
         transform.function = "log",
         regression.variables = c("const", "seasonal"),
         arima.model = "(1 1 0)(1 0 0)3(0 0 1)"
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
         x11 = list(),
         transform.function = "log",
         arima.model = "(0 1 1)(0 1 1)12",
         arima.ma = " , 1.0f"
    )

Remark(s):
- Because the first element in the `arima.ma` argument is emptly, it has to be entered as a character string instead of a numeric vector.
