## Example 1

    SERIES { FILE = "TOURIST.DAT"   START = 1976.1   }
    X11 {   SEASONALMA = S3X9    }
    SLIDINGSPANS {    }

#### R-code:
  
    m <- seas(AirPassengers, 
              x11.seasonalma = "S3X9"
    )
    slidingspans(m)     

#### Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.


## Example 2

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

#### R-code:
  
    m <- seas(AirPassengers, 
              x11.seasonalma = c("S3x9", "S3x9", "S3x5"),
              x11.trendma = 7,
              x11.mode = "logadd"
    )
    slidingspans(m, 
                 slidingspans.cutseas = 5,
                 slidingspans.cutchng = 5
    )        

#### Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

## Example 3
    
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

#### R-code:
  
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

#### Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

## Example 4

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

#### R-code:
  
    m <- seas(AirPassengers, 
              regression.variables = c("const", "td", "rp1952.may-1952.oct"),
              arima.model = "(0 1 2)(0 1 1)"
    )
    slidingspans(m, 
                 slidingspans.outlier = "keep",
                 slidingspans.length = 50
    )        

#### Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

## Example 5

    series { title = "Cheese Sales in Wisconsin"
             file = "cheez.fil"   start = 1975.1   }
    transform { function = log }
    regression { variables = (const seasonal tdnolpyear) } arima{ model=(310) }
    forecast { maxlead = 60 }
    x11 { save = seasonal appendfcst = yes } slidingspans { fixmdl = no }

#### R-code:

    m <- seas(AirPassengers, 
              transform.function = "log",
              regression.variables = c("const", "seasonal", "tdnolpyear"),
              arima.model = "(3 1 0)",
              x11.appendfcst = "yes"
    )
    slidingspans(m, 
                 slidingspans.fixmdl = "no"
    )

#### Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

## Example 6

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

#### R-code:
  
    m <- seas(AirPassengers, 
              x11.seasonalma = "S3X9"
    )
    slidingspans(m, 
                 slidingspans.length = 40,
                 slidingspans.numspans = 3
    )

#### Remark(s):
- For the slidingspans spec, use `slidingspans` with the appropriate options on 
the `"seas"` object.

