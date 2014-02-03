#### Example 1

    Series {  Title = "Sales Of Livestock"  Start = 1967.1
              File = "cattle.ori"  }
    X11 {  SeasonalMA = S3X9   }
    History  {  sadjlags = 2  }

R-code:
  
    m <- seas(AirPassengers, 
              x11.seasonalma = "S3X9"
    )
    revisions(m, 
              history.sadjlags = 2
              )

Remark(s):
- For an unknown X-13-ARIMA SEATS related reason, the `S3X9` filter does not work here. 
- For the history spec, use `revisions` with the appropriate options on the `"seas"` object.

#### Example 2

    series     {  title = "Exports of Leather goods"
                  start = 1969.jul  file = "expleth.dat"  }
    regression { variables = (const td ls1972.may ls1976.oct) } arima { model=(012)(110) }
    estimate { }
    history { estimates = fcst fstep = 1 start=1975.jan }

R-code:
  
    m <- seas(AirPassengers, 
         regression.variables = c("const", "td", "ls1952.may", "ls1956.oct"),
         arima.model= "(0 1 2)(1 1 0)",
         x11.seasonalma = "S3X9"
    )
    revisions(m, 
              history.estimates = "fcst",
              history.fstep = 1,
              history.start = "1955.jan"
    )

Remark(s):
- For the history spec, use `revisions` with the appropriate options on the `"seas"` object.

#### Example 3

    series     {  title = "Exports of Leather goods"
                  start = 1969.jul
                  file = "expleth.dat" }
    regression { variables = (const td ls1972.may ls1976.oct) } arima { model=(012)(110) }
    estimate { }
    history { estimates = fcst save = r6 start = 1975.jan }

R-code:
  
    m <- seas(AirPassengers, 
         regression.variables = c("const", "td", "ls1952.may", "ls1956.oct"),
         arima.model= "(0 1 2)(1 1 0)",
    )

    revisions(m, 
              history.estimates = "fcst",
              history.save = "r6",
              history.start = "1955.jan",
              dir = "~/userdir"
    )

Remark(s):
- For the history spec, use `revisions` with the appropriate options on the 
`"seas"` object.
- If you are interested in non-supported output tables, use the `dir` argument to 
copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).


#### Example 4

    series {  title = "Housing Starts in the Midwest"
              start = 1967.1
              file = "hsmwtot.ori"
              modelspan = (,0.Dec)
              comptype=add
    }
    regression { variables = td } arima{model=(012)(011) }
    x11 { seasonalMA = S3X3 }
    history { estimates = (sadj trend) }

R-code:
  
    seas(AirPassengers, 
         series.modelspan = ", 0.dec",
         regression.variables = "td",
         arima.model= "(0 1 2)(0 1 1)",
         x11.seasonalma = "S3X9", 
         history.estimates = c("sadj", "trend"),
         dir = "~/tmp"
    )

Remark(s):
- Output and diagnostics are handeled by the seasonal package. 
- If you are interested in non-supported output tables, use the `dir` argument to 
copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).

#### Example 5

    composite{ title = "Total Housing Starts in the US"
               modelspan = (,0.Dec)
    }
    regression { variables = td } arima{model=(011)(011) } x11 { seasonalMA = S3X3 }
    history { estimates = (sadj trend)
              save = (sar iar trr)  }

R-code:
  
    seas(AirPassengers, 
         regression.variables = "td",
         arima.model= "(0 1 2)(0 1 1)",
         x11.seasonalma = "S3X9", 
         history.estimates = c("sadj", "trend"),
         dir = "~/userdir"
    )

The `composite` spec is currently not supported. 
