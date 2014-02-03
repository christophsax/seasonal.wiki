## Example 1

    Series { File="klaatu.dat" Start = 1976.1 }
    X11 {  }

#### R-code:

    seas(AirPassengers, 
         x11 = list()
    )    

#### Remark(s):
- If the `x11` spec is specified (here, as an empty `list`), the default `seats` spec is automatically disabled. 

## Example 2

    X11 { SeasonalMA =  s3x9  TrendMA = 23  }
    X11regression { variables = td   aictest=td  }

#### R-code:
    
    seas(AirPassengers, 
         x11.seasonalma = "s3x9", 
         x11.trendma = 23,
         x11regression.variables = "td",
         x11regression.aictest = "td"
    )
   
#### Remark(s):
- If the `x11regression` spec is specified, the `regression` spec is automatically disabled.
    
## Example 3

    series {
      file="qhstarts.dat"
      start = 1967.1
      period=4 }
    x11    {
      seasonalma = (s3x3 s3x3 s3x5 s3x5)
      trendma = 7
    }

#### R-code:
    
    # we have monthly data
    seas(AirPassengers, 
         x11.seasonalma = c("s3x3", "s3x3", "s3x3", "s3x3", "s3x3", "s3x3",
         "s3x3", "s3x3", "s3x3", "s3x3", "s3x5", "s3x5"),
         x11.trendma = 7
    )

## Example 4

    SERIES { TITLE = "EXPORTS OF LEATHER GOODS"  START = 1969.JUL
             DATA = (815 866 926 ... 942)  }
    REGRESSION { VARIABLES = (CONST TD LS1972.MAY LS1976.OCT)  }
    ARIMA {  MODEL=(0 1 2)(1 1 0)   }
    ESTIMATE {  }
    FORECAST {  MAXLEAD=0   }
    X11 {  MODE = ADD  PRINT = ALLTABLES  SIGMALIM = (2.0 3.5)  }

#### R-code:    
    
    seas(AirPassengers, 
         transform.function = "none", 
         regression.variables = c("const", "td", "ls1960.may", "ls1960.oct"),
         arima.model = "(0 1 2)(1 1 0)",
         forecast.maxlead = 0,
         x11.mode = "add",
         x11.sigmalim = c(2.0, 3.5)
    )
  
#### Remark(s):
- Automatic transformation has to be turned off.
    
## Example 5
    
    series {  title = "Unit Auto Sales"  file = "autosal.dat"
              start = 1985.1  }
    transform {  function = log  }
    regression  { variables = (const td)~~~user = (sale88 sale90)
                  file = "special.dat" format = "(2f12.2)" } arima {model=(310)(011)12 }
    forecast  { maxlead=12    maxback=12  }
    x11  {  title = ( "Unit Auto Sales"}

#### R-code:    
      
    seas(AirPassengers, 
         transform.function = NULL, 
         regression.variables = c("const", "td", "ls1960.may", "ls1960.oct"),
         arima.model = "(0 1 2)(1 1 0)",
         forecast.maxlead = 0,
         x11.mode = "add",
         x11.sigmalim = c(2.0, 3.5)
    )


## Example 6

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

#### R-code:    
      
    seas(AirPassengers, 
         transform.function = "log", 
         regression.variables = c("ao1956.feb", "ao1958.feb", "ls1960.feb",
                                  "ls1952.nov", "ao1954.feb"),
         arima.model = "(0 1 2)(0 1 1)",
         forecast.maxlead = 60,
         x11.seasonalma = "s3x9"
    )
    
