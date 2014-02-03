This page collects the R translations of the examples in the X-13ARIMA-SEATS [manual][manual]. It is not yet exhaustive, but will grow over time. If you have reproduced an example, or if you suggest a correction to one of the examples, you are invited to add it to the wiki. All models have been tested in R.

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

### 7.2 AUTOMDL

#### Example 1

    series      { title = "Monthly sales"   start = 1976.jan
                file="ussales.dat"  }
    regression { variables = (td seasonal) } automdl { }
    estimate { }
    x11 {}

R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = c("td", "seasonal")
    )
    

Remark(s):
- If the `x11` spec is specified (here, as an empty `list`), the default `seats` spec is automatically disabled. 

#### Example 2

    series      { title = "Monthly sales"
                  file="ussales.dat" }
    regression  { variables = td  }
    start = 1976.jan
    automdl {
    diff=(11)
    maxorder = ( 3, ) }
    outlier     {   }
    estimate { } x11 {}

R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = c("td"),
         automdl.diff = c(1, 1),
         automdl.maxorder = "3, "
    )
    

Remark(s):
- Because the second element in the `automdl.maxorder` argument is empty, it has to be entered as a character string instead of a numeric vector.

#### Example 3

    series      { title = "Monthly sales"
                  file="ussales.dat" }
    regression { aictest = td } automdl { savelog = amd } estimate { }
    x11 {}
    
R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.aictest = c("td"),
         automdl.savelog = "amd",
         dir = "~/userdir"
    )

Remark(s):
- If you are interested in non-supported output tables, use the `dir` argument to 
copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).

### 7.3 CHECK

Remark(s):
- Output and diagnostics are handeled by the seasonal package.
- If you are interested in non-supported output tables, use the `dir` argument to 
copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).

### 7.4 COMPOSITE

Remark(s):
- The `composite` spec is currently not supported. 

### 7.5 ESTIMATE

#### Example 1

    series { title = "Monthly Sales" start = 1976.1
              data = (138 128 ... 297) }
    regression { variables = seasonal }
    arima { model = (0,1,1)   ma = (0.25f) }
    estimate { save = residuals }
    
R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = c("seasonal"),
         arima.model = "0, 1, 1",
         arima.ma = "0.25f"
    )

Remark(s):
- Residuals are imported by default and can be accessed with `resid`.
    
#### Example 2 
    
    series { title = "Monthly Inventory" start = 1978.12
              data = (1209 834 ... 1002) }
    transform { function = log }
    regression { variables = (td ao1999.01)  }
    arima { model = (1,1,0)(0,1,1) }
    estimate { tol = 1e-4  maxiter = 100  exact = ma  save = mdl
    print = (iterations roots) }
      
R-code:

    seas(AirPassengers, 
         x11 = list(),
         transform.function = "log",
         regression.variables = c("td", "ao1959.01"),
         arima.model = "(0 1 1)(0 1 1)",
         regression.aictest = NULL,
         estimate.tol = 1e-4,
         estimate.maxiter = 100,
         estimate.exact = "ma"
    )

#### Example 3

    series { title = "Monthly Inventory" start = 1978.12
                  data = (1209 834 ... 1002) }
    transform { function = log }
    estimate { file = "Inven.mdl"
         fix = all }

R-code:

    seas(AirPassengers,
         regression.variables = c("td", "ao1951.May"),
          arima.model = "(0 1 0)(0 1 1)",
          regression.b = c("-0.6551497590E+00f", "-0.1446766266E+01f", 
                           "-0.1051914831E+01f", "-0.2020760853E+01f", 
                           "0.1416146773E+01f", "0.1239608635E+01f", 
                           "0.1016224917E+02f", "0.2310660807E+02f"),
          arima.ma = c("0.2500000000E+00f"),
          transform = NULL,
          regression.aictest = NULL, outlier.types = "none"
    )

Remark(s):
- Instead of using the `.mdl` file as an input, users should directly make a call to `seas`. The R-code above was generated by:

    static(exmaple3, static.coeff = TRUE)

With `static.coeff = FALSE`, the regressors and the ARIMA model would be fixed, but the coefficients would be estimated.


### 7.6 FORCE

#### Example 1

    SERIES  { TITLE="EXPORTS OF TRUCK PARTS" START =1967.1
             FILE = "X21109.ORI"   }
    PICKMDL {   }
    X11  { SEASONALMA = S3X9    }
    FORCE  {  START = OCTOBER   }

R-code:

    seas(AirPassengers, 
         pickmdl = list(), 
         x11.seasonalma = "S3X9",
         force.start = "oct"
         )

#### Example 2

    SERIES  { TITLE="EXPORTS OF TRUCK PARTS" START =1967.1
              FILE = "X21109.ORI"   }
    PICKMDL {   }
    X11  { SEASONALMA = S3X9    }
    FORCE  {  START = OCTOBER
              TYPE = REGRESS
              RHO = 0.8
    }

R-code:
  
    seas(AirPassengers, 
         pickmdl = list(), 
         x11.seasonalma = "S3X9",
         force.start = "oct",
         force.type = "regress",
         force.rho = 0.8
    )

#### Example 3

    Series  { Title="Imports Of Truck Engines" Start =1967.1
              File = "I21110.Ori"   }
    Pickmdl {   }
    X11  { Seasonalma = S3X5    }
    Force  {  Type = None }

R-code:
  
    seas(AirPassengers, 
         pickmdl = list(), 
         x11.seasonalma = "S3X5",
         force.type = "none"
    )

### 7.7 FORECAST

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


### 7.8 HISTORY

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

### 7.9 METADATA

Remark(s):
- Output and diagnostics are handeled by the seasonal package. No need to use this spec.

### 7.10 IDENTIFY

Remark(s):
- For ACFs and PACF, use the R functions `acf` and `pacf` on the series of interest. 
- If you are interested in non-supported output tables, use the `dir` argument to 
copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).

### 7.11 OUTLIER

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


### 7.12 PICKMDL

#### Example 1
    series      { title = "Monthly sales"   start = 1976.jan
                    data = (138 128  ...  297) }
    regression { variables = (td seasonal) }
    pickmdl { mode = fcst file = "nosdiff.mdl" } estimate { }
    x11 {}

R-code:

    seas(AirPassengers, 
         x11 = list(),
         pickmdl.mode = "fcst"
    )
 
Remark(s):
- If the `x11` spec is specified (here, as an empty `list`), the default `seats` spec is automatically disabled. 
- If the `pickmdl` spec is specified, the default `automdl` spec is automatically disabled.

#### Example 2

    series      { title = "Monthly sales"   start = 1976.jan
                    data = (138 128  ...  297) }
    regression  { variables = td }
    pickmdl     { mode = fcst    file = "nosdiff.mdl"
                    method = first   fcstlim = 20   qlim = 10
                    overdiff = 0.99  identify = all }
    outlier     {  }
    estimate { } 
    x11 {}
    
R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = "td",
         pickmdl.mode = "fcst",
         pickmdl.method = "first",
         pickmdl.fcstlim = 20,
         pickmdl.qlim = 10,
         pickmdl.overdiff = 0.99,
         pickmdl.identify = "all"
    )
 
#### Example 3
    series      { title = "Monthly sales"   start = 1976.jan
                    data = (138 128  ...  297) }
    regression  { variables = td }
    pickmdl     { mode = fcst    file = "nosdiff.mdl"
                    outofsample=yes  }
    estimate    {   }
    x11 {}

R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = "td",
         pickmdl.mode = "fcst",
         pickmdl.outofsample = "yes"
    )

### 7.13 REGRESSION
### 7.14 SEATS

#### Example 1 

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

R-code:
  
    seas(AirPassengers, 
         regression.aictest = "td",
         outlier.types = c("ao", "ls", "tc"),
         forecast.maxlead = 36
    )

Remark(s):
- `transform.function = "auto"`, and `automdl = list()` and `seats = list()` are 
         activated by default.

#### Example 2 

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

R-code:
  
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

Remark(s):
- If you are interested in non-supported output tables, use the `dir` argument to 
copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).
- For the history spec, use `revisions` with the appropriate options on the 
`"seas"` object.


#### Example 3 

    Series  { Title="Model based adjustment of Bimonthly exports"
              Start = 1995.1  File = "Xports6.Ori"  Period = 6 }
    Transform { Function = Log } Regression { Variables = Td } Arima{ Model=(011)(011) } Outlier { types = (ao ls tc) } Forecast { Maxlead = 18 }
    Seats {  save = (S11 S10 S12)  }

R-code:
  
    # bimonthly data
    require(tempdisagg)
    AirPassengersBM <- ta(AirPassengers, to = 6)
    m <- seas(AirPassengersBM, 
         regression.aictest = NULL,
         outlier.types = c("ao", "ls", "tc"),
         forecast.maxlead = 18
    )
    final(m)  # BUG: this has freq 12

Remark(s):
- X-13ARIMA-SEATS needs monthly or quarterly data for trading day.

### 7.15 SERIES

#### Example 1

    series{
      title = "A Simple Example"
      start = 1967.jan    # period defaults to 12
    data=(480 467 514 505 534 546 539 541 551 537 584 854 522 506 558 538 605 583 607 624 570 609 675 861 .
          .
          .
          1684 1582 1512 1508 1574 2303 1425 1386) }

R-code:
  
    seas(AirPassengers)

Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

#### Example 2

    series { data = (879 899 985 ...)   # There are 216 data values
             start = 1940.1              #       ending in 1993.4
             period = 4                # Quarterly series
             span = (1946.1, 1990.4)  }

R-code:
  
    seas(window(AirPassengers, start = c(1950, 1), end = c(1959, 12))

Remark(s):
- Handling the `series.span` argument with the base funcion `window` is more 
elegant and R-like.

#### Example 3

    SERIES{ TITLE = "Monthly data in an X-11 format"
            PERIOD = 12
            FILE = "C:\DATA\SALES1.DAT"    # a DOS path and file
            PRECISION = 1
            FORMAT = "1r" }

R-code:
  
    seas(AirPassengers)

Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.


#### Example 4

    series {title = "Data read correctly in with trimzero = no"
            start = 1980.2   period = 12
            file = "example4.new" }    # file is in current directory

R-code:
  
    seas(AirPassengers)

Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

#### Example 5

    SERIES{  TITLE = "Monthly data in a datevalue format"
             PERIOD = 12
             FILE = "C:\DATA\SALES1.EDT"    # a DOS path and file
             FORMAT = "DATEVALUE"  TYPE = FLOW }

R-code:
  
    seas(AirPassengers,
         series.type = "flow"
         )

#### Example 6

    SERIES{  TITLE = "Monthly data in a datevalue format"
             PERIOD = 12
             Example 6
             Example 7
             This example shows how the X-13ARIMA-SEATS program handles missing data. The same data format is used as in the previous two examples, except a missing value code is inserted for January of 1990:
               FILE = "C:\DATA\SALES1.EDT"
             FORMAT = "DATEVALUE"
             COMPTYPE = ADD
             DECIMALS = 2
             MODELSPAN = (,1992.DEC)
    }

R-code:
  
    seas(window(AirPassengers, end = c(1992, 12)))

Remark(s):
- Handling the `series.span` argument with the base funcion `window` is more 
elegant and R-like.
- The `composite` spec is currently not supported. Defining `comptype` has no 
ueseful effect.


#### Example 7

    SERIES{ TITLE = "Monthly data in a date-value format"
            PERIOD = 12
            FILE = "C:\DATA\SALES1.EDT"    # a DOS path and file
            FORMAT = "DATEVALUE"
    }

R-code:
  
    seas(AirPassengers)

Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

#### Example 8

    SERIES{ TITLE = "Monthly data in a file saved by \thisprogram\ "
            PERIOD = 12
            FILE = "C:\DATA\SALES1.A11"    # a DOS path and file
            FORMAT = "X13SAVE" }

R-code:
  
    seas(AirPassengers)

Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

#### Example 9

    SERIES{  TITLE = "Monthly data in the comma variant of datevalue format"
             PERIOD = 12
             FILE = "C:\DATA\SALES1C.EDT"    # a DOS path and file
             FORMAT = "DATEVALUECOMMA"  }

R-code:
  
    seas(AirPassengers)

Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.


### 7.16 SLIDINGSPANS

#### Example 1

    SERIES { FILE = "TOURIST.DAT"   START = 1976.1   }
    X11 {   SEASONALMA = S3X9    }
    SLIDINGSPANS {    }

R-code:
  
    m <- seas(AirPassengers, 
              x11.seasonalma = "S3X9"
    )
    slidingspans(m)     

Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.


#### Example 2

    Series       {
      File = "qstocks.dat"
      Start = 1967.1
      Title = "Quarterly stock prices on NASDAC"
      Freq = 4
    }
    X11 {
      Seasonalma = (  S3x9 S3x9 S3x5 S3x5  )
      Trendma = 7
      Mode = Logadd
    }
    Slidingspans {
      cutseas = 5.0
      cutchng = 5.0
    }

R-code:
  
    m <- seas(AirPassengers, 
              x11.seasonalma = c("S3x9", "S3x9", "S3x5"),
              x11.trendma = 7,
              x11.mode = "logadd"
    )
    slidingspans(m, 
                 slidingspans.cutseas = 5,
                 slidingspans.cutchng = 5
    )        

Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

#### Example 3
    
    series {  title = "Number of employed machinists - X-11"
              start = 1980.jan  file = "machine.emp"
    }
    regression { variables = (const td rp82.may-82.oct) } arima {model=(012)(011)}
    outlier {}
    estimate {}
    check {}
    forecast {}
    x11 { mode = add save = d11}
    slidingspans { outlier = keep
                   length = 144 }

R-code:
  
    m <- seas(AirPassengers, 
              regression.variables = c("const", "td", "rp1952.may-1952.oct"),
              arima.model = "(0 1 2)(0 1 1)",
              x11.mode = "add",
              transform.function = "none"
    )
    slidingspans(m, 
                 slidingspans.outlier = "keep",
                 slidingspans.length = 50
    )         

Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

#### Example 4

    series {  title = "Number of employed machinists - SEATS"
              start = 1980.jan  file = "machine.emp"
    }
    regression { variables = (const td rp82.may-82.oct) } arima {model=(012)(011)}
    outlier {}
    estimate {}
    check {}
    forecast {}
    seats { save = s11 }
    slidingspans { outlier = keep
                   length = 144 }

R-code:
  
    m <- seas(AirPassengers, 
              regression.variables = c("const", "td", "rp1952.may-1952.oct"),
              arima.model = "(0 1 2)(0 1 1)"
    )
    slidingspans(m, 
                 slidingspans.outlier = "keep",
                 slidingspans.length = 50
    )        

Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

#### Example 5

    series { title = "Cheese Sales in Wisconsin"
             file = "cheez.fil"   start = 1975.1   }
    transform { function = log }
    regression { variables = (const seasonal tdnolpyear) } arima{ model=(310) }
    forecast { maxlead = 60 }
    x11 { save = seasonal appendfcst = yes } slidingspans { fixmdl = no }

R-code:

    m <- seas(AirPassengers, 
              transform.function = "log",
              regression.variables = c("const", "seasonal", "tdnolpyear"),
              arima.model = "(3 1 0)",
              x11.appendfcst = "yes"
    )
    slidingspans(m, 
                 slidingspans.fixmdl = "no"
    )

Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

#### Example 6

    Series       {
      File = "qstocks.dat"
      Start = 1987.1
      Title = "Quarterly stock prices on NASDAC"
      Freq = 4
    }
    X11 {
      Seasonalma = S3x9
    }
    Slidingspans {
      Length = 40
      Numspans = 3 }

R-code:
  
    m <- seas(AirPassengers, 
              x11.seasonalma = "S3X9"
    )
    slidingspans(m, 
                 slidingspans.length = 40,
                 slidingspans.numspans = 3
    )

Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.


### 7.17 SPECTRUM

#### Example 1

    series{ title = "Spectrum analysis of Building Permits Series"
            start = 1967.Jan
            file = "permits.dat"
            format = "(12f6.0)"
            print = none
    } transform{
      function = log
      print = none }
    spectrum{
      start = 1987.Jan
      print = (none +specorig)
      savelog = all
    }

R-code:
      
    m <- seas(AirPassengers, 
              transform.function = "log"
    )
    out(m, 
        spectrum.start = "1952.jan",
        spectrum.print = c("none", "+specorig")
    )

Remark(s):
- For spectral plots, use the R function `spectrum` on the series of interest. 
- If you are interested in specific outputs from the `spectrum` spec, you can 
analyze the X-13ARIMA-SETATS main output file with the `out` function, adding 
the appropriate options.

#### Example 2

    composite {  title="TOTAL ONE-FAMILY Housing Starts"
                 name="C1FTHS" save=(indseasonal) }
    x11 { seasonalma=(s3x9)
          title="Composite adj. of 1-Family housing starts"
          save=(D10) }
    spectrum { savelog = (indpeaks indqs)
               type = periodogram
               save = is1 }

R-code:
  
    m <- seas(AirPassengers, 
              transform.function = "log"
    )
    out(m, 
        spectrum.start = "1952.jan",
        spectrum.print = c("none", "+specorig")
    )

Remark(s):
- The `composite` spec is currently not supported. 

### 7.18 TRANSFORM
### 7.19 X11


#### Example 1

    Series { File="klaatu.dat" Start = 1976.1 }
    X11 {  }

R-code:

    seas(AirPassengers, 
         x11 = list()
    )    

Remark(s):
- If the `x11` spec is specified (here, as an empty `list`), the default `seats` spec is automatically disabled. 

#### Example 2

    X11 { SeasonalMA =  s3x9  TrendMA = 23  }
    X11regression { variables = td   aictest=td  }

R-code:
    
    seas(AirPassengers, 
         x11.seasonalma = "s3x9", 
         x11.trendma = 23,
         x11regression.variables = "td",
         x11regression.aictest = "td"
    )
   
Remark(s):
- If the `x11regression` spec is specified, the `regression` spec is automatically disabled.
    
#### Example 3

    series {
      file="qhstarts.dat"
      start = 1967.1
      period=4 }
    x11    {
      seasonalma = (s3x3 s3x3 s3x5 s3x5)
      trendma = 7
    }

R-code:
    
    # we have monthly data
    seas(AirPassengers, 
         x11.seasonalma = c("s3x3", "s3x3", "s3x3", "s3x3", "s3x3", "s3x3",
         "s3x3", "s3x3", "s3x3", "s3x3", "s3x5", "s3x5"),
         x11.trendma = 7
    )

#### Example 4

    SERIES { TITLE = "EXPORTS OF LEATHER GOODS"  START = 1969.JUL
             DATA = (815 866 926 ... 942)  }
    REGRESSION { VARIABLES = (CONST TD LS1972.MAY LS1976.OCT)  }
    ARIMA {  MODEL=(0 1 2)(1 1 0)   }
    ESTIMATE {  }
    FORECAST {  MAXLEAD=0   }
    X11 {  MODE = ADD  PRINT = ALLTABLES  SIGMALIM = (2.0 3.5)  }

R-code:    
    
    seas(AirPassengers, 
         transform.function = "none", 
         regression.variables = c("const", "td", "ls1960.may", "ls1960.oct"),
         arima.model = "(0 1 2)(1 1 0)",
         forecast.maxlead = 0,
         x11.mode = "add",
         x11.sigmalim = c(2.0, 3.5)
    )
  
Remark(s):
- Automatic transformation has to be turned off.
    
#### Example 5
    
    series {  title = "Unit Auto Sales"  file = "autosal.dat"
              start = 1985.1  }
    transform {  function = log  }
    regression  { variables = (const td)~~~user = (sale88 sale90)
                  file = "special.dat" format = "(2f12.2)" } arima {model=(310)(011)12 }
    forecast  { maxlead=12    maxback=12  }
    x11  {  title = ( "Unit Auto Sales"}

R-code:    
      
    seas(AirPassengers, 
         transform.function = NULL, 
         regression.variables = c("const", "td", "ls1960.may", "ls1960.oct"),
         arima.model = "(0 1 2)(1 1 0)",
         forecast.maxlead = 0,
         x11.mode = "add",
         x11.sigmalim = c(2.0, 3.5)
    )


#### Example 6

    series { title="NORTHEAST ONE FAMILY Housing Starts"
             file="cne1hs.ori"   name="CNE1HS"    format="2R" }
    transform {    function=log   }
    regression {
      variables=(ao1976.feb ao1978.feb ls1980.feb
                 ls1982.nov ao1984.feb)
    }
    arima {  model=(0 1 2)(0 1 1)  }
    forecast {  maxlead=60  }
    x11 {  seasonalma=(s3x9)
           title="Adjustment of 1 family housing starts"
           save = e2
    }

R-code:    
      
    seas(AirPassengers, 
         transform.function = "log", 
         regression.variables = c("ao1956.feb", "ao1958.feb", "ls1960.feb",
                                  "ls1952.nov", "ao1954.feb"),
         arima.model = "(0 1 2)(0 1 1)",
         forecast.maxlead = 60,
         x11.seasonalma = "s3x9"
    )
    

### 7.20 X11REGRESSION

#### Example 1

    Series { File = "westus.dat"
             Start = 1976.1
    } X11 { }
    X11Regression { Variables = td
    }

R-code:

    seas(AirPassengers,
         x11regression.variables = "td"
    )

Remark(s):
- If the `x11regression` spec is specified, the `regression` spec is automatically disabled.
    
#### Example 2
    
    Series { File = "westus.dat"
             Start = 1976.1
    } X11 { }
    X11Regression { Variables = td
                    Aictest = (td easter)
    }

R-code:

    seas(AirPassengers,
         regression = NULL,
         x11regression.variables = "td",
         x11regression.aictest = c("td", "easter")
    )
    
#### Example 3
    



[manual]: http://www.census.gov/ts/x13as/docX13AS.pdf "Reference Manual"
