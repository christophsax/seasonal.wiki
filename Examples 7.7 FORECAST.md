#### Example 1

    SERIES { TITLE = "Monthly sales"  START = 1976.JAN
             DATA = (138 128 ... 297) }
    TRANSFORM { FUNCTION = LOG } REGRESSION { VARIABLES = TD } ARIMA {
      MODEL = (0 1 1)(0 1 1)12 } FORECAST { }

R-code:
  
    seas(AirPassengers, 
         transform.function = "log", 
         regression.variables = "td",
         arima.model = "(0 1 1)(0 1 1)12",
         forecast = list()
    )

#### Example 2

    Series { Title = "Monthly Sales"  Start = 1976.jan
             Data = (138 128 ... 297) }
    Transform { Function = Log}
    Regression { Variables = Td }
    Arima { Model = (0 1 1)(0 1 1)12 }
    Estimate { }
    Outlier { }
    Forecast { Maxlead = 24 }

R-code:
  
    seas(AirPassengers, 
         transform.function = "log", 
         regression.variables = "td",
         arima.model = "(0 1 1)(0 1 1)12",
         forecast.maxlead = 24
    )

Remark(s):
- The `estimate` and `outlier` spec are activated by default.

#### Example 3

    series { title = "Monthly sales"  start = 1976.jan
             data = (138 128 ... 297) }
    transform { function = log }
    regression { variables = td }
    arima { model = (0 1 1)(0 1 1)12 }
    estimate { }
    forecast { maxlead = 15
               probability = .90
               exclude = 10 }

R-code:
  
    seas(AirPassengers, 
         transform.function = "log", 
         regression.variables = "td",
         arima.model = "(0 1 1)(0 1 1)12",
         forecast.maxlead = 15,
         forecast.probability = 0.9,
         forecast.exclude = 10
    )


#### Example 4

    series { title = "Monthly sales"  start = 1976.jan
             data = (138 128 ... 297)
             span = ( ,1990.mar) }
    transform { function = log}
    regression { variables = td }
    arima { model = (0 1 1)(0 1 1)12 }
    estimate { }
    forecast { maxlead = 24 }

R-code:
  
    seas(window(AirPassengers,  end = c(1958, 3)),
         transform.function = "log", 
         regression.variables = "td",
         arima.model = "(0 1 1)(0 1 1)12",
         forecast.maxlead = 24
    )

Remark(s):
- Handling the `series.span` argument with the base funcion `window` is more  elegant and R-like.

#### Example 5

    series { title = "monthly sales"  start = 2000.jan
             file = "ussales.dat"     }
    transform { function = log }
    regression { variables = td }
    arima { model = (0 1 1)(0 1 1)12 }
    forecast {  maxback=12  }
    x11{   }

R-code:
  
    seas(AirPassengers, 
         transform.function = "log", 
         regression.variables = "td",
         arima.model = "(0 1 1)(0 1 1)12",
         forecast.maxback = 12,
         x11 = list()
    )

#### Example 6

    Series { Title = "Monthly Sales"  Start = 1976.jan
             Data = (138 128 ... 297) }
    Transform { Function = Log}
    Regression { Variables = Td }
    Arima { Model = (0 1 1)(0 1 1)12 }
    Estimate { }
    Outlier { }
    Forecast { Maxlead = 24  Lognormal = Yes }

R-code:
  
    seas(AirPassengers, 
         transform.function = "log", 
         regression.variables = "td",
         arima.model = "(0 1 1)(0 1 1)12",
         forecast.maxlead = 24,
         forecast.lognormal = "yes"
    )

