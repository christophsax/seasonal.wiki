## Example 1 

    SERIES  { TITLE="EXPORTS OF TRUCK PARTS"
              START =1987.1
              FILE = "X21109.ORI"
              PERIOD = 12
    }
    TRANSFORM {  FUNCTION = AUTO  }
    REGRESSION {  AICTEST = TD  }
    AUTOMDL {   }
    OUTLIER {  TYPES = (AO LS TC)  }
    FORECAST {  MAXLEAD = 36  }
    SEATS  { SAVE = S11  }

#### R-code:
  
    seas(AirPassengers, 
         regression.aictest = "td",
         outlier.types = c("ao", "ls", "tc"),
         forecast.maxlead = 36
    )

#### Remark(s):
- `transform.function = "auto"`, and `automdl = list()` and `seats = list()` are 
         activated by default.

## Example 2 

    Series  { Title="Quarterly Exports Of Mangos"
              Start =1990.1  File = "Xmango.Ori"  Period = 4 }
    Transform { Function = Log } Regression { Aictest = Td } Arima{ Model=(011)(011) } Forecast { Maxlead = 12 }
    Seats {  Finite = yes
             Save = ( Squaredgainsaconc Timeshiftsaconc )
             Savelog = Overunderestimation
    }
    History { Estimates = (Sadj Trend)
              Save = ( Sarevisions Trendrevisions )
    }

#### R-code:
  
    m <- seas(AirPassengers, 
              regression.aictest = "td",
              arima.model = "(0 1 1)(0 1 1)",
              forecast.maxlead = 12,
              seats.finite = "yes"
    )
    revisions(m, 
              history.estimates = c("sadj", "trend"),
              history.save = c("sarevisions", "trendrevisions"),
              dir = "~/userdir"
    )

#### Remark(s):
- If you are interested in non-supported output tables, use the `dir` argument to 
copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).
- For the history spec, use `revisions` with the appropriate options on the 
`"seas"` object.


## Example 3 

    Series  { Title="Model based adjustment of Bimonthly exports"
              Start = 1995.1  File = "Xports6.Ori"  Period = 6 }
    Transform { Function = Log } Regression { Variables = Td } 
    Arima{ Model=(011)(011) } Outlier { types = (ao ls tc) } 
    Forecast { Maxlead = 18 }
    Seats {  save = (S11 S10 S12)  }

#### R-code:
  
    # bimonthly data
    require(tempdisagg)
    AirPassengersBM <- ta(AirPassengers, to = 6)
    m <- seas(AirPassengersBM, 
         regression.aictest = NULL,
         outlier.types = c("ao", "ls", "tc"),
         forecast.maxlead = 18
    )
    final(m) 

#### Remark(s):
- X-13ARIMA-SEATS needs monthly or quarterly data for trading day.
- `regression.aictest` has to be turned of for fully manual variable specification.
