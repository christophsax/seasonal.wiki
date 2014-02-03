#### Example 1

    series {  title = "Monthly sales"  start = 1976.jan
              data = (138 128 ... 297) }
    arima {   model = (0 1 1)(0 1 1)12 }
    outlier { lsrun = 5  types=(ao ls) }

R-code:
  
    seas(AirPassengers, 
         arima.model= "(0 1 1)(0 1 1)12",
         outlier.lsrun = 5, 
         outlier.types = c("ao", "ls")
    )

#### Example 2

    Series { Title = "Monthly Sales"  Start = 1976.Jan
             Data = (138 128 ... 297)
             Span = (1980.Jan, 1992.Dec) }
    Regression { Variables = (LS1981.Jun LS1990.Nov) }
    Arima { Model = (0 1 1)(0 1 1)12 }
    Estimate {  }
    Outlier { Types = AO   Method = Addall  Critical = 4.0  }

R-code:
  
    seas(window(AirPassengers, start = c(1950, 1), end = c(1959, 12)), 
         regression.variables = c("ls1951.jun", "ls1952.nov"),
         arima.model= "(0 1 1)(0 1 1)12",
         outlier.lsrun = 5, 
         outlier.types = "ao",
         outlier.method = "addall",
         outlier.critical = 4
    )


#### Example 3

    series { title = "Monthly sales"  start = 1976.jan
             data = (138 128 ... 297)
             span = (1980.jan, 1992.dec) } arima{ model=(011)(011)12}
    estimate { }
    outlier { types = ls
              critical = 3.0
              lsrun = 2
              span = (1987.jan, 1988.dec) }

R-code:
  
    seas(window(AirPassengers, start = c(1950, 1), end = c(1959, 12)
         outlier.types = "ls",
         outlier.critical = 3,
         outlier.lsrun = 2, 
         outlier.span = "1953.jan, 1958.dec"
    )

#### Example 4

    series { title = "Monthly sales"  start = 1976.jan
             data = (138 128 ... 297)
             span = (1980.jan, 1992.dec) } arima{model =(011)(011)12}
    estimate { }
    outlier { critical = (3.0, 4.5, 4.0)
              types = all }

R-code:
  
    seas(window(AirPassengers, start = c(1950, 1), end = c(1959, 12), 
         arima.model= "(0 1 1)(0 1 1)12",
         outlier.critical = c(3, 4.5, 4)
         outlier.types = "all"
    )
